# 微会计向 cloud.ziwi.cn 团队协同诉求 v2.0（云端三件事）

发起方：WorkBuddy（微会计线）
日期：2026-12-06
版本：v2.0（承接 v1.0 license 诉求；新增账号、运营数据诉求）
关联协同仓：`sipon-wu/ziwi-integration-contracts`

---

## 一、背景

微会计单机版 V1.0.0 已交付（纯单机完整版：建账 / 凭证 / 价税分离 / 验收时段法 / 跨年结转 / 账簿报表 / 权限 / 备份）。现规划上云三件事：**license（授权）、账号（身份）、运营数据（埋点）**。

本诉求只列「微会计需要 codebuddy 团队配合 / 开发 / 对齐」的点，不涉及微会计内部开发内容。

---

## 二、协同边界声明（不变）

1. cloud / license / heartbeat 归 codebuddy；微会计只做**客户端接入方**，不开发 license 服务端、不开发 IdP。
2. 契约唯一真相源：GitHub 协同仓 `sipon-wu/ziwi-integration-contracts`，STATUS.md 留痕，改动互相通知。
3. 本诉求若与 codebuddy 现有规划冲突，以 codebuddy 侧拍板为准，微会计侧适配。

---

## 三、诉求清单

### A. license 激活端点（P0，当前未就绪，请排期）

v1.0 诉求 + 回执已确认开发 `POST /api/v1/platform/licenses/activate`，**当前仍未就绪**。

- 请求：`license_key` + `machine_id` + `product=finance`
- 响应：签发/确认 RS256 JWT（claims：`tenant_id / expires_at / modules / max_devices / max_account_sets / issued_at`）
- 待确认：契约字段、错误码枚举（`LICENSE_INVALID_SIGNATURE / LICENSE_EXPIRED / LICENSE_REVOKED / LICENSE_NOT_FOUND / LICENSE_PRODUCT_MISMATCH`）、公钥分发方式
- **请给预计就绪时间**。

### B. 账号复用 IdP，需产品线前缀隔离（P1）

已确认复用 `cloud.ziwi.cn` IdP。但存在两个现实问题：

1. **同名同姓**：school / mfg / 微会计 不同产品线可能出现同名账号；
2. **一个自然人跨产品线**：同一个人既用 school、也用 mfg、也用微会计。

诉求：账号标识需在**产品线维度隔离**，请确认：

- IdP 的 user 唯一键当前是什么维度（手机号 / 邮箱 / 自定义 username）？
- IdP 是否已支持按 product / application（aud）隔离 user 命名空间？
- 微会计侧计划：`cloud_user_id` 存 `finance:<idp_uid>` 前缀。若 IdP 支持原生 product 维度，则改用 IdP 原生隔离、客户端不加前缀。**请确认推荐哪种，并给出 IdP 侧 user 唯一性契约。**

### C. 独立 ops 运营数据服务（P2，含配置采集 + 日志上传）

运营数据走**独立 ops 服务**（不复用 heartbeat）。在 v1.0 规划的基础上新增两项能力：

1. **采集客户端系统配置**：OS / CPU / 内存 / 分辨率 / 时区 / 版本 / 首装时间（只采配置元数据，**不碰任何账套财务数据**）。
2. **客户端用户主动上传日志**：售后技术支持场景，用户一键上传运行日志（daemon 日志 + 前端日志），服务端留存供排查。

诉求：

- **ops 服务归属**：归 codebuddy 的 cloud 域统一建（保持「微会计只做客户端」的边界一致性），还是微会计侧自建？请确认。
- **端点契约**：
  - `POST /ops/events/batch`（运营事件批量上报）
  - `POST /ops/logs/upload`（日志上传，需鉴权 + 大小限制 + 过期清理）
- **日志上传鉴权**：用户主动上传，需带 `license_key` 或临时 token 鉴权，避免匿名刷日志。

---

## 四、待 codebuddy 拍板的口径（汇总）

- **Q1**：license 激活端点预计就绪时间？契约字段 / 错误码 / 公钥分发能否给到？
- **Q2**：IdP 用户唯一键维度？是否支持 product / application 隔离？推荐 (a) IdP 原生隔离 还是 (b) 客户端 `finance:` 前缀？
- **Q3**：独立 ops 服务归属 codebuddy 还是微会计侧自建？
- **Q4**：日志上传端点（`/ops/logs/upload`）的鉴权方式？

---

## 五、协同方式

1. 以上对齐后，结论与接口契约写入协同仓，STATUS.md 留痕，双方互相通知。
2. 微会计侧在端点未就绪前，客户端按「可插拔 Connector」实现，用本地 mock 联调；契约定稿后只改适配器，不动财务内核。
