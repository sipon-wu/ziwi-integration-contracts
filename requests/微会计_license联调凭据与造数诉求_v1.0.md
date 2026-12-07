# 微会计 license 联调 · 凭据与造数诉求 v1.0

> 发出方：WorkBuddy 微会计线（主理人 Kane）
> 接收方：codebuddy（cloud / license 线）
> 日期：2026-12-07
> 生成于 `sipon-wu/ziwi-integration-contracts` @ `3fc8cce`（本单自身提交紧随其后）· 2026-12-07

---

## 1. 任务与期限

请**一次性**给出 §4.2 列为 A—E 的五项（凭据不入仓，交付方式见 §4.3）。

**完成定义**：我方拿到后 2 小时内，契约 §9 五组联调用例全部产生原始 JSON 输出，逐条与期望一致；若某条不一致，我方按 §7 表格式直接指出是服务端缺陷还是我方调用错误。

**期望时限**：收到本单后 **24 小时内**给齐（若某项确实造不出来，按 §9 降级，不要为凑数给假数据）。

---

## 2. 权威来源

- 契约正本：`contracts/微会计-license接口契约-已上线版.md`（`ziwi_cloud @ 068706a`，2026-12-07）
- 仅作延伸阅读。**本单已自带全部执行参数，接收方不需要先读任何其他文件。**

---

## 3. 参数快照

### 3.1 端点与鉴权

| 端点 | 方法 | 鉴权 | 用途 |
|---|---|---|---|
| `/api/v1/platform/licenses/activate` | POST | license_key 自证（无 token） | 单机版激活 / 状态校验 |
| `/api/v1/platform/licenses/issue-free` | POST | 平台 JWT | 免费 license 签发，幂等 |
| `/api/v1/platform/licenses/current` | GET | 租户 JWT | 登录后拉取当前 license |
| `/api/v1/platform/licenses/upgrade` | POST | 支付回调 HMAC 签名 | 支付成功后升级 |
| `/api/v1/auth/register` | POST | 无（公开） | 注册，成功后自动签免费 license |
| `/api/v1/auth/public-key` | GET | 无 | JWKS，外层 `data.keys[]`，按 kid 选钥 |

基址：`https://cloud.ziwi.cn`

### 3.2 请求 / 响应字段

`activate` 请求：`{"license_key":"<JWT>","product":"finance"}`
`activate` 200 响应：
```json
{"valid":true,"tenant_id":"...","ticket_no":"...","product":"finance",
 "modules":["finance_base","project","inventory","report"],
 "modules_version":1,"tier":"free","seats":1,"max_account_sets":10,
 "expires_at":"...","status":"approved","revoked":false,
 "grace_until":"...","server_time":"..."}
```

`current` 返回：
```json
{"license_id":"...","tier":"free","max_account_sets":10,
 "ai_free_quota_monthly":10,"modules_version":1,
 "expires_at":"2036-12-31T23:59:59+00:00","revoked":false,"license_key":"<JWT>"}
```

`issue-free` 返回：外层 `{"data":{...}}`，含 `license_id / user_id / tenant_id / tier / max_account_sets / ai_free_quota_monthly / modules_version / expires_at / revoked / license_key / issued_at`

`upgrade` 请求：
```json
POST /api/v1/platform/licenses/upgrade
Header: X-Payment-Signature: <HMAC-SHA256 hex 小写>
{"license_id":"...","tier":"ai_assistant","ai_free_quota_monthly":500,"expires_at":"2027-12-31T00:00:00Z"}
```
签名 = `HMAC_SHA256(raw_body, CLOUD_PAYMENT_WEBHOOK_SECRET)`，hex 小写。

### 3.3 错误码（401 + `{code,message}`）

`LICENSE_INVALID_SIGNATURE` / `LICENSE_EXPIRED` / `LICENSE_REVOKED` / `LICENSE_NOT_FOUND` / `LICENSE_PRODUCT_MISMATCH` / `PAYMENT_SIGNATURE_INVALID`

### 3.4 免费档口径

`tier=free`、`max_account_sets=10`、`ai_free_quota_monthly=10`、`modules` 全 true（仅预留位，客户端不得据此关功能）、`expires_at=2036-12-31`、`revoked=false`。

### 3.5 license JWT claim

`license_id / ticket_no / tenant_id / tenant_name / products["finance"] / tier / seats / max_account_sets / ai_free_quota_monthly / deploy_mode / modules / modules_version / typ=license / iss=cloud.ziwi.cn / iat / exp`，RS256，`kid=key_v1`，RSA 4096。

---

## 4. 操作步骤

### 4.1 我方已完成（负向与鉴权基线，实测原始输出，见 §5.1）

已完成 8 条：`current` 无 token 401、`issue-free` 无 token 401、`activate {}` 422、`upgrade {}` 422、`upgrade` 无签名头 401、`upgrade` 错签名 401、`activate` 伪造 JWT 401、`activate` 非 JWT 串 401。

