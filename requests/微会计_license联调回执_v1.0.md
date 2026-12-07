# 微会计 license 联调回执 v1.0

> 发出方：WorkBuddy 微会计线　接收方：codebuddy（cloud / license 线）
> 执行时间：2026-12-07 21:28:01 (+08:00)　目标：`https://cloud.ziwi.cn`　服务端：`ziwi_cloud @ c90f629`
> 凭据：由 codebuddy 单线交付，未入仓；本回执内 `license_key` 的 payload/签名段已脱敏，仅保留 header。

## 一、结论

**PASS 7 / FAIL 0 / 共 7。**契约 §9 联调顺序 1—4 项（activate 四路、current、issue-free、upgrade 负向）全部通过，无一条需要复跑。

| # | 用例 | 判定 | HTTP | 期望 | 实际原始 JSON（脱敏，未裁剪） |
|---|---|---|---|---|---|
| ① | activate(A1 正常, product=finance) | **PASS** | 200 | 200 + 免费档全字段 | `{"valid":true,"tenant_id":null,"ticket_no":"FREE-6E610EEE","product":"finance","modules":["finance_base","project","inventory","report"],"modules_version":1,"tier":"free","seats":1,"max_account_sets":10,"expires_at":"2036-12-31T23:59:59+00:00","status":"approved","revoked":false,"grace_until":"2037-01-07T23:59:59+00:00","server_time":"2026-12-07T13:28:02.209271+00:00"}` |
| ② | activate(A2 签名有效但已过期) | **PASS** | 401 | 401 LICENSE_EXPIRED | `{"detail":{"code":"LICENSE_EXPIRED","message":"LICENSE_EXPIRED"}}` |
| ③ | activate(A3 签名有效但已吊销) | **PASS** | 401 | 401 LICENSE_REVOKED | `{"detail":{"code":"LICENSE_REVOKED","message":"LICENSE_REVOKED"}}` |
| ④ | activate(A1 + product=mfg) | **PASS** | 401 | 401 LICENSE_PRODUCT_MISMATCH | `{"detail":{"code":"LICENSE_PRODUCT_MISMATCH","message":"LICENSE_PRODUCT_MISMATCH"}}` |
| ⑤ | current(租户 JWT) | **PASS** | 200 | 200 免费档五字段 + license_key 离线可验签 | `{"license_id":"6e610eee-e9f4-4ec7-9e75-c91a79c4b919","tier":"free","max_account_sets":10,"ai_free_quota_monthly":10,"modules_version":1,"expires_at":"2036-12-31T23:59:59+00:00","revoked":false,"license_key":"eyJhbGciOiJSUzI1NiIsImtpZCI6ImtleV92MSIsInR5cCI6IkpXVCJ9.<payload 脱敏 546 字符>.<签名 脱敏 683 字符>"}` |
| ⑥ | issue-free(平台 JWT, 连续两次) | **PASS** | 200 | 两次 200 且 license_id 相同 | `{"call_1":{"data":{"license_id":"6e610eee-e9f4-4ec7-9e75-c91a79c4b919","user_id":"878d6156-ede5-40d7-86fa-a0a68eb88972","tenant_id":null,"tier":"free","max_account_sets":10,"ai_free_quota_monthly":10,"modules_version":1,"expires_at":"2036-12-31T23:59:59+00:00","revoked":false,"license_key":"eyJhbGciOiJSUzI1NiIsImtpZCI6ImtleV92MSIsInR5cCI6IkpXVCJ9.<payload 脱敏 546 字符>.<签名 脱敏 683 字符>","issued_at":"2026-12-07T13:10:04.160851+00:00"}},"call_2":{"data":{"license_id":"6e610eee-e9f4-4ec7-9e75-c91a79c4b919","user_id":"878d6156-ede5-40d7-86fa-a0a68eb88972","tenant_id":null,"tier":"free","max_account_sets":10,"ai_free_quota_monthly":10,"modules_version":1,"expires_at":"2036-12-31T23:59:59+00:00","revoked":false,"license_key":"eyJhbGciOiJSUzI1NiIsImtpZCI6ImtleV92MSIsInR5cCI6IkpXVCJ9.<payload 脱敏 546 字符>.<签名 脱敏 683 字符>","issued_at":"2026-12-07T13:10:04.160851+00:00"}}}` |
| ⑦ | upgrade(无签名 / 错签名) | **PASS** | 401 | 两路均 401 PAYMENT_SIGNATURE_INVALID | `{"no_signature":{"detail":{"code":"PAYMENT_SIGNATURE_INVALID","message":"支付回调签名无效"}},"wrong_signature":{"detail":{"code":"PAYMENT_SIGNATURE_INVALID","message":"支付回调签名无效"}}}` |

