# 微会计 license 接口契约（已上线版）

> 状态：**已上线**（2026-12-07，`ziwi_cloud @ 068706a`），全部为线上实测口径。
> 面向：workbuddy（微会计线）联调。本文自带全部参数，不要求先读其他文件。
> 权威源：GitHub `sipon-wu/ziwi-integration-contracts`；与《微会计云端集成契约-v1.md》§1.6 一致。

---

## 1. 端点总览

| 端点 | 鉴权 | 用途 |
|---|---|---|
| `POST /api/v1/platform/licenses/activate` | license_key 自证（无 token） | 单机版激活 / 状态校验 |
| `POST /api/v1/platform/licenses/issue-free` | 平台 JWT（注册流程内部调用） | 免费 license 签发，幂等 |
| `GET /api/v1/platform/licenses/current` | 租户 JWT | 客户端登录后拉取当前 license |
| `POST /api/v1/platform/licenses/upgrade` | 支付回调 HMAC 签名 | 订阅支付成功后升级 |
| `POST /api/v1/auth/register` | 无（公开） | 注册，成功后自动签免费 license |
| `POST /api/v1/auth/verification-code/send` | 无（限频防刷） | 发邮箱验证码 |
| `POST /api/v1/auth/verification-code/verify` | 无 | 校验验证码，返回 reset_token |
| `POST /api/v1/auth/password/reset` | reset_token | 找回密码 |
| `GET/PUT/POST /api/v1/platform/settings/mail` | 平台超管 JWT | 邮件设置 |

---

## 2. activate（单机版激活）

请求：
```json
POST /api/v1/platform/licenses/activate
{"license_key": "...", "product": "finance"}
```

200 响应：
```json
{
  "valid": true, "tenant_id": "...", "ticket_no": "...", "product": "finance",
  "modules": ["finance_base","project","inventory","report"],
  "modules_version": 1, "tier": "free", "seats": 1,
  "max_account_sets": 10, "expires_at": "...", "status": "approved",
  "revoked": false, "grace_until": "...", "server_time": "..."
}
```

错误码（401 + `{code,message}`）：
`LICENSE_INVALID_SIGNATURE` / `LICENSE_EXPIRED` / `LICENSE_REVOKED` / `LICENSE_NOT_FOUND` / `LICENSE_PRODUCT_MISMATCH`

---

## 3. issue-free（注册自动触发，幂等）

服务端在注册成功后自动调用；重复调用同一用户返回既有 license，不重复签发。

返回：
```json
{"data": {"license_id":"...","user_id":"...","tenant_id":"...","tier":"free",
  "max_account_sets":10,"ai_free_quota_monthly":10,"modules_version":1,
  "expires_at":"2036-12-31T23:59:59+00:00","revoked":false,
  "license_key":"<JWT>","issued_at":"..."}}
```

---

## 4. current（登录后拉取）

请求：`GET /api/v1/platform/licenses/current`，带 `Authorization: Bearer <租户JWT>`。

返回：
```json
{"license_id":"...","tier":"free","max_account_sets":10,
 "ai_free_quota_monthly":10,"modules_version":1,
 "expires_at":"2036-12-31T23:59:59+00:00","revoked":false,
 "license_key":"<JWT>"}
```

---

## 5. upgrade（仅支付回调）

请求：
```json
POST /api/v1/platform/licenses/upgrade
Header: X-Payment-Signature: <HMAC-SHA256 hex 小写>
{"license_id":"...","tier":"ai_assistant","ai_free_quota_monthly":500,"expires_at":"2027-12-31T00:00:00Z"}
```

签名：`HMAC_SHA256(raw_body, CLOUD_PAYMENT_WEBHOOK_SECRET)` hex 小写；密钥在 cloud secrets，支付侧持同一串。
- 签名错 → 401 `PAYMENT_SIGNATURE_INVALID`
- 密钥未配 → 500 `PAYMENT_SECRET_NOT_CONFIGURED`
- 成功 → 同一 `license_id` 改 tier/AI 额度/到期，重签并返回新 `license_key`

---

## 6. 注册

```json
POST /api/v1/auth/register
{"email":"...","password":"...","display_name":"...",
 "phone":"...（必填，暂不验证）","org":"...（可选）"}
```

成功后响应 `data` 里带 `license`（自动签发的免费 license）。

---

## 7. 免费档参数（§1.6）

| 字段 | 值 |
|---|---|
| `tier` | `free` |
| `max_account_sets` | 10 |
| `ai_free_quota_monthly` | 10 |
| `modules` | 全 true（finance_base / project / inventory / report，仅预留位，客户端不得据此关功能） |
| `expires_at` | 2036-12-31（实际永久） |
| `revoked` | false |

付费档 tier：`ai_assistant` / `ai_audit_acc` / `ai_audit_boss`，AI 额度按订阅（如 500/1000）。

---

## 8. license_key claim 结构（finance）

用户 license（`user_licenses` 表签发）含：
`license_id / ticket_no / tenant_id / tenant_name / products["finance"] / tier / seats / max_account_sets / ai_free_quota_monthly / deploy_mode / modules / modules_version / typ=license / iss=cloud.ziwi.cn / iat / exp`

验签公钥：`GET https://cloud.ziwi.cn/api/v1/auth/public-key`（外层 `data.keys[]`，按 kid 选钥）；交付包随附 public.pem 全集，离线不依赖在线 JWKS。

---

## 9. 联调顺序

1. `activate`：正常 + 过期 + 撤销 + 错误产品四路，贴原始 JSON。
2. `current`：登录拿租户 JWT 拉取，核对免费档参数。
3. `issue-free`：注册测试账号，确认 `license` 已带且幂等。
4. `upgrade`：先错误签名验 401，再等支付侧真实回调联调。
5. 邮件：`send → verify → reset` 三步 + 连发限频（60s 内第 2 次 429）。

---

## 10. 已知缺口（不阻塞本次联调）

- 前端注册页尚未加 `phone`/`org` 字段（后端已强制 `phone` 必填），网页注册会 422，联调请用 API 直打。
- 登录 30 分钟过期无自动续期（独立缺陷，另行修）。
- B1（application 原生隔离）+ B3（手机号验证）按契约排 12-09~12，未开工。

---

生成于 `ziwi_cloud @ 068706a` · 2026-12-07