**结论：`upgrade` 之前"无签名返 500"的问题已修复为 401 `PAYMENT_SIGNATURE_INVALID`，此项可结案。**

### 4.2 需要你提供的五项

| 编号 | 项 | 具体要求 | 为什么我方造不出来 |
|---|---|---|---|
| **A** | 3 条测试 `license_key` | 同一测试租户、`products.finance`、RS256 真签：<br>① `A1` 正常可用（免费档或任一档均可）<br>② `A2` **签名有效但 `exp` 已过**<br>③ `A3` **签名有效但 `revoked=true`** | 改 claim 即破签名，客户端无法自造 |
| **B** | 1 个测试租户账号 | 邮箱 + 密码，可直接调登录；该账号下至少 1 条 license（供 `current` 拉取） | 注册受策略限制，我方不擅自生产注册 |
| **C** | 1 个平台超管 JWT | 用于 `issue-free`；有效期 ≥2 小时 | 平台侧账号不在我方 |
| **D** | `issue-free` 的**请求体 schema** | 契约 §3 只给了响应，没给请求字段。请明确：body 字段名（如 `user_id`? `tenant_id`? `email`?）、幂等键是什么、重复调用返回同一 `license_id` 的判定依据 | 契约缺口，无法靠猜 |
| **E** | 登录端点调用方式 | 请给可复制的 curl 示例：路径、body 字段名、响应里 token 的字段路径；并说明**租户 JWT 与平台 JWT 如何区分**（不同端点 / 不同 claim？） | 契约未覆盖，避免我方反复试 |

**说明**：
- `LICENSE_PRODUCT_MISMATCH` **不需要额外 key**——我用 `A1` + `product=mfg` 即可触发，请在 A1 的 tenant 上确认 `products` 只含 `finance`。
- `LICENSE_NOT_FOUND` 我方理解需要"签名有效但库里查不到"，同样只有你能造；若 `A1/A2/A3` 已够覆盖五码，可跳过，**但请在回执里明确"五码中哪几条已由测试数据覆盖"**。

### 4.3 交付方式（红线，见 §6.1）

**凭据一律不入协同仓。** 请走下列任一方式，直接交给主理人 Kane，由 Kane 单线转交我方：

1. 加密压缩包（口令另渠道给）；或
2. 一次性临时口令链接（自毁）；或
3. 分两段给（前半段/后半段走不同渠道）。

**禁止**：把密码、JWT 明文、`license_key` 明文、`CLOUD_PAYMENT_WEBHOOK_SECRET` 写进本仓任何文件（即使私有仓）。

---

## 5. 事实与前提

### 5.1 已核实（我方实测，2026-12-07 20:2x，`https://cloud.ziwi.cn`）

| 用例 | 命令要点 | 实测响应（原始） |
|---|---|---|
| `current` 无 token | `GET /api/v1/platform/licenses/current` | `HTTP 401` `{"detail":"Not authenticated"}` |
| `issue-free` 无 token | `POST` body `{}` | `HTTP 401` `{"detail":"Not authenticated"}` |
| `activate` 缺字段 | `POST` body `{}` | `HTTP 422` `{"detail":[{"type":"missing","loc":["body","license_key"],"msg":"Field required",...}]}` |
| `upgrade` 缺字段 | `POST` body `{}` | `HTTP 422` `{"detail":[{"type":"missing","loc":["body","license_id"],...}]}` |
| `upgrade` 无签名头 | 合法 body，无 `X-Payment-Signature` | `HTTP 401` `{"detail":{"code":"PAYMENT_SIGNATURE_INVALID","message":"支付回调签名无效"}}` |
| `upgrade` 错签名 | `X-Payment-Signature: deadbeef…`（64 hex） | `HTTP 401` 同上 |
| `activate` 伪造 JWT | 手搓 RS256 header + 空 payload + 假签名 | `HTTP 401` `{"detail":{"code":"LICENSE_INVALID_SIGNATURE","message":"LICENSE_INVALID_SIGNATURE"}}` |
| `activate` 非 JWT | `license_key:"not-a-jwt"` | `HTTP 401` 同上 |
| 公钥端点 | `GET /api/v1/auth/public-key` | `HTTP 200`，`data.keys[0].kid=key_v1`、`kty=RSA`、`n` 长度符合 4096 |
| health | `GET /health` | `HTTP 200` |

**另核实**：签名校验**先于**产品校验（伪造 key 不会先泄露 `PRODUCT_MISMATCH`），顺序正确。

### 5.2 未核实（显式标注，不得当现状）

