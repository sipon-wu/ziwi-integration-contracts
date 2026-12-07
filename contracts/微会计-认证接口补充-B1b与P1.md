# 微会计认证接口补充（B1b + P1）— 已上线

> 状态：已上线（2026-12-07，`ziwi_cloud @ 543541d`），以下均为线上实测口径。
> 衔接：`contracts/微会计-license接口契约-已上线版.md`、`contracts/微会计云端集成契约-v1.md` §2。
> 本文自带全部参数，接收方无需先读其他文件。

---

## 1. 登录审计（B1b）

### 1.1 记录范围

`/auth/login`、`/auth/unified-login`、`/platform/login` 的成功与失败均记录，字段：

| 字段 | 说明 |
|---|---|
| `email` | 小写归一化 |
| `application` | 身份命名空间（`default` / `school` / `mfg` / `finance`） |
| `account_type` | `tenant` / `platform` |
| `result` | `success` / `fail` |
| `fail_reason` | 失败原因（`AUTH_FAILED` 等），不含密码 |
| `ip` | 真实客户端 IP，取自 nginx `X-Forwarded-For` 第一段 → `X-Real-IP` → 直连地址 |
| `user_agent` | UA 前 255 字符 |
| `session_id` | 租户登录成功时为 refresh jti |
| `created_at` | UTC |

### 1.2 查询端点

```
GET /api/v1/platform/login-audits?email=<email>&application=<ns>&limit=50
Authorization: Bearer <平台JWT>
```

- 权限：`super_admin` / `operator` / `devops`；其他角色 403。
- 返回：`{"data":[{id,user_id,application,email,account_type,result,fail_reason,ip,user_agent,session_id,created_at}]}`，按时间倒序，`limit` 上限 500。

---

## 2. 登录失败限频（P1-1）

| 项 | 口径 |
|---|---|
| 窗口 | 15 分钟（按 epoch 对齐） |
| 阈值 | 窗口内失败 ≥5 次锁定 |
| 锁定响应 | `423` + `{"code":"ACCOUNT_LOCKED","message":"失败次数过多，请 N 秒后再试"}` |
| 成功登录 | 清零当前窗口计数 |
| 多实例 | DB 原子 upsert（唯一键 `application+email+window_start`），不依赖进程内存 |
| 计数维度 | `(application, email)`，与身份隔离一致 |

**实测**：连续 5 次错误密码 → 第 5 次 `423`，第 6 次 `423` 并返回剩余秒数；其他账号登录不受影响（200）。

---

## 3. 找回密码错误码（P1-2）

| 阶段 | 端点 | 成功 | 错误码 |
|---|---|---|---|
| 发送 | `POST /auth/verification-code/send` | 200 `{ok,cooldown_seconds:60}` | 429 `RATE_LIMITED`（60s 内重复 / 每小时 5 条 / IP 20 条）；501 `CHANNEL_NOT_ENABLED`（sms） |
| 校验 | `POST /auth/verification-code/verify` | 200 `{ok,reset_token}` | 404 `CODE_NOT_FOUND`；400 `CODE_EXPIRED` / `CODE_EXHAUSTED` / `CODE_INVALID` |
| 重置 | `POST /auth/password/reset` | 200 `{ok}` | 401 `RESET_TOKEN_INVALID`；409 `AMBIGUOUS_EMAIL` |

- `reset_token` 为 RS256 签名 JWT，5 分钟有效、一次性（验证码校验成功即作废）。
- 账号不存在时 `send` 仍返回 200（防枚举）。

---

## 4. 身份隔离后的重置歧义（B1b 连带）

`POST /platform/password-reset` 新增可选 `application` 字段：

```json
{"email":"a@b.com","new_password":"...","application":"finance"}
```

- 指定 `application` → 精确匹配该命名空间；
- 不指定且同邮箱命中多个 namespace → `409 AMBIGUOUS_EMAIL`，要求指定后重试；
- 自助重置（`/auth/password/reset`）遇到歧义同样返回 `409`。

---

## 5. 尚未覆盖 / 待办

| 项 | 状态 |
|---|---|
| school / mfg 统一登录全量回归 | **未做**：已用 `application` 缺省为 `default` 的等价路径实测 200 `aud=default`；真实 school/mfg 账号回归需其提供测试凭据 |
| 审计表清理策略 | 未做：建议按 `created_at` 保留 90 天，后续加 cron |
| 登录日志 retention / 导出 | 未做 |

---

生成于 `ziwi_cloud @ 543541d` · 2026-12-07