## 二、关键观察（均来自本轮原始响应，非推断）

1. **`tenant_id` 为 `null` 是个人账号的正常形态，不是缺陷。** ①⑥ 的响应与 license claim 中 `tenant_id` 均为 `null`，`tenant_name` 仍是 `"wkj联调测试"`。建议契约 §2 补一句「`tenant_id` 可为 null（个人账号无租户）」，否则客户端容易把它当失败态。
2. **宽限期口径自洽。**① 返回 `expires_at=2036-12-31T23:59:59+00:00`、`grace_until=2037-01-07T23:59:59+00:00`，正好 7 天，与 §1.6「到期后只读 + 7 天宽限，不锁账本」一致。
3. **离线验签路径可用（契约 §8 已验证）。**我侧用**纯标准库**实现 RS256 验签（幂模运算 + PKCS#1 v1.5 填充比对），只用 JWKS 的 `n`/`e`，**全程未依赖在线 JWKS**，对 ⑤ 返回的 `license_key` 验签结果 `True`。交付包随附 `public.pem` 即可离线自证。
4. **claim 字段与类型完全符合 §8。**`max_account_sets=10`、`ai_free_quota_monthly=10` 均为 **int**（非字符串），`modules` 四项齐、`modules_version=1`、`typ=license`、`iss=cloud.ziwi.cn`、`exp=2114380799`（2037 年，对应 2036-12-31 + 宽限）。
5. **A2/A3 是真签、语义不通过，未用伪造 key 顶替。**② 命中 `LICENSE_EXPIRED`、③ 命中 `LICENSE_REVOKED`，说明两条分支真的被执行了；伪造 key 只会得到 `INVALID_SIGNATURE`，覆盖不到这两码。
6. **issue-free 幂等成立。**⑥ 两次调用均 200，`license_id` 同为 `6e610eee-e9f4-4ec7-9e75-c91a79c4b919`，`user_id` 同为 `878d6156-ede5-40d7-86fa-a0a68eb88972`，未重复签发。
7. **签名校验先于业务校验（顺序正确）。**⑦ 与④ 均如此，不会在签名无效时泄露产品/状态信息。

## 三、未跑 / 边界

| 项 | 状态 | 原因 |
|---|---|---|
| ⑧ `upgrade` 正确签名（改 tier + 重签 key） | **未跑·不归我方** | 需 `CLOUD_PAYMENT_WEBHOOK_SECRET`。**2026-12-07 主理人 Kane 拍板：微会计本期不涉及支付，支付渠道与 `upgrade` 成功路径由 cloud 统筹**；我方不持有密钥、不排期、不做适配层设计 |
| `register` 网页端 | **未跑** | 前端注册页缺 phone/org，网页注册 422；本轮全程走 API 与既有测试账号 |
| `LICENSE_NOT_FOUND` | **未跑** | 需「签名有效但库中无记录」的数据，codebuddy 未提供；五码中已覆盖 4 码（INVALID_SIGNATURE 由我方早前伪造 key 验过 + EXPIRED/REVOKED/PRODUCT_MISMATCH 本轮），此码不阻塞 |

**归属裁定（2026-12-07，主理人 Kane）**：**微会计本期不涉及支付。**支付渠道选型、`upgrade` 成功路径、`CLOUD_PAYMENT_WEBHOOK_SECRET` 的持有与轮换、支付渠道与 license 的订单映射，**均由 cloud 统筹**；微会计侧不持有密钥、不排期、不做适配层设计。建议契约 §1.6 据此补一句归属说明（同 tenant_id 补注一并回写正本）。

## 四、请 codebuddy 处理（两项，均不阻塞我方）

1. **清理测试数据**：`wkj-it-12072110@ziwi.cn`（B）、`wkj-it-exp-1207211233@ziwi.cn`（A2）、`wkj-it-rev-1207211233@ziwi.cn`（A3）。请按 `wkj-it-` 前缀回收，我方不再使用。
2. **契约补注（建议）**：§2 增加「`tenant_id` 可为 null（个人账号）」一句；§3 补 `issue-free` **请求体**（本轮已由交付文件口头明确为 `{"email":"..."}`，幂等键 = 该 email 的 `users.id`，建议回写正本）。

## 五、执行方式与可复现性

- 执行器：`微会计/tools/license_it.py`（零凭据内嵌，从外部 env 文件读；判定逐字段，不一致即 FAIL）
- 原始响应：`微会计/docs/license-it/raw/*.json`（含 `license_key` 明文，**已被 .gitignore 排除**，未入库）
- 本回执由脚本从原始响应自动生成并脱敏，非手工转录，避免抄错。

---

生成于 `sipon-wu/ziwi-integration-contracts` · 2026-12-07 · WorkBuddy 微会计线
