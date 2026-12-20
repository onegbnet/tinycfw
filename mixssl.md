# MixSSL

A single-file SSL certificate issuer using ACME DNS-01, running as a Cloudflare Worker. Its signature differentiator: one certificate can span multiple accounts under the same DNS registrar — e.g. two separate Cloudflare accounts (personal + work) — as well as multiple registrars and any of ZeroSSL / Google Trust Services / AWS Certificate Manager as the issuing CA. So zones under different accounts of the same registrar, or zones split between Cloudflare (international) and DNSPod.cn (mainland China), can all live in one leaf certificate. A designated **built-in CA** is auto-registered on first run, cannot be deleted, and serves as the default fallback when another CA fails.

On Cloudflare the built-in CA is **ZeroSSL**: Let's Encrypt can't be used there because Cloudflare Workers' fetch to `acme-v02.api.letsencrypt.org` hits a persistent HTTP 525 TLS handshake failure on that network path. So on Cloudflare the `ZEK` + `ZEH` secrets are **required** to bootstrap ZeroSSL on first run; without them the worker refuses to operate. **When self-hosting, the built-in CA is [Let's Encrypt](https://letsencrypt.org) instead** — reachable from your own network, zero-config, no EAB — so there's no `ZEK`/`ZEH` when self-hosting (the ZeroSSL EAB is a Cloudflare-only variable). See [Self-hosting](#self-hosting-docker).

## Features

- **Mix accounts and registrars in one cert** — the unique differentiator: a single certificate can cover zones managed by multiple accounts of the same DNS registrar (e.g. two Cloudflare accounts) *and* multiple registrars at once. Each zone's DNS-01 challenge is signed by the correct account automatically. Currently supported DNS registrars: **Cloudflare (international)** and **DNSPod.cn (mainland China)**.
- **Multi-CA, chosen per config** — ZeroSSL (auto-bootstrapped built-in CA via EAB), Google Trust Services (GCP Service Account auto-mints EAB), and **Let's Encrypt** (zero-config, no EAB — the built-in CA when self-hosting). Each cert-config picks its primary CA and optional fallback chain. Let's Encrypt is **available only when self-hosting** — Cloudflare Workers can't reach it (the CF ↔ LE HTTP 525 issue), so on Cloudflare the built-in CA is ZeroSSL. **AWS Certificate Manager** is supported as well — see [Using AWS Certificate Manager](#using-aws-certificate-manager).
- **20 languages, dark / light mode** — auto-detected from browser, with full RTL support; theme + language preferences persisted via cookie (works in 100% of browsers including Strict Tracking Prevention modes)
- **Auto-renewal** — per-config policies: `days:N` before expiry, first-of-month, day-of-week, last-of-prev-month, or manual; also renews early when the CA advises it (**ARI**, ACME Renewal Information — see [Renewal advice from the CA](#renewal-advice-from-the-ca-ari))
- **Four key types** — EC P-384, RSA 2048, RSA 3072, RSA 4096. ECDSA P-256 is no longer offered; on upgrade, existing P-256 configs switch to P-384, their certificates are reissued automatically, and CA accounts registered with a P-256 key are moved to P-384. The picker lists only what the chosen CA can issue (AWS Certificate Manager: P-384 and RSA 2048)
- **Encryption at rest** — account JWKs and DNS registrar credentials AES-GCM-256 encrypted with your `MASTER` secret
- **Robust revocation** — cert-key signing per RFC 8555 §7.6; works even after account rotation
- **Job state machine** — cron-driven ticks, idempotent steps, automatic fallback to the built-in CA on upstream failure; finished jobs and their logs are kept for 30 days
- **Danger Zone** — three manual purge scopes: certs only / accounts only / everything. A schema-incompatible upgrade auto-fires an "everything" purge on first boot (avoids a UI-blocking 500 from stale columns)
- **Certificate Transparency lookup** — public endpoints (no auth required regardless of `LOCK`) that proxy [crt.sh](https://crt.sh) CT search: `GET /{domain}` renders a paginated HTML page listing all CT log entries for the domain and its subdomains (50 per page, sorted by expiry newest first, showing subject, issuer, validity dates, and matching names); `GET /api/ct?domain={domain}` returns the same data as JSON `{ domain, certs: [{ id, url, not_before, not_after, subject, issuer, names }] }`.

## Setup

1. Create a Cloudflare Worker and paste the contents of `mixssl.js`
2. Bind a **D1 database** with the binding name `DATA`
3. Set the following **environment variables** (Settings > Variables):

   | Variable | Type   | Description                                                                 |
   |----------|--------|-----------------------------------------------------------------------------|
   | `LOCK`   | Secret | Dashboard password (3–64 ASCII printable chars, no spaces). Omit for open mode. |
   | `MASTER` | Secret | 32-byte AES-GCM key, base64-encoded. Generate in a browser console with `btoa(String.fromCharCode(...crypto.getRandomValues(new Uint8Array(32))))` |
   | `ZEK`    | Secret | **Required.** ZeroSSL EAB KID — built-in CA bootstrap. Without it the worker halts. (Cloudflare-only; self-hosting has no ZEK/ZEH — its built-in CA is Let's Encrypt.) |
   | `ZEH`    | Secret | **Required.** ZeroSSL EAB HMAC (base64url), paired with `ZEK`. Without it the worker halts. (Cloudflare-only.) |

4. Add a **Cron Trigger** of `*/30 * * * *` (every 30 minutes) — runs the job state machine and renewal scanner. Each run advances a pending job by one step, so an unattended issuance takes about 7 hours (the progress dialog in the UI drives it much faster). Shorter intervals work too; keep a run at minute 0 of 00:00 UTC for the daily renewal scan
5. Deploy

## Renewal advice from the CA (ARI)

A CA that supports ACME Renewal Information ([ARI, RFC 9773](https://www.rfc-editor.org/rfc/rfc9773)) can tell clients when a certificate should be renewed — for example earlier than usual because of a revocation event or a problem on the CA's side. MixSSL uses this automatically; there is nothing to configure:

- **Early renewal.** Once a day, in the daily renewal scan, MixSSL asks the issuing CA for its suggested renewal window for every certificate that has auto-renewal switched on. If the window has already started, a renewal is queued even though your renewal policy has not triggered yet. ARI can only make a renewal **earlier**, never later than your policy, and certificates set to *manual* are left alone. At most 15 certificates are checked per scan, soonest-to-expire first.
- **Marked as a renewal.** A renewal order tells the CA which certificate it replaces (the ARI `replaces` field) — when that certificate came from the same CA, covers exactly the same names, and is neither revoked nor expired. If the CA rejects the field, the order is simply retried without it.
- **Who supports it.** ZeroSSL, Google Trust Services and Let's Encrypt (self-hosted) publish ARI. AWS Certificate Manager does not, so its certificates are renewed by your policy alone.

## Using AWS Certificate Manager

[AWS Certificate Manager](https://docs.aws.amazon.com/acm/latest/userguide/acm-acme.html) can act as an ACME certificate authority for servers anywhere, and AWS charges nothing per certificate (a monthly allowance of ACME API calls is included — see [AWS pricing](https://aws.amazon.com/certificate-manager/pricing/)). It works differently from the other CAs:

- Domains are **validated in AWS beforehand** with one CNAME record each, so no DNS records are written when a certificate is issued. The domain's DNS can be hosted anywhere (Route 53 is not required), and MixSSL does not need a DNS account for it.
- Certificates are valid for **45 days**. Only **RSA 2048** and **ECDSA P-384** keys are accepted — when AWS is the chosen CA, the key-type picker offers only these.

Set it up in the AWS console (the examples use region us-east-1):

1. **Create an IAM role** for the external account binding (IAM → Roles → Create role → *Custom trust policy*):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "acm-acme.amazonaws.com" },
    "Action": ["sts:AssumeRole", "sts:TagSession", "sts:SetSourceIdentity"],
    "Condition": { "StringLikeIfExists": { "sts:SourceIdentity": "acm-acme-*" } }
  }]
}
```

   Then add this inline permissions policy to the role:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["acm:RequestCertificate", "acm:RevokeCertificate"],
    "Resource": "*"
  }]
}
```

2. **Create an ACME endpoint** (ACM → ACME → Endpoints → Create ACME endpoint). Select the key types **RSA 2048** and **ECDSA P-384**, and leave the contact-email option **off** (MixSSL registers accounts without a contact address). When the status is `ACTIVE`, copy the **directory URL** — it looks like `https://acm-acme-enroll.<region>.api.aws/<id>/directory`.
3. **Add your domains** (the endpoint → Domains → Add domain): enable the scopes you need (exact domain, subdomains, wildcards). AWS shows a CNAME record; add it at whichever DNS provider hosts the domain (on Cloudflare, set it to *DNS only*) and wait until the status is `VALID`. If the domain has CAA records, they must allow `amazon.com`.
4. **Create an external account binding** (the endpoint → External account bindings → Create) with the role from step 1, leaving the expiration empty. Note the **Key ID** and the **MAC key** (the MAC key can be shown again with `aws acm get-acme-external-account-binding-credentials`).
5. **Register it in MixSSL**: Certificate Authorities → AWS ACM → paste the directory URL, the Key ID as *EAB KID* and the MAC key as *EAB HMAC key*.

**Optional — pick domains from a list.** Also enter an AWS access key (an IAM user whose only permissions are `acm:ListAcmeEndpoints` and `acm:ListAcmeDomainValidations`). MixSSL then offers the domains already validated in AWS when you create or edit a certificate; without it you type the domains yourself. Domains do not have to belong to any DNS account configured in MixSSL.

A domain that is not validated in AWS cannot be issued. As with any CA failure, the job then falls back to the built-in CA, so check the CA shown on the certificate after issuing.

## Self-hosting (Docker)

MixSSL also runs outside Cloudflare as a self-hosted container, using the same worker bundle on [workerd](https://github.com/cloudflare/workerd) (the open-source core of Cloudflare Workers). Cloudflare's managed pieces are replaced by your own: **D1 → a [libSQL/sqld](https://github.com/tursodatabase/libsql) database** for storage, and the **cron trigger → a small per-minute ticker** that calls a token-gated `POST /_cron` endpoint (independent workerd has no managed cron). The built-in CA also changes: **on your own network Let's Encrypt is reachable**, so the container auto-registers **Let's Encrypt** as the zero-config built-in CA (no EAB). There is no `ZEK`/`ZEH` here — the ZeroSSL EAB is a Cloudflare-only variable that doesn't exist in the container. The browser still loads the UI from the public CDN, exactly as on Cloudflare.

The published image is `ghcr.io/onegbnet/mixssl:latest`. A ready-to-run Docker Compose file and an environment template ship alongside this doc as **`mixssl.yaml`** and **`mixssl.env`**. Save `mixssl.yaml` as `compose.yaml`, set `MASTER` + `CRON` (and optionally `LOCK`), then:

```sh
docker compose up -d
# open http://localhost:8080
```

Container environment variables:

| Variable | Description |
|----------|-------------|
| `DATA`   | libSQL/sqld HTTP URL (the bundled `sqld` service, e.g. `http://sqld:8080`). On Cloudflare this is the D1 binding instead. |
| `MASTER` | Same 32-byte base64 AES-GCM key as on Cloudflare. Generate with `openssl rand -base64 32`. |
| `CRON`   | Bearer token for the per-minute `POST /_cron` ticker that drives jobs + renewals. Set any random string — required for unattended automation in the container. On Cloudflare leave it unset (the platform cron trigger drives the worker there). |
| `LOCK`   | Optional dashboard password — same as Cloudflare. |

(There is no `ZEK`/`ZEH` here — the ZeroSSL EAB is Cloudflare-only.) ZeroSSL, Google Trust Services and AWS Certificate Manager can still be added by hand in the UI as extra CAs.

Everything else — mixing DNS accounts/registrars and CAs in one certificate, auto-renewal, the CT lookup — works identically to the Cloudflare deployment (with Let's Encrypt also available as a CA, since your network can reach it).

---

# 混搭证书（MixSSL）

单文件 SSL 证书签发器，基于 ACME DNS-01，作为 Cloudflare Worker 运行。最核心的差异化：同一张证书可跨同一 DNS 管理机构下的多个账号（例如两个 Cloudflare 账号：个人 + 工作），也可以跨多个管理机构、并从 ZeroSSL / Google Trust Services / AWS Certificate Manager 中任选一个签发 CA。这样无论是分散在同一家管理机构不同账号下的 zone，还是一半在 Cloudflare（国际）、一半在 DNSPod.cn（中国大陆）的 zone，都可以合到同一张终端证书里。系统指定一个**内置 CA**：首次运行时自动注册，不可删除，其他 CA 失败时默认兜底。

在 Cloudflare 上，内置 CA 为 **ZeroSSL**：那里无法使用 Let's Encrypt，因为 Cloudflare Workers 到 `acme-v02.api.letsencrypt.org` 的 TLS 握手会持续返回 HTTP 525（该网络路径上长期存在的已知问题）。所以在 Cloudflare 上 `ZEK` + `ZEH` Secret 为**必需**，用于首次运行时自动注册 ZeroSSL；未配置时 Worker 会拒绝运行。**自托管时，内置 CA改为 [Let's Encrypt](https://letsencrypt.org)** —— 在你自己的网络里可达、零配置、无需 EAB —— 因此自托管下没有 `ZEK`/`ZEH`（ZeroSSL EAB 是 Cloudflare 专属变量）。见下方「自托管」一节。

## 功能

- **一证多账号、多管理机构混合** — 产品的核心差异化：一张证书可以同时覆盖同一个 DNS 管理机构下多个账号的 zone（例如两个 Cloudflare 账号），也可以同时覆盖多个管理机构。每个 zone 的 DNS-01 challenge 会自动用对应的账号去签。当前支持的 DNS 管理机构：**Cloudflare（国际）** 与 **DNSPod.cn（中国大陆）**。
- **多 CA，按配置选择** — ZeroSSL（通过 EAB 自动引导的内置 CA）、Google Trust Services（GCP Service Account 自动铸造 EAB）、以及 **Let's Encrypt**（零配置、无需 EAB —— 自托管时的内置 CA）。每个证书配置单独选定主 CA 与可选的回退链。Let's Encrypt **仅在自托管时可用** —— Cloudflare Workers 连不到它（CF ↔ LE 的 HTTP 525 问题），所以在 Cloudflare 上内置 CA是 ZeroSSL。也支持 **AWS Certificate Manager**，见[使用 AWS Certificate Manager](#使用-aws-certificate-manager)。
- **20 种语言 + 亮色/暗色模式** — 根据浏览器自动匹配语言，完整 RTL 支持；主题与语言偏好通过 cookie 持久化（在严格跟踪防护模式的浏览器下也工作）
- **自动续签** — 每个配置可独立策略：到期前 N 天、每月 1 日、到期周的指定星期、到期前一月末日，或手动；CA 通过 **ARI**（ACME 续期信息）建议提前换证时也会提前续签，见[CA 的续期建议](#ca-的续期建议ari)
- **四种密钥类型** — EC P-384、RSA 2048、RSA 3072、RSA 4096。不再提供 ECDSA P-256；升级后，原为 P-256 的配置会切换为 P-384，其证书自动重签，以 P-256 密钥注册的 CA 账号也会换成 P-384。下拉框只列出所选 CA 能签发的类型（AWS Certificate Manager：P-384 和 RSA 2048）
- **静态加密** — 账号 JWK 和 DNS 管理机构凭证用 `MASTER` 密钥做 AES-GCM-256 加密
- **稳健吊销** — 按 RFC 8555 §7.6 用证书私钥签名，账号轮换后仍可吊销历史证书
- **任务状态机** — cron 定时推进，幂等步骤，上游 CA 失败时自动回退到内置 CA；已结束的任务及其日志保留 30 天
- **危险区域** — 三种手动清除范围：仅证书 / 仅账号 / 全部。schema 不兼容的升级会在首次启动时自动执行一次"全部"清除（避免旧列查询导致阻塞 UI 的 500）
- **证书透明度查询** — 公开端点（无论 `LOCK` 是否设置均无需认证），代理 [crt.sh](https://crt.sh) CT 搜索：`GET /{domain}` 渲染分页 HTML 页面，列出该域名及其子域名的所有 CT 日志记录（每页 50 条，按到期时间倒序，显示主题、颁发机构、有效期和匹配域名）；`GET /api/ct?domain={domain}` 以 JSON 形式返回相同数据 `{ domain, certs: [{ id, url, not_before, not_after, subject, issuer, names }] }`。

## 配置步骤

1. 创建一个 Cloudflare Worker，将 `mixssl.js` 的内容粘贴进去
2. 绑定一个 **D1 数据库**，绑定名为 `DATA`
3. 设置以下**环境变量**（Settings > Variables）：

   | 变量名   | 类型   | 说明                                                                             |
   |----------|--------|---------------------------------------------------------------------------------|
   | `LOCK`   | Secret | 控制台访问密码（3–64 位 ASCII 可打印字符，不含空格）。不设则开放访问。           |
   | `MASTER` | Secret | 32 字节 AES-GCM 密钥，base64 编码。可在浏览器控制台执行 `btoa(String.fromCharCode(...crypto.getRandomValues(new Uint8Array(32))))` 生成 |
   | `ZEK`    | Secret | **必需。** ZeroSSL EAB KID —— 内置 CA 引导用。未配置时 Worker 将拒绝运行。（仅 Cloudflare 用；自托管下没有 ZEK/ZEH —— 其内置 CA 是 Let's Encrypt。） |
   | `ZEH`    | Secret | **必需。** ZeroSSL EAB HMAC（base64url），与 `ZEK` 配对使用。未配置时 Worker 将拒绝运行。（仅 Cloudflare 用。） |

4. 添加 **Cron Trigger** `*/30 * * * *`（每 30 分钟一次）—— 驱动任务状态机和续签扫描。每次运行把未完成的任务推进一步，所以无人值守签发一张约需 7 小时（界面里的进度窗口会快得多）。间隔更短也可以；须保证 UTC 00:00 整点有一次运行，用于每日续签扫描
5. 部署

## CA 的续期建议（ARI）

支持 ACME 续期信息（[ARI，RFC 9773](https://www.rfc-editor.org/rfc/rfc9773)）的 CA 可以告诉客户端证书该在什么时候续期 —— 例如因为证书被吊销或 CA 一侧出了问题而需要比平时更早换证。MixSSL 会自动使用，无需任何配置：

- **提前续签。** 每天的续签扫描中，MixSSL 会对每张开启了自动续签的证书，向签发它的 CA 询问建议的续期时间窗口。窗口已经开始的，即使你设定的续签策略还没到时间，也会排上续签。ARI 只会让续签**更早**，不会比你的策略更晚；设为*手动*的证书不受影响。每次扫描最多检查 15 张，先查最先到期的。
- **标明是续签。** 续签订单会告诉 CA 它替换的是哪张证书（ARI 的 `replaces` 字段）—— 前提是旧证书由同一家 CA 签发、域名完全相同、且既没吊销也没过期。CA 拒绝该字段时，订单会自动去掉它重试。
- **哪些 CA 支持。** ZeroSSL、Google Trust Services 和 Let's Encrypt（自托管时）提供 ARI；AWS Certificate Manager 不提供，所以它的证书只按你的策略续签。

## 使用 AWS Certificate Manager

[AWS Certificate Manager](https://docs.aws.amazon.com/acm/latest/userguide/acm-acme.html) 可以作为 ACME 证书颁发机构为任何位置的服务器签发证书，AWS 不按证书收费（每月含一定额度的 ACME API 调用，详见 [AWS 定价](https://aws.amazon.com/certificate-manager/pricing/)）。它和其他 CA 的工作方式不同：

- 域名要**事先在 AWS 里验证**，每个域名加一条 CNAME 记录，所以签发证书时不会写任何 DNS 记录。域名的 DNS 托管在哪都行（不需要 Route 53），MixSSL 里也不必为它配置 DNS 账号。
- 证书有效期 **45 天**，密钥只支持 **RSA 2048** 和 **ECDSA P-384** —— 选 AWS 为 CA 时，密钥类型下拉框只提供这两种。

在 AWS 控制台里设置（示例用 us-east-1 区域）：

1. **创建 IAM 角色**，供外部帐号绑定使用（IAM → 角色 → 创建角色 → *自定义信任策略*）：

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "acm-acme.amazonaws.com" },
    "Action": ["sts:AssumeRole", "sts:TagSession", "sts:SetSourceIdentity"],
    "Condition": { "StringLikeIfExists": { "sts:SourceIdentity": "acm-acme-*" } }
  }]
}
```

   然后给该角色添加如下内联权限策略：

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["acm:RequestCertificate", "acm:RevokeCertificate"],
    "Resource": "*"
  }]
}
```

2. **创建 ACME 接入点**（ACM → ACME → Endpoints → Create ACME endpoint）。证书密钥类型选 **RSA 2048** 和 **ECDSA P-384**，联系邮箱选项**保持关闭**（MixSSL 注册帐号时不带联系邮箱）。状态变为 `ACTIVE` 后，复制**目录 URL**，形如 `https://acm-acme-enroll.<region>.api.aws/<id>/directory`。
3. **添加域名**（进入该接入点 → Domains → Add domain）：按需启用范围（本域名、子域名、通配符）。AWS 会给出一条 CNAME 记录，把它加到域名所在的 DNS 服务商（在 Cloudflare 上设为*仅 DNS*），等状态变为 `VALID`。域名若有 CAA 记录，必须允许 `amazon.com`。
4. **创建外部帐号绑定**（该接入点 → External account bindings → Create），选第 1 步的角色，过期时间留空。记下 **Key ID** 和 **MAC key**（MAC key 之后可用 `aws acm get-acme-external-account-binding-credentials` 再次取出）。
5. **在 MixSSL 里注册**：证书颁发机构 → AWS ACM → 填目录 URL，Key ID 填到 *EAB KID*，MAC key 填到 *EAB HMAC 密钥*。

**可选：从列表里选域名。** 再填一把 AWS 访问密钥（IAM 用户，只授予 `acm:ListAcmeEndpoints` 和 `acm:ListAcmeDomainValidations`）。这样新建或编辑证书时，MixSSL 会列出 AWS 上已验证的域名；不填则需自己输入域名。域名不必属于 MixSSL 里配置的任何 DNS 账号。

没有在 AWS 验证过的域名无法签发。和其他 CA 失败时一样，任务会回退到内置 CA，所以签发后请留意证书上显示的 CA。

## 自托管（Docker）

MixSSL 也能脱离 Cloudflare、作为自托管容器运行，基于同一份 worker 跑在 [workerd](https://github.com/cloudflare/workerd)（Cloudflare Workers 的开源内核）上。Cloudflare 的托管组件由你自己的替代：**D1 → [libSQL/sqld](https://github.com/tursodatabase/libsql) 数据库**做存储，**cron 触发器 → 一个每分钟的小 ticker**，去调用带 token 的 `POST /_cron` 端点（独立 workerd 没有托管 cron）。内置 CA 也随之改变：**在你自己的网络里 Let's Encrypt 是可达的**，所以容器自动注册 **Let's Encrypt** 作为零配置内置 CA（无需 EAB）。这里没有 `ZEK`/`ZEH` —— ZeroSSL EAB 是 Cloudflare 专属变量、容器里不存在。浏览器仍从公共 CDN 加载 UI，与 Cloudflare 上完全一致。

发布的镜像是 `ghcr.io/onegbnet/mixssl:latest`。一份开箱即用的 Docker Compose 文件和环境变量模板随本文档一起发布，名为 **`mixssl.yaml`** 和 **`mixssl.env`**。把 `mixssl.yaml` 存为 `compose.yaml`，设好 `MASTER` + `CRON`（以及可选的 `LOCK`），然后：

```sh
docker compose up -d
# 打开 http://localhost:8080
```

容器环境变量：

| 变量名 | 说明 |
|--------|------|
| `DATA`   | libSQL/sqld 的 HTTP URL（内置的 `sqld` 服务，例如 `http://sqld:8080`）。在 Cloudflare 上这是 D1 绑定。 |
| `MASTER` | 与 Cloudflare 相同的 32 字节 base64 AES-GCM 密钥。用 `openssl rand -base64 32` 生成。 |
| `CRON`   | 给每分钟 `POST /_cron` ticker 用的 Bearer token，驱动任务 + 续签。设任意随机串 —— 容器里无人值守自动化所必需。在 Cloudflare 上留空（由平台 cron 触发器驱动）。 |
| `LOCK`   | 可选的控制台密码 —— 同 Cloudflare。 |

（这里没有 `ZEK`/`ZEH` —— ZeroSSL EAB 仅 Cloudflare 用。）ZeroSSL、Google Trust Services 和 AWS Certificate Manager 仍可在界面里手动添加作为额外 CA。

其余一切 —— 一证混合多 DNS 账号/管理机构与多 CA、自动续签、CT 查询 —— 都与 Cloudflare 部署完全一致（且 Let's Encrypt 也可作为 CA，因为你的网络能连到它）。

---

# 混搭憑證（MixSSL）

單檔案 SSL 憑證簽發器，基於 ACME DNS-01，作為 Cloudflare Worker 執行。最核心的差異化：同一張憑證可跨同一 DNS 管理機構下的多個帳號（例如兩個 Cloudflare 帳號：個人 + 工作），也可以跨多個管理機構、並從 ZeroSSL / Google Trust Services / AWS Certificate Manager 中任選一個簽發 CA。這樣無論是分散在同一家管理機構不同帳號下的 zone，還是一半在 Cloudflare（國際）、一半在 DNSPod.cn（中國大陸）的 zone，都可以合到同一張終端憑證裡。系統指定一個**內建 CA**：首次執行時自動註冊，不可刪除，其他 CA 失敗時預設兜底。

在 Cloudflare 上，內建 CA 為 **ZeroSSL**：那裡無法使用 Let's Encrypt，因為 Cloudflare Workers 到 `acme-v02.api.letsencrypt.org` 的 TLS 交握會持續回傳 HTTP 525（該網路路徑上長期存在的已知問題）。所以在 Cloudflare 上 `ZEK` + `ZEH` Secret 為**必需**，用於首次執行時自動註冊 ZeroSSL；未設定時 Worker 會拒絕運作。**自我託管時，內建 CA 改為 [Let's Encrypt](https://letsencrypt.org)** —— 在你自己的網路裡可達、零配置、無需 EAB —— 因此自我託管下沒有 `ZEK`/`ZEH`（ZeroSSL EAB 是 Cloudflare 專屬變數）。見下方「自我託管」一節。

## 功能

- **一證多帳號、多管理機構混合** — 產品的核心差異化：一張憑證可同時涵蓋同一家 DNS 管理機構下多個帳號的 zone（例如兩個 Cloudflare 帳號），也可同時涵蓋多家管理機構。每個 zone 的 DNS-01 challenge 會自動用對應帳號簽署。目前支援的 DNS 管理機構：**Cloudflare（國際）** 與 **DNSPod.cn（中國大陸）**。
- **多 CA，依設定選擇** — ZeroSSL（透過 EAB 自動引導的內建 CA）、Google Trust Services（GCP Service Account 自動鑄造 EAB）、以及 **Let's Encrypt**（零配置、無需 EAB —— 自我託管時的內建 CA）。每個憑證設定單獨選定主 CA 與可選的回退鏈。Let's Encrypt **僅在自我託管時可用** —— Cloudflare Workers 連不到它（CF ↔ LE 的 HTTP 525 問題），所以在 Cloudflare 上內建 CA 是 ZeroSSL。也支援 **AWS Certificate Manager**，見[使用 AWS Certificate Manager](#使用-aws-certificate-manager)。
- **20 種語言 + 亮色/暗色模式** — 根據瀏覽器自動匹配語言，完整 RTL 支援；主題與語言偏好透過 cookie 持久化（在嚴格追蹤防護模式的瀏覽器下也工作）
- **自動續簽** — 每個設定可獨立策略：到期前 N 天、每月 1 日、到期週的指定星期、到期前一月末日，或手動；CA 透過 **ARI**（ACME 續期資訊）建議提前換證時也會提前續簽，見[CA 的續期建議](#ca-的續期建議ari)
- **四種金鑰類型** — EC P-384、RSA 2048、RSA 3072、RSA 4096。不再提供 ECDSA P-256；升級後，原為 P-256 的設定會切換為 P-384，其憑證自動重簽，以 P-256 金鑰註冊的 CA 帳號也會換成 P-384。下拉選單只列出所選 CA 能簽發的類型（AWS Certificate Manager：P-384 和 RSA 2048）
- **靜態加密** — 帳號 JWK 和 DNS 管理機構憑據用 `MASTER` 金鑰做 AES-GCM-256 加密
- **穩健吊銷** — 依 RFC 8555 §7.6 以憑證私鑰簽名，帳號輪換後仍可吊銷歷史憑證
- **任務狀態機** — cron 定時推進，冪等步驟，上游 CA 失敗時自動回退至內建 CA；已結束的任務及其日誌保留 30 天
- **危險區域** — 三種手動清除範圍：僅憑證 / 僅帳號 / 全部。schema 不相容的升級會在首次啟動時自動執行一次「全部」清除（避免舊欄位查詢導致阻塞 UI 的 500）
- **憑證透明度查詢** — 公開端點（無論 `LOCK` 是否設定均無需認證），代理 [crt.sh](https://crt.sh) CT 搜尋：`GET /{domain}` 渲染分頁 HTML 頁面，列出該域名及其子域名的所有 CT 日誌記錄（每頁 50 筆，依到期時間倒序，顯示主題、核發機構、有效期與匹配域名）；`GET /api/ct?domain={domain}` 以 JSON 形式回傳相同資料 `{ domain, certs: [{ id, url, not_before, not_after, subject, issuer, names }] }`。

## 設定步驟

1. 建立一個 Cloudflare Worker，將 `mixssl.js` 的內容貼入
2. 綁定一個 **D1 資料庫**，綁定名稱為 `DATA`
3. 設定以下**環境變數**（Settings > Variables）：

   | 變數名   | 類型   | 說明                                                                             |
   |----------|--------|---------------------------------------------------------------------------------|
   | `LOCK`   | Secret | 控制台存取密碼（3–64 位 ASCII 可列印字元，不含空格）。未設定則開放存取。         |
   | `MASTER` | Secret | 32 位元組 AES-GCM 金鑰，base64 編碼。可在瀏覽器主控台執行 `btoa(String.fromCharCode(...crypto.getRandomValues(new Uint8Array(32))))` 產生 |
   | `ZEK`    | Secret | **必需。** ZeroSSL EAB KID —— 內建 CA 引導用。未設定時 Worker 將拒絕運作。（僅 Cloudflare 用；自我託管下沒有 ZEK/ZEH —— 其內建 CA 是 Let's Encrypt。） |
   | `ZEH`    | Secret | **必需。** ZeroSSL EAB HMAC（base64url），與 `ZEK` 配對使用。未設定時 Worker 將拒絕運作。（僅 Cloudflare 用。） |

4. 新增 **Cron Trigger** `*/30 * * * *`（每 30 分鐘一次）—— 驅動任務狀態機和續簽掃描。每次執行把未完成的任務推進一步，所以無人值守簽發一張約需 7 小時（介面裡的進度視窗會快得多）。間隔更短也可以；須保證 UTC 00:00 整點有一次執行，用於每日續簽掃描
5. 部署

## CA 的續期建議（ARI）

支援 ACME 續期資訊（[ARI，RFC 9773](https://www.rfc-editor.org/rfc/rfc9773)）的 CA 可以告訴用戶端憑證該在什麼時候續期 —— 例如因為憑證被撤銷或 CA 一側出了問題而需要比平時更早換證。MixSSL 會自動使用，無需任何設定：

- **提前續簽。** 每天的續簽掃描中，MixSSL 會對每張開啟了自動續簽的憑證，向簽發它的 CA 詢問建議的續期時間窗口。窗口已經開始的，即使你設定的續簽策略還沒到時間，也會排上續簽。ARI 只會讓續簽**更早**，不會比你的策略更晚；設為*手動*的憑證不受影響。每次掃描最多檢查 15 張，先查最先到期的。
- **標明是續簽。** 續簽訂單會告訴 CA 它取代的是哪張憑證（ARI 的 `replaces` 欄位）—— 前提是舊憑證由同一家 CA 簽發、網域完全相同、且既沒撤銷也沒過期。CA 拒絕該欄位時，訂單會自動去掉它重試。
- **哪些 CA 支援。** ZeroSSL、Google Trust Services 和 Let's Encrypt（自我託管時）提供 ARI；AWS Certificate Manager 不提供，所以它的憑證只按你的策略續簽。

## 使用 AWS Certificate Manager

[AWS Certificate Manager](https://docs.aws.amazon.com/acm/latest/userguide/acm-acme.html) 可以作為 ACME 憑證頒發機構為任何位置的伺服器簽發憑證，AWS 不按憑證收費（每月含一定額度的 ACME API 呼叫，詳見 [AWS 定價](https://aws.amazon.com/certificate-manager/pricing/)）。它和其他 CA 的運作方式不同：

- 網域要**事先在 AWS 裡驗證**，每個網域加一條 CNAME 記錄，所以簽發憑證時不會寫任何 DNS 記錄。網域的 DNS 託管在哪都行（不需要 Route 53），MixSSL 裡也不必為它設定 DNS 帳號。
- 憑證有效期 **45 天**，金鑰只支援 **RSA 2048** 和 **ECDSA P-384** —— 選 AWS 為 CA 時，金鑰類型下拉選單只提供這兩種。

在 AWS 主控台裡設定（範例用 us-east-1 區域）：

1. **建立 IAM 角色**，供外部帳號綁定使用（IAM → 角色 → 建立角色 → *自訂信任政策*）：

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "acm-acme.amazonaws.com" },
    "Action": ["sts:AssumeRole", "sts:TagSession", "sts:SetSourceIdentity"],
    "Condition": { "StringLikeIfExists": { "sts:SourceIdentity": "acm-acme-*" } }
  }]
}
```

   然後替該角色加入如下內嵌權限政策：

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["acm:RequestCertificate", "acm:RevokeCertificate"],
    "Resource": "*"
  }]
}
```

2. **建立 ACME 端點**（ACM → ACME → Endpoints → Create ACME endpoint）。憑證金鑰類型選 **RSA 2048** 和 **ECDSA P-384**，聯絡信箱選項**保持關閉**（MixSSL 註冊帳號時不帶聯絡信箱）。狀態變為 `ACTIVE` 後，複製**目錄 URL**，形如 `https://acm-acme-enroll.<region>.api.aws/<id>/directory`。
3. **新增網域**（進入該端點 → Domains → Add domain）：按需啟用範圍（本網域、子網域、萬用字元）。AWS 會給出一條 CNAME 記錄，把它加到網域所在的 DNS 服務商（在 Cloudflare 上設為*僅 DNS*），等狀態變為 `VALID`。網域若有 CAA 記錄，必須允許 `amazon.com`。
4. **建立外部帳號綁定**（該端點 → External account bindings → Create），選第 1 步的角色，到期時間留空。記下 **Key ID** 和 **MAC key**（MAC key 之後可用 `aws acm get-acme-external-account-binding-credentials` 再次取出）。
5. **在 MixSSL 裡註冊**：憑證頒發機構 → AWS ACM → 填目錄 URL，Key ID 填到 *EAB KID*，MAC key 填到 *EAB HMAC 金鑰*。

**選用：從清單裡選網域。** 再填一把 AWS 存取金鑰（IAM 使用者，只授予 `acm:ListAcmeEndpoints` 和 `acm:ListAcmeDomainValidations`）。這樣新增或編輯憑證時，MixSSL 會列出 AWS 上已驗證的網域；不填則需自行輸入網域。網域不必屬於 MixSSL 裡設定的任何 DNS 帳號。

沒有在 AWS 驗證過的網域無法簽發。和其他 CA 失敗時一樣，任務會回退到內建 CA，所以簽發後請留意憑證上顯示的 CA。

## 自我託管（Docker）

MixSSL 也能脫離 Cloudflare、作為自我託管容器執行，基於同一份 worker 跑在 [workerd](https://github.com/cloudflare/workerd)（Cloudflare Workers 的開源核心）上。Cloudflare 的託管元件由你自己的替代：**D1 → [libSQL/sqld](https://github.com/tursodatabase/libsql) 資料庫**做儲存，**cron 觸發器 → 一個每分鐘的小 ticker**，去呼叫帶 token 的 `POST /_cron` 端點（獨立 workerd 沒有託管 cron）。內建 CA 也隨之改變：**在你自己的網路裡 Let's Encrypt 是可達的**，所以容器自動註冊 **Let's Encrypt** 作為零配置內建 CA（無需 EAB）。這裡沒有 `ZEK`/`ZEH` —— ZeroSSL EAB 是 Cloudflare 專屬變數、容器裡不存在。瀏覽器仍從公共 CDN 載入 UI，與 Cloudflare 上完全一致。

發布的映像是 `ghcr.io/onegbnet/mixssl:latest`。一份開箱即用的 Docker Compose 檔案和環境變數範本隨本文件一起發布，名為 **`mixssl.yaml`** 和 **`mixssl.env`**。把 `mixssl.yaml` 存為 `compose.yaml`，設好 `MASTER` + `CRON`（以及選用的 `LOCK`），然後：

```sh
docker compose up -d
# 開啟 http://localhost:8080
```

容器環境變數：

| 變數名 | 說明 |
|--------|------|
| `DATA`   | libSQL/sqld 的 HTTP URL（內建的 `sqld` 服務，例如 `http://sqld:8080`）。在 Cloudflare 上這是 D1 綁定。 |
| `MASTER` | 與 Cloudflare 相同的 32 位元組 base64 AES-GCM 金鑰。用 `openssl rand -base64 32` 產生。 |
| `CRON`   | 給每分鐘 `POST /_cron` ticker 用的 Bearer token，驅動任務 + 續簽。設任意隨機字串 —— 容器裡無人值守自動化所必需。在 Cloudflare 上留空（由平台 cron 觸發器驅動）。 |
| `LOCK`   | 選用的控制台密碼 —— 同 Cloudflare。 |

（這裡沒有 `ZEK`/`ZEH` —— ZeroSSL EAB 僅 Cloudflare 用。）ZeroSSL、Google Trust Services 和 AWS Certificate Manager 仍可在介面裡手動添加作為額外 CA。

其餘一切 —— 一證混合多 DNS 帳號/管理機構與多 CA、自動續簽、CT 查詢 —— 都與 Cloudflare 部署完全一致（且 Let's Encrypt 也可作為 CA，因為你的網路能連到它）。