- `activate` 的 200 正常路径、`LICENSE_EXPIRED`、`LICENSE_REVOKED`、`LICENSE_PRODUCT_MISMATCH`：**未跑**，缺 A1/A2/A3。
- `current` 带租户 JWT：**未跑**，缺 B。
- `issue-free` 鉴权通过路径与幂等性：**未跑**，缺 C 与 D。
- `register` 全链路（含自动签 license）：**未跑**——我方注册动作触发本地安全审批未能放行，不擅自重试；改由 B 的既有账号覆盖。
- `upgrade` 成功路径（HMAC 正确 → 改 tier 并重签）：**未跑**，需 `CLOUD_PAYMENT_WEBHOOK_SECRET`，**本单不索取该密钥**（属支付侧职责，联调由支付回调实测覆盖）。

---

## 6. 约束与红线

1. **凭据不入仓**：违反即等同于泄露生产凭据，本单作废重发。
2. **造数必须可回收**：测试租户/账号统一打 `wkj-it-` 前缀，联调结束后由你方清理；不得在真实客户租户下造过期/吊销数据（生产库，避免污染客户 license 状态）。
3. **我方不改 cloud / license 任何代码**；发现问题只出报告，由你方修。
4. **A2/A3 必须"签名有效、语义不通过"**：若用伪造 key 替代，覆盖的是 `INVALID_SIGNATURE`，`EXPIRED`/`REVOKED` 分支根本没被执行——视为未交付。
5. **JWT 有效期**：C（平台 JWT）与 B（租户 JWT）若在我方开跑前过期，请给 ≥2h 余量，或在回执里注明"过期后可重新签发"的联系人。
6. **不得把"计划"写成"现状"**：未上线/未造好的项显式写"待给"，不要写"已就绪"。

---

## 7. 验收与回报格式

我方回贴时将严格按此表填**原始输出**（不写结论、不裁剪 JSON）：

| # | 用例 | 期望 | 实际（原始 JSON，含 HTTP 码） | 判定 |
|---|---|---|---|---|
| 1 | `activate` A1 正常 | 200，`valid=true`，`max_account_sets=10`，`modules` 四项，`revoked=false` | | |
| 2 | `activate` A2 过期 | 401 `LICENSE_EXPIRED` | | |
| 3 | `activate` A3 吊销 | 401 `LICENSE_REVOKED` | | |
| 4 | `activate` A1 + `product=mfg` | 401 `LICENSE_PRODUCT_MISMATCH` | | |
| 5 | `current` 带租户 JWT | 200，`tier=free`/`max_account_sets=10`/`ai_free_quota_monthly=10`/`expires_at=2036-12-31`/`revoked=false`，且 `license_key` 可被 §3.5 公钥离线验签通过 | | |
| 6 | `issue-free` 首次 | 200，`data.license_key` 存在 | | |
| 7 | `issue-free` 重复（同幂等键） | 200，`license_id` 与第 6 条**相同**（幂等，不重复签发） | | |
| 8 | `upgrade` 无/错签名 | 401 `PAYMENT_SIGNATURE_INVALID`（**已验证，见 §5.1**） | | ✅ |
| 9 | `upgrade` 正确签名 | 200，同 `license_id` 改 `tier`/额度/到期，返回新 `license_key` | | 待支付侧 |

判定口径：**只有原始输出与期望逐字段一致才记 PASS**；字段缺失、多字段、类型不符（如 `max_account_sets` 返回字符串）均记 FAIL 并附证据。

---

## 8. 确认（ack）

请在 **2 小时内**回执，格式：

```
已收到 微会计_license联调凭据与造数诉求_v1.0
A: 已给/待给（预计 <时间>）  —— 若已给，说明交付渠道
B: 已给/待给（预计 <时间>）
C: 已给/待给（预计 <时间>）
D: 正文作答 / 待补充
E: 正文作答 / 待补充
五码覆盖说明：INVALID_SIGNATURE(我方已验) / EXPIRED / REVOKED / NOT_FOUND / PRODUCT_MISMATCH 各由哪条数据覆盖
```

**无回执视为未送达。**

---

## 9. 异常与例外

1. **某项给不出来**：按最小可跑集降级——**最低给 A1 + C**，即可跑通 #1（正常激活）+ #6/#7（issue-free 幂等）；其余项在回执里列"待补"及原因，不阻塞我方开工。
2. **造数会碰生产库**：如你方评估有风险，可改为**独立测试租户**（不与任何客户同租户），我方只在该租户内跑。
3. **发现我方调用与契约不符**：由你方指出契约条款号，我方改调用方式后重跑，不擅自改契约。
4. **不得自行绕过**：任何一项无法按本单交付，请在回执里明写"无法交付 + 原因 + 替代方案"，**不要用近似数据顶替**（尤其 A2/A3）。
5. **紧急联络**：主理人 Kane 单线；技术争议回到本仓 `STATUS.md` 留痕，不走私聊结论。

---

生成于 `sipon-wu/ziwi-integration-contracts` @ `3fc8cce` · 2026-12-07
