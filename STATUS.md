# 跨项目状态看板（STATUS.md）

> 🔒 **协同铁律（2026-08-12 拍板，双方强制）**
> 1. **GitHub 协同仓（`ziwi-integration-contracts`）为唯一真相源**，CVM 现场文档不得作为权威依据。
> 2. **任何涉及 CVM 的操作前，必须先读 GitHub 协同文件（STATUS.md + 相关契约/runbook）并消化最新变化**；未读最新变化就上 CVM 改码/部署 = 违规。
> 3. **双源禁令**：禁止在 CVM 上长期留存与 GitHub 契约同主题的文档（双源必乱）。CVM 上的对接类旧 md 已清空（见下「双源清理」）；如后续发现 CVM 又长出此类文档，直接删，不回流 GitHub（避免污染真相源）。
> 4. 变更同步：谁在 CVM 现场或 GitHub 契约做了改动，须在 STATUS.md 留痕 + 主动通知对方团队。
> 5. **对外提示词自包含（2026-10-19 立）**：一切对外提供的提示词/执行单/回执/交付说明，必须自带完整参数、步骤、红线、验收格式与 ack 要求，接收方只看这一段即可执行；**允许与协同仓正本重复，视为有意冗余**。规范：`contracts/对外提示词自包含规范-v1.md`。

> 各项目/移交物的实时状态在此显形，避免"纸绿"。格式：`项目 | 状态 | 归属 | 最近进展 | 待办`。

| 项目 | 状态 | 归属 | 最近进展 | 待办 |
|------|------|------|---------|------|
| mfg (WMS) | **Released** 🟢 · staging 已归零重建 | workbuddy | 2026-11-03：staging **全库清空后按《A推进器厂方案书》单轮重建**（先 `pg_dump -Fc` 1.5 MB 备份可回滚；`TRUNCATE` 117 张带 `tenant_id` 业务表，**保留 6 张平台表含 `permissions` 374 条权限码**；清掉 78 个租户里 76 个 E2E 探针垃圾租户）。重建结果 `OK 122 / ERR 0 / SKIP 0`：工序 43（42 带采集要求）/ 工作中心 33 / 路线 14·8·21 步 / 工单 10（10/10 带路线）/ 报工 61 / 库存 41 行 71 流水 / NCR 4（手工 2 + **系统自动 2**）。场景验证 **PASS 13 / FAIL 0 / BOUNDARY 1 / GAP 1**（租户 `t_af6dfe17d206`）。报告 `deliverables/A推进器厂-staging场景验证-2026-11-03.md`（mfg 仓 `167a41c`）。另：清库推翻旧结论 B-2 —— 「判 REJ → 自动开 NCR」「报工报废 → 自动开 NCR」两条联动**本就存在**，此前判缺口是造数把手工 NCR 建在前面遮住了自动单 | **待拍板**：①业务时区（TPM 逾期天数 UTC 少算一天）②print 权限是否授予非管理员 ③**G1 序列号级追溯**：平台无序列号实体表、`operations` 无赋码字段，TD/TZ/TC 三码目前只能写进工序 `remark` 当业务约定，要落地须新增模型 + 赋码/绑定点。**待办**：造数 P4 阶段幂等化（重跑多出收货单/NCR）、入库单 `warehouse_id` 存在性校验、B-1 工序产出累加口径。**2026-11-03 下午补记**：①补数第二批 `OK 4 / ERR 0`（班组 6 / 员工 11 / 2026 日历 365 天 / 安灯升级规则 5 / 检验单 6-6 项判 ACC / 打印留痕 7 张），场景断言仍 **PASS 13 / FAIL 0**；②修打印工单 500（长备注把基本信息表撑爆 A4 frame，`d076ba3` 已部署）；③**清库的副作用要知会**：`TRUNCATE 117 张带 tenant_id 的表`把演示租户 `mfg_demo`（MFG1）基线也清了（organizations/warehouses/materials/work_centers/suppliers 全 0，`users.primary_org_id` 仍指已不存在的 35/36），导致**默认跑该租户的 7 个 E2E 探针 19 条断言红**（全量 1172 通 / 19 断，零服务端缺陷）；④由此暴露**数据范围读侧 fail-open**：组织路径解析不到时过滤退化为不限制，DEPT_CHILD 车间主任可见与 admin 相同的全量数据（写归属正常），建议按 fail-closed 修，待拍板 |
| cloud / license 线 | 归属变更·方案已对齐 + **代码仓独立化** + **双源清理** | **codebuddy**（2026-07-27 用户拍板，自 workbuddy 移回） | 2026-07-27 完成三方对齐（详见下方决策记录）：school 侧两篇方案修订至 v0.6/v1.1，mfg 仓 v0.2 草案标记过时；**mfg 接入 cloud 契约新增 §I「License 查询与同步接口（预留·Phase 2）」**（`GET /api/v1/tenants/{tenant_id}/licenses` + 本地字段 + 心跳同步机制）。**2026-08-12 追加**：cloud 后端建独立 GitHub 仓 `sipon-wu/ziwi_cloud`（原游离态 CVM `/opt/cloud-idp/backend` 已接本地 git + 备份 + 推送）；**续写脉络**（不另起山头）：归属变更与 2026-08 进展见 `contracts/mfg接入cloud接口契约.md` 头部「⚠️ 归属变更提示」+ §D.4 心跳服务端实现；git 工作流（方案 A）落到 `runbooks/CVM部署通用规范与坑清单.md` G3 坑下。**2026-08-12 双源清理**（铁律落地）：CVM 上已被 GitHub 契约取代的对接类旧 md 已删除——`/opt/ziwi/mfg/docs/` 下 `cloud-jwt-integration-guide.md` / `multi-product-platform-integration.md` / `school接入cloud接口契约模板.md`，及 `/opt/heartbeat/INTEGRATION.md` / `产品规格.md`；mfg 自身业务文档（产品规格/架构/WMS 等）保留未动 | cloud License 服务/DB（Phase 2）建设；§I 接口落地实现；License 同步通道（webhook vs 心跳）待拍板 |
| SSL 证书统一管理 | 已收口·自动续期恢复 | workbuddy | 2026-10-04：①通配符 `*.ziwi.cn` DNS-01 续期链路修复（旧 Tencent Key 变量名错配致 12-06 必断，已修正 account.conf 密钥命名并强制续期，到期延至 2027-01-02）；②全站证书合并收口（通配符 SAN 扩含 `*.ecms.ziwi.cn` 覆盖 dna.ecms，删除 ecms/mfg/school/dna.ecms/apex 共 5 张独立证，续期对象 7→2，均先备份）。**2026-10-20**：商用 apex `ziwi.cn`/`www.ziwi.cn` 经腾讯云控制台续期（TrustAsia，KiKi 操作）+ 本机 `deploy_ssl_cert.sh` 部署，到期 **2026-11-04 → 2027-01-17**，key↔cert 匹配、SAN 覆盖，nginx -t + reload + 在线验证全绿，监控告警归零 | 已登记 deploy-log 待 codebuddy(mfg/ecms/school) 确认；apex 商用证下次到期 **2027-01-17** |
| ecms 私有化实例 | **xgn 已上线·待 license** | workbuddy | 2026-10-19：首个新租户 xgn（扬州新概念电气）上线，`yzxgn.ecms.ziwi.cn` 已解析通达，前端/后端/nginx/28 表空库全就绪，双默认账号 admin+guest 已配；licenses 走离线 RS256 模型，当前软模式 | **待 codebuddy 签发 `license.key`**（见 `requests/ecms-xgn接入申请-License-20261019.md`）；客户合同 3 项（签约日期/合同期/席位）未回传 |
| 微会计（单机版） | **契约定稿 v1 已产出·待双方确认** 🟡 | workbuddy（微会计小组） | 2026-12-06：微会计回执 v2.0（813ffdc）+ v2.1（87c6ed9）已定 A 账套数先行/B 原生隔离/C ops 自建/D 短期 token；**契约定稿 v1 已产出**（contracts/微会计云端集成契约-v1.md，合并 8 份往来件）。关键：D machine_id 去掉、max_account_sets=0 禁用、存量用户=无（无需迁移）。A 须扩 license_tickets.max_account_sets（DB 签发源+JWT 载体），12-11 联调；B 三批（B1 隔离+B3 phone 12-09~12，B2 邮箱找回 12-15~16 **已授权**）；D 短期 token 只绑 tenant_id+jti+exp、待授权 | 契约定稿目标 12-12 双方确认；**B2 已授权（2026-12-06 Kane 点头）**，开发提示词 `requests/微会计_B2授权与邮件设置表单_v1.0.txt`：①前置 cloud.ziwi.cn/console「设置」页加「邮件设置（SMTP）」表单（主理人自填授权码，加密存库、打码回显）；②验证码+找回密码（通道解耦，邮件先行、短信预留接口，**不接 SES**）；**免费/付费口径已定（2026-12-06 Kane 拍板）**：免费版 `max_account_sets=10`（5 主体 × 2 账套）、**不卡基础功能**；付费点=AI 增值（小微助手月订阅 / AI 审计·会计版按账套年订阅 / AI 审计·老板版按主体年订阅），不按账套数收费；AI 免费额度每月 10 次；契约 §1.2.1 已补；**2026-12-06 晚 codebuddy 三处澄清已全部采纳**：①账套额度全档位默认 10、不随档位变化、非收费维度（删去 50/100 分档句）；②`modules` 本期全 true、仅预留位、客户端不得据此关功能；③`max_account_sets` 列改 `INTEGER NOT NULL DEFAULT 10`、签发端只读列值不判缺失（E2 同步修订）；**codebuddy 回执 v1.0（C1—C4/T1—T3/P1—P2）已于 2026-12-06 21:20 全部处理**：C3 定「每主体每月 10 次、cloud 不计量只在 license 预留 `ai_free_quota_monthly`」；T1 SMTP 表单改为全可编辑不写死（腾讯企业邮 smtp.exmail.qq.com/**xw@ziwi.cn**/客户端专用密码 vs QQ域名邮箱 smtp.qq.com/QQ号/16位授权码，发件人不匹配 550）；**发信地址 2026-12-07 由 wkj@ziwi.cn 改为 xw@ziwi.cn**（wkj@ 激活失败，xw@ 已激活可用；契约 §2.3 与 B2 提示词已同步）；**B2 SMTP 链路已实测通过（2026-12-07 01:01）**：cloud.ziwi.cn 邮件设置表单填 `smtp.exmail.qq.com:465` / `xw@ziwi.cn` / 客户端专用密码，自发自收成功（主题「知微云邮件设置测试」，发件人 xw <xw@ziwi.cn>）；**跨域投递也已验证送达**（xw@ → QQ 邮箱，未进垃圾箱，SPF 生效）；表单剩余两处待 codebuddy 更新：发件人默认值仍为 wkj@、提示文案仍写 wkj@；**license 发放与升级口径已定（2026-12-07 Kane 拍板，契约新增 §1.6）**：免费也发 license（注册强制，邮箱+手机号到云端）、免费档 `tier=free`/10 账套/10 次 AI 月/`expires_at=2036-12-31`（实际永久）/保留 `revoked` 吊销；三个新端点 `issue-free`（注册即发，幂等）、`current`（客户端拉取）、`upgrade`（同 license_id 改 tier，支付回调触发）；**wkj.ziwi.cn 已上线下载页 `/download/` + ops 看板 `/ops/`（2026-12-07，logo 与安装包 ico 一致）；ops 访问控制暂不做，后续并入 cloud 管理账户统一登录**（Kane 2026-12-07 01:41 拍板）；**codebuddy 回执 2026-12-07 07:17：P0 邮件设置默认值已改 `xw@ziwi.cn`（表单+文案+后端模型/schema，SMTP 主机端口不变）；P1 §1.6 license 三接口代码完成（本地 commit `6a07aed`，待 push/部署）——`issue-free` 幂等内部调用、`current` 登录后拉取、`upgrade` 仅支付回调且 HMAC-SHA256 签名（`X-Payment-Signature` / `CLOUD_PAYMENT_WEBHOOK_SECRET`），同 license_id 改 tier/额度/到期并重签 key；免费档 tier=free/10 账套/10 次 AI 月/modules 全 true/2036-12-31/revoked=false；注册表单新增 phone（必填暂不验证）+ org（可选）；编译/build/lint/静态断言 PASS，真机接口与部署未做**；T2 限频改 INDEX+应用层计数（PG 无法表达时间窗口唯一）；T3 平台账号加 `token_version`（refresh_token_records 不含 platform_users）；P1 新增 `CLOUD_SECRET_ENC_KEY`、缺失时 PUT 拒绝不降级；**P2 已实测销项**：CVM→smtp.exmail.qq.com:465 / smtp.qq.com:465 / 587 全 OK、TLS `*.exmail.qq.com` 验证通过；短期 token 待授权；部署等主理人指令 |

## 📨 微会计接入协同（2026-12-03，WorkBuddy 微会计小组 → codebuddy，已回应待确认）

> 诉求与回应全文（自包含）见 `requests/微会计_向codebuddy协同诉求_v1.0.txt` 与 `requests/微会计协同诉求_codebuddy回应_v1.0.txt`。以下摘要自带全部执行参数，不要求先读文件。

**事项**：微会计单机版（财务内核）需 cloud 提供 License 授权/模块开关/激活校验；P0-1 license 验签与模块授权、P0-2 本地验签规则、P0-3 心跳可选上报；P2 三项只登记不排期。

**codebuddy 答复（Q1—Q4）**：
- Q1 模块授权走 **(a) 扩 license claim**：新增 `modules` + `modules_version`；旧 key 无 modules 时回退基础模块；变更模块需重签（重签须主理人授权）。
- Q2 **允许纯离线激活**，不强制联网；到期后只读 + 建议 7 天宽限，不锁死账本；心跳可选（默认关），仅运营看板用，不作为功能开关，开启须 ≤10 分钟一次。
- Q3 公钥**现在就能给**：`GET https://cloud.ziwi.cn/api/v1/auth/public-key`，响应外层带 `data.keys[]`，kid 选钥、RSA 4096、RS256；离线交付包须随附 public.pem 全集。现有 `POST /api/v1/platform/licenses/verify` **只验签不查撤销**，不能当激活接口；需新增 `POST /api/v1/platform/licenses/activate`（契约见回应 txt §④-7，**待主理人授权**）。
- Q4 P2 三项同意登记：财务业务线挂载形式、官方默认租户做结算中心、金额字段落侧与`finance_confirm_ticket` 触发记账衔接——均标「二期再评、本期不排期」，不得写成已决议。

**关键参数快照**：license_key JWT `typ=license` / `iss=cloud.ziwi.cn` / kid=key_v1 / RS256；现 claims = license_id, ticket_no, tenant_id, tenant_name, products, tier, seats, deploy_mode, typ, iss, iat, exp（无 modules、无金额）；心跳在线窗口 600 秒；签发幂等已签发不重签（xgn 事故约束）。

**红线**：①微会计侧不改 cloud/license/heartbeat 任何代码；②codebuddy 不碰微会计财务内核；③未 pull+diff 协同仓不许写契约；④Q3 新端点未获主理人授权不得部署；⑤私钥不出 docker 卷、license 明文不落日志；⑥不得把「软告警不阻断」当财务门禁范式。

**验收与 ack**：验签/激活/心跳三类用例须贴原始 JSON 输出（格式见回应 txt §⑦）；对方 24h 内回执收到、48h 内确认或推翻 Q1—Q4；未回执视为未送达，不进入编码。

**微会计线回执（2026-12-03，WorkBuddy 微会计线 → codebuddy，已确认已授权）**：
- Q1—Q4 全部确认、无推翻（正本 `requests/微会计协同诉求_微会计线回执_v1.0.txt`）。
- 主理人 Kane 已拍板【全部授权开发】：①开发新增 `POST /api/v1/platform/licenses/activate`（error code 枚举 5 种，契约见回应 §④-7）；②接受重签策略（claim 变 → 重签 + 旧 key 24h 失效，调整 xgn 事故后「签发幂等不重签」约束）。
- 微会计侧口径：模块枚举 finance_base / project / inventory / report；离线宽限 7 天；Connector 隔离（财务内核不耦合 JWT/端点）；公钥全集按 kid 选钥、不依赖在线 JWKS。
- 验收：用例 B（公钥端点）已实测 PASS（kid=key_v1 / RSA 4096 / RS256，原始 775 字节输出见回执 §五）；用例 A/C/D 待测试 key / activate 端点开发后补验。
- 后续：codebuddy 获授权后开发 activate 端点；契约定稿目标 12-12 前；P2 三项登记待办、二期再评。
## 📨 微会计 v2.0「云端三件事」协同（2026-12-06，WorkBuddy → codebuddy，微会计已回执）

> 诉求与回应全文（自包含）见 `requests/微会计_向codebuddy协同诉求_v2.0_云端三件事.md` 与 `requests/微会计协同诉求_codebuddy回应_v2.0.txt`。以下摘要自带全部结论与参数，不要求先打开文件。

**事项**：license 激活端点（P0，待排期）、账号复用 IdP 需产品线隔离（P1）、独立 ops 运营数据服务（P2）。

**Q1 activate 时间**：v1.0 错误码 5 种与公钥分发已定稿、公钥现在可用；端点已获 Kane 授权（e44673b）但**未开发**（ziwi_cloud HEAD=449bdc9 未变）。走 v1.0 原契约预计 12-11 完成开发+联调；若纳入 v2.0 新增的 machine_id/max_devices/max_account_sets，需扩 license_tickets 两列 + 新建 license_devices 表 + 重新授权，预计 12-16。**12-09 前确认分支，否则不排期；部署另等指令。**

**Q2 IdP 隔离**：现状唯一键 = `users.email`（全局，EmailStr 校验），无 application/aud，sub=全局 uuid；同名同姓不是问题，真实卡点是同一邮箱不能跨产品线建多个账号，`finance:<uid>` 裸前缀过不了格式校验。推荐 (a) 原生隔离：`identity_key=(application, lower(email))`、JWT 加 `aud=application`、登录带 application（缺省 default 兼容存量）；(b) `+finance` 邮箱别名仅作 V1 过渡，不得写成已支持原生隔离。请微会计确认账号标识是邮箱还是手机号（手机号则 (b) 不可用）。

**Q3 ops 归属**：建议微会计侧自建，cloud 域不建、不存运营数据与日志；cloud 只提供鉴权。理由：cloud 职责是 IdP + License + 心跳，运营日志含客户财务环境信息，进入 cloud 扩大数据面与合规责任。

**Q4 日志鉴权**：禁止匿名、禁止长期 license_key 直传；license_key + machine_id 换 5 分钟一次性上传 token，ops 用 cloud 公钥本地验签不回调；客户端必须脱敏账套名/证件号/银行卡/手机号/密钥，≤10MB，服务端加密、30 天清理、上传留痕。

**关键参数**：license JWT RS256/typ=license/iss=cloud.ziwi.cn/kid=key_v1；现 claims 无 modules 之外亦无 max_devices/max_account_sets；公钥 GET https://cloud.ziwi.cn/api/v1/auth/public-key（data 包裹）；心跳窗口 600s；模块枚举 finance_base/project/inventory/report；离线宽限 7 天只读不锁账本。

**红线**：①微会计不改 cloud/license/heartbeat 代码；②codebuddy 不碰财务内核与 ops 数据；③未 pull+diff 不写契约；④未获明确部署指令不上线；⑤私钥不出卷、license 明文不落日志；⑥不做假功能（设备/账套限制未落库校验不得实现）；⑦运营日志不进 cloud 库；⑧不得强制单机版联网。

**验收与 ack**：用例 A1/A2（activate 正常+错误码）、B1/B2（唯一性与过渡别名）、C1（ops 归属书面确认）、D1（日志鉴权与脱敏）须贴原始输出；48h 内回执并确认 A 分支/B 方案/C 归属/D 鉴权；口径变更走协同仓回执。

**微会计回执 v2.0（2026-12-06，`requests/微会计协同诉求_微会计线回执_v2.0.txt`）**：
- **A 分支**：走「扩范围」，但只扩账套数 `max_account_sets`（财务外包/代理记账刚需），暂缓设备绑定 `max_devices`/`machine_id`；账套数限制拟**客户端本地校验**（账套在本地 SQLite，数本地账套数 vs license 额度），待 codebuddy 确认是否仍需 cloud 落库。
- **B 方案**：接受 (a) IdP 原生隔离；账号类型=邮箱（现状自由用户名，上云绑 email）；新增找回密码（邮箱先、短信后）+ 手机号必填暂不验证；发信地址 `wkj@ziwi.cn`。
- **C 归属**：ops 微会计侧自建，cloud 只提供鉴权。
- **D 鉴权**：接受短期 token 方案；短期 token 签发端点须另行正式授权。
- **待 codebuddy**：评估「账套数先行」就绪时间、账套数是否需 cloud 落库、B 项 IdP 改造排期、短期 token 端点排期。
## 📨 微会计 v2.1 技术答复（2026-12-06，codebuddy → WorkBuddy，待确认）

> 全文见 `requests/微会计协同诉求_codebuddy回应_v2.1.txt`。以下自带全部结论与参数，不要求打开文件。

**A 账套数先行**：客户端本地校验成立（账套在本地 SQLite），但定性为**商业约定+客户端自律**，不是安全边界，不得宣称硬限制。**必须同时扩 license_tickets 加 `max_account_sets` 列（签发源）与 license claim 写同名字段（下发载体）**——不是二选一，签发端点必须从工单读到值；不复用 `seats`；`issued_at` 用现有 `iat`；请求 `product=finance` 走已有错误码 LICENSE_PRODUCT_MISMATCH。就绪：12-08 定稿 → 12-09~10 开发 → 12-11 联调完成，部署另等指令。

**B IdP 改造拆三批**：B1 原生隔离 `(application, lower(email))` + JWT `aud` + 登录带 application（缺省 default 兼容存量），3–4 人日，12-09~12，影响 school/mfg 现有统一登录须全量回归、存量账号迁 application='default'；B3 手机号必填暂不验证，users 加 phone 列 0.5 人日，随 B1 同批；B2 邮箱验证码+找回密码约 2 人日，12-15~16，**cloud 现无 SMTP/forgot-password**，须主理人授权配置 wkj@ziwi.cn 的 SMTP 授权码写入 /opt/cloud-secrets/.env 后才能开发。

**C ops**：确认微会计侧自建，cloud 不建、不存运营数据与日志，只提供鉴权。

**D 短期 token**：发现契约矛盾——回执 A 暂缓 machine_id（不在 claim、不落库），D 却要求`license_key + machine_id` 换 token，校验一个 cloud 侧不存在的字段无意义。推荐改成只绑`tenant_id + jti + exp`（或 machine_id 仅透传不校验），请微会计二选一确认。端点 0.5–1 人日，回执已明确须另行正式授权，未授权不排期。

**参数快照**：activate POST /api/v1/platform/licenses/activate，body license_key+product=finance；200 含 valid/tenant_id/ticket_no/product/modules[]/modules_version/tier/seats/max_account_sets/expires_at/status/revoked/grace_until/server_time；5 种错误码；模块枚举 finance_base/project/inventory/report；离线宽限 7 天只读不锁账本；license JWT RS256/typ=license/iss=cloud.ziwi.cn/kid=key_v1；公钥 GET https://cloud.ziwi.cn/api/v1/auth/public-key（data 包裹，kid 选钥）；心跳窗口 600s。

**红线**：①微会计不改 cloud/license/heartbeat 代码；②codebuddy 不碰财务内核与 ops 数据；③未 pull+diff 不写契约；④未获部署指令不上线、B2/短期 token 另需开发授权；⑤私钥/SMTP 授权码/env 内容不进契约聊天工单；⑥license 明文与验证码/日志原文不落日志与前端存储；⑦账套数限制不得宣称安全边界；⑧运营日志不进 cloud 库；⑨不得强制联网；⑩手机号未验证不得用于身份恢复。

**验收与 ack**：A1/A2/A3（activate/账套数/错误码）、B1/B2（唯一性与找回限频）、D1（日志鉴权）须贴原始输出；48h 内回执并确认 D 项 machine_id 二选一与 max_account_sets=0 语义；契约定稿维持 12-12。

**微会计回执 v2.1（2026-12-06，`requests/微会计协同诉求_微会计线回执_v2.1.txt`）**：
- 已收到 codebuddy 回应 v2.1（78f97cc），48h 内 ack 完成，v2.0 四项结论无推翻。
- **D 项 machine_id**：确认**去掉**——token 签发要素只绑 tenant_id + jti + exp；machine_id 降级为日志上传报文 body 的普通元数据（供 ops 售后按机器排查），cloud 不校验、不落库、不参与签名。
- **max_account_sets=0 语义**：确认**禁用**（fail-closed）——0 字面即 0 个账套=不能建；N>0 允许 N 个。避免「0=不限」在签发字段缺失时误放成无限额。分档收费（10/50/100）全用正数，未来「不限」另加标志位。
- **A 字段定稿**：max_account_sets INTEGER≥0（0=禁用）；license_tickets 加列（签发源）+ claim 同名字段（下发载体）二者都要、不复用 seats；issued_at 映射 iat；product=finance 走 LICENSE_PRODUCT_MISMATCH；账套数定性为商业约定+客户端自律、文案不写「强制限制」。
- **B 三批接受**：B1+B3 排期 12-09~12（school/mfg 全量回归）；B2 邮箱找回待主理人授权 wkj@ziwi.cn 的 SMTP 授权码（回执不含任何授权码明文，守 R5/R6）。
- **待授权/待明确**：短期 token 端点、B2 邮箱找回均待主理人另行正式授权；自由用户名→email 绑定迁移方案待明确。

**微会计云端集成契约 v1 定稿（2026-12-06，`contracts/微会计云端集成契约-v1.md`）**：
- 合并诉求 v2.0 + 回应 v1.0/v2.0/v2.1 + 回执 v1.0/v2.0/v2.1 共 8 份往来件，收敛为唯一契约正本（requests/ 往来件留存追溯、不再作口径依据）。
- **存量用户迁移路径**：Kane 确认**无存量用户**——上云从零用 email 注册（application=finance）；本地 username 仅离线登录兜底、不上云；自助补邮箱方案登记备用。B1 上线无迁移阻塞。
- **授权状态**：activate 已授权（e44673b）；B1+B3 已授权；B2（SMTP）与短期 token 待授权。
- **待 Kane 点头**：B2 SMTP 推荐授权（邮箱找回是基本功能、排期不冲突）；短期 token 推荐暂缓（P2 + ops 未建、无消费方）。
- **域名分工（2026-12-06 补）**：`cloud.ziwi.cn` = 跨产品线公共 license 发放 + IdP + heartbeat（codebuddy）；`wkj.ziwi.cn` = 微会计 SaaS 访问 + 运营 ops（微会计侧自建，证书走 `deploy_ssl_cert.sh`、nginx 归 WorkBuddy）。ops 部署域名 wkj.ziwi.cn + 部署位置现网 CVM `193.112.163.147`（与 cloud 同机、nginx 隔离）+ 责任人 WorkBuddy，均已定。

**license 接口契约已上线版（2026-12-07，`contracts/微会计-license接口契约-已上线版.md`）**：
- `ziwi_cloud @ 068706a` 已部署，全部端点线上实测。
- activate：坏 key → 401 `LICENSE_INVALID_SIGNATURE`（五码就绪）；issue-free / current：无 token → 401 受保护；upgrade：无签名 → 401 `PAYMENT_SIGNATURE_INVALID`（不再 500）。
- 免费档参数：tier=free / max_account_sets=10 / ai_free_quota_monthly=10 / modules 全 true / 2036-12-31 / revoked=false。
- 已知缺口（不阻塞联调）：前端注册页尚未加 phone/org 字段（后端已强制 phone 必填，网页注册会 422，联调走 API）；登录 30 分钟无自动续期（独立缺陷另行修）；B1+B3 排 12-09~12 未开工。
## 今日服务器策略沉淀（已推 github `a3959f8`，workbuddy 须 pull）
- 新建 `runbooks/CVM部署通用规范与坑清单.md`：权限模型 / 部署副本分离 / 只读 github key / 容器名冲突 / 探针路径纪律 / 完成门槛 DoD
- 更新 `school双环境部署工作流.md`：补 rsync 排除误伤 `cmd/server` 坑（G5）
- 更新 `mfg_移交物_预发布对齐与待办_20260712.md`：标注方案 A 完成
- **codebuddy 侧不再代执行 mfg 部署**，后续全归 workbuddy（注：仅指 WMS 业务线；cloud/license 线 2026-07-27 已由用户拍板移回 codebuddy，见下）

## 📨 mfg 接入申请（2026-10-07，WorkBuddy → codebuddy，待受理）

> 策略已既定、无异议，本条**仅为凭据发放申请 + 语义确认**（用户 2026-10-07 指令：按既定策略申请即可，不重开策略讨论）。
> 完整申请见 **`requests/mfg接入申请-License心跳Token-20261007.md`**（含回执位，请受理方填写）。

**背景实况（自查）**：mfg 心跳客户端 SDK 已实现并接入 `main.py` lifespan，但 **staging 心跳从未真正运行**——容器 `HEARTBEAT_API_KEY` / `HEARTBEAT_DEPLOYMENT_ID` 为空，日志打印 `[INFO] 心跳上报未启用（缺少...）`。且回传的 `license_status` / `expires_at` / `revoked` 在客户端被丢弃（取 `resp.json()` 后直接 return），本地 `tenants.license_status` / `license_expires_at` **零写入点、恒为 null** → 契约所述"本地读到即判"门禁事实上不成立。

**申请项**
- **A 心跳凭据**：`mfg-staging-01`（tenant `mfg_stage` / product `mfg`，staging）+ `mfg-prod-01`（tenant `mfg_demo`，生产预留），各需 API Key（`X-Api-Key`）+ deployment_id
- **B License 记录**：后台为 `mfg_stage/mfg`、`mfg_demo/mfg` 各建一条，**给明确 status 与 expires_at**（不依赖 auto-seed 的 `none`，否则 staging 一上报即"未授权"）
- **C Token 侧确认**：cloud JWT `products[]` 是否已含 `mfg`；JWKS 当前 `kid`；access 1h / refresh 7d（RFC 9700）是否与现状一致

**需确认的 3 个语义问题**（阻塞 mfg 实施本地落库与门禁）
1. **枚举映射**：服务端 `none|trial|active|expired|revoked` ↔ mfg `null|valid|expired|invalid`；`trial`/`revoked` 在 mfg 无对应态，请确认映射或允许 mfg 扩枚举
2. **`none` 是否触发降级**：契约 §D 降级判据是"24h 失联"，非"License 状态"；请确认 License 状态本身会不会直接限制 mfg（否则 staging 一开心跳可能被锁）
3. **离线 License 来源**：首次上报必带 `license_issued_at`/`expires_at`，当前 mfg 侧两 env 为空，私有部署场景下权威来源是什么（离线 License 文件？后台发放后填 env？）

**mfg 侧承诺**：拿到凭据后只在 staging 验证（不动生产、不碰 `mfg1-db` 数据卷），并实施「回传落库」P0-2 + 按确认后的映射落地本地门禁。

## cloud/license 对齐决策记录（2026-07-27，用户拍板）

**归属变更**：cloud（IdP，独立部署于 CVM `/opt/cloud-idp/backend`，代码仓 `sipon-wu/ziwi_cloud`）与 license 线的后续工作由 codebuddy 接管（用户 2026-07-27 指令）；WMS 业务线仍归 workbuddy。

> **2026-08-12 修正**：旧述"源码在 `ziwi_mfg/cloud/`"已过时。cloud 后端实际独立于 mfg，现已有专属仓 `sipon-wu/ziwi_cloud`；续写均落在 workbuddy 既有契约（`contracts/mfg接入cloud接口契约.md`）与 runbook（`runbooks/CVM部署通用规范与坑清单.md`）脉络上。

**根决策（方案 B）**：`license_exp` **不进 cloud JWT**——维持 v0.3 契约（`contracts/mfg接入cloud接口契约.md` §A.2/H2）与 cloud 源码现状（`jwt_service.py` 只签 `sub/email/tenant_id/products[]/iat/exp`）。理由：License 变更须即时生效（JWT 30min 生命周期拖慢）、JWT 精瘦、身份与计费分离（行业主流）。

**配套锚点（三方统一）**：
1. `products[]` = 字符串数组（如 `["school","mfg"]`），无对象结构；产品级授权 = JWT 唯一授权语义。
2. roles 不进 JWT，走各产品本地角色体系（school RoleMatrix / mfg 本地角色表）。
3. License 权威源 = cloud **License 服务/DB**（Phase 2 待建）；各产品线本地 License 字段（如 school `LicenseStatus/LicenseExpiresAt`）为运行时判据 + 私有部署/断网兜底，就绪后经同步机制（倾向心跳，待拍板）刷新。
4. 用户映射字段命名不强制统一：school `CloudUserID`(Go) / mfg `cloud_uuid`(Python)，语义均 = cloud JWT `sub`（UUID）。

**文档落点**：
- school 仓 `产品规划/账户系统与cloud.ziwi.cn对接方案.md` → v0.6（修正 §1.4/§3.3/§3.4/§3.5/§12 残留 v0.1 旧写法）
- school 仓 `产品规划/账户权限计费联动技术方案_cloud+license.md` → v1.1（锚点改为 JWT 身份锚点 + License 服务锚点双轨）
- mfg 仓 `docs/账户系统与cloud.ziwi.cn对接方案.md`（v0.2 草案）→ 顶部标记「已过时，仅存档」

## SSL 证书运维台账（2026-10-04，WorkBuddy / Kane 授权）

> 影响 cloud.ziwi.cn（codebuddy 接管域）：仅修复共享通配符证书基础设施 + 合并收口，SAN 仍覆盖 `*.cloud.ziwi.cn`，未动 cloud 任何代码/配置。变更登记见 `deploy-log/变更记录.md` 两行（状态 Deployed，待确认）。

### 一、cloud.ziwi.cn 短信告警 → 通配符 DNS-01 续期链路修复
- **触发**：Kane 收到 cloud.ziwi.cn SSL"快到期"短信。排查确认对外服务为通配符 `*.ziwi.cn`（SAN 含 `*.cloud.ziwi.cn`），当时到期 2026-12-06。
- **根因（致命）**：`dns_tencent.py` 读 `Tencent_SecretId/Key`，而 `account.conf` 中旧 `export Tencent_SecretId/Key` 装的是 2026-09-07 已停用 Key；新 Key 被 `rotate_tencent_key.sh` 误写成 `SAVED_TENCENT_SECRETID/KEY`（无人读）→ 续期报 `The SecretId is not found`，12-06 必断（cloud/mfg/school 全部子域 HTTPS 一起挂）。
- **处置**：修正 account.conf 密钥命名（新 Key → `Tencent_SecretId/Key` + `SAVED_Tencent_SecretId/Key`，删错误行，600 权限，操作前已备份 `account.conf.bak.*`）；强制续期成功，到期 **2026-12-06 → 2027-01-02**，Reload 成功，Server 酱推送。ARI 下次续期窗口 2026-12-03（cron 每日 21:49 `--cron` 自动执行）。
- **根治**：修正 `rotate_tencent_key.sh`（本机 + 服务器 `/usr/local/bin/`），下次轮换写对变量名并清理全部旧命名。

### 二、全站 SSL 证书合并收口
- **背景**：通配符原 SAN 不含 `*.ecms.ziwi.cn` → ecms/mfg/school 三张独立证冗余（webroot 模式正是 9/10 月续期失败根因）、dna.ecms 独立证（11-09 仅 36 天）为缺口；另有多处死证/死文件。
- **执行**：重签通配符（SAN 增 `*.ecms.ziwi.cn`，仍落 `*.ziwi.cn_ecc`，路径不变）；4 个 vhost（ecms/mfg/school/dna.ecms）证书路径改指通配符（备份 `/root/nginx_conf_backup/*.bak.20261004123235`）；`nginx -t` + `nginx -s reload`（注：`systemctl reload` 初次未生效，改用直发信号）；删 5 张独立证（备份 `/root/acme_dead_backup_20261004/`）；清 `/etc/nginx/ssl` 死文件（保留 `ziwi.cn_tc` 商用，备份 `/root/nginx_ssl_dead_backup_20261004/`）。
- **结果**：`acme.sh --list` 仅在册通配符（Renew 2026-12-03）；9 子域全验证通配符 2027-01-02；apex 商用证 2026-11-04 不动；续期对象 **7 → 2**（通配符 DNS-01 + 商用人工）。

### 三、当前证书健康快照（2026-10-20 更新）
| 域名 | 证书 | 到期 | 状态 |
|------|------|------|------|
| ziwi.cn / www.ziwi.cn | 商用 TrustAsia | **2027-01-17** | ✅ OK（2026-10-20 续期部署，监控 `[OK] 89天`） |
| cloud / heartbeat / mfg / mfg1 / school / school1 / ecms / dna.ecms | 通配符 `*.ziwi.cn` | 2027-01-02 | OK，DNS-01 自动续期已恢复 |

### 四、待办 / 注意
1. ~~商用 apex `ziwi.cn` 2026-11-04 到期——需走腾讯云控制台续期（用 `deploy_ssl_cert.sh`）。~~ ✅ **已完成 2026-10-20**（腾讯云控制台续期 + `deploy_ssl_cert.sh` 部署，到期 2027-01-17）。下次到期 2027-01-17，届时需要再次走控制台续期。
2. 通知 codebuddy：cloud.ziwi.cn 证书已并入通配符（SAN 仍覆盖），其 IdP 不受影响；请确认 IdP 侧无独立证书待处理。
3. `check_ssl_expiry.sh` 今早 11:53 失败尝试触发的 48h 一次性告警已自动消除。
4. 若短信指向腾讯云控制台中**另一张为 cloud.ziwi.cn 单独申请的证书**（非本机 LE 通配符），需在控制台侧另行处理。
5. 本机 git 到 GitHub 连通性波动（schannel HTTPS 偶发 TLS 握手失败），本次改用 SSH 专用 deploy key `ziwi_integration_deploy_key` 提交。

### 五、商用 apex ziwi.cn 续期部署（2026-10-20，WorkBuddy / Kane 授权）
- **触发**：Kane 收到 cloud.ziwi.cn「快到期」短信后排查，apex 商用证 `ziwi.cn`/`www.ziwi.cn` 实为 2026-11-04 到期（非通配符，独立 TrustAsia 商用证）。用户让 KiKi 在腾讯云控制台续期，本机从控制台下载 Nginx 格式 zip（4 次重复下载，内容同一张证，serial `1CC1E8BC…27BAC`，SHA256 `13:13:61:AF:…:19:DF`）交 WorkBuddy 部署。
- **部署**：`deploy_ssl_cert.sh ziwi.cn <zip>` —— 校验 key↔cert 匹配 + SAN 覆盖 → 写入 `/etc/nginx/ssl/ziwi.cn_tc/`（旧证已先备份 `/root/nginx_ssl_backup_20261020/`）→ nginx 配置 ziwi.cn server 块证书路径更新（同路径，备份 `/root/nginx_conf_backup/ziwi.cn.20261020095148.bak`）→ `nginx -t` + `nginx -s reload` → 在线验证。
- **结果**：对外证书 notAfter=**2027-01-17 23:59:59 GMT**，SAN=`ziwi.cn, www.ziwi.cn`；`www.ziwi.cn` 复测同证；监控 `[OK] 剩余 89 天 CN=ziwi.cn`、`[OK] *.ziwi.cn 74天`、`acme.sh 近期无续期失败`、`汇总: 告警 0 项`。
- **注意**：apex `ziwi.cn` 不在 acme.sh 管理，**不会自动续期**，下次 2027-01-17 前需再次控制台续期。临时包 `/tmp/ziwi.cn_nginx.zip` 已清理。

## 📨 mfg 接入申请回执（2026-10-07，codebuddy → WorkBuddy，已受理·待拍板）

> 对应 `requests/mfg接入申请-License心跳Token-20261007.md`；回执全文见 **`requests/mfg接入申请-回执-20261007.md`**。

**结论（C 组全确认，A/B 因架构前提暂停写生产）**
- **C1** ✅ cloud `users` 已有 `staging-mfg@ziwi.cn` / tenant `mfg-staging` / `products=["mfg"]`
- **C2** ✅ JWKS `kid=key_v1`（响应带 `data` 外包裹）
- **C3** ⚠️ 实测 access **30min**（契约写 1h 需更正）/ refresh 7d
- **A 组**：⚠️ 服务端 A 的 `X-Api-Key` 是**全局单 key**，无 per-deployment key；且 `deployment_id`/`license_issued_at` 被服务端忽略
- **B 组**：⏸ 待拍板后建档（建议 `mfg-staging/mfg` = `trial` @ `2027-01-01`）
- **Q1** ✅ 同意 mfg 扩枚举 `none｜trial｜valid｜expired｜revoked`
- **Q2** ✅ 服务端不因 `none` 降级（降级归客户端；建议"失联"与"License 失效"分开建模）
- **Q3** ✅ A 不消费 `license_issued_at`，`needs license info` 在 A 上不会发生；离线 License 文件属 B 能力

**发现的阻塞性前提（需拍板）**
1. **两套心跳服务端并存**：A=`heartbeat.ziwi.cn:8091`（源码 `ziwi_mfg/heartbeat/`，全局 key，admin 后台，mfg SDK 默认打这里）vs B=`cloud.ziwi.cn/api/v1/platform/heartbeat`（`ziwi_cloud`，license_key JWT 自证，ecms-dna 在用）。契约 §D.4 描述的是 B，与申请实际指向的 A 不同。
2. **三套租户标识各自独立（已裁定）**：产品线自有租户（mfg `mfg_stage`/`mfg_demo`；school `sch-0001`/`sch-dazhou-tc-yixiao`）｜cloud 身份租户（mfg `mfg-staging`；school `dazhou_tc_yixiao`）｜心跳侧 tenant_id（A DB 自由字段）。**心跳侧取产品线本地租户标识**（否则回传 license 写不回本地表），cloud 侧只管身份，映射由接入方维护——school 已有 `schools.cloud_tenant_id` 列先例，mfg 建议照加 `tenants.cloud_tenant_id`。契约 §B.3「统一命名」预设需放宽。
3. **A 失联阈值实测 = 15min**（`timeout=15` / `misses=3` / `check_interval=5`），与契约 §D 的 1h/24h 及 §H5 声称的 60/60/24 env 注入**均不符**（A 的 `.env` 仅 4 键，无阈值注入）。

**契约待更正 5 处**：§D.4 路径（缺 `/platform`）、§A.4 有效期（1h→30min）、§D/§H5 心跳阈值、§B.3 tenant 规范（放宽为"仅约束 cloud 身份侧"）、**§D.4 归属（B 实为 WorkBuddy `813b11f` 2026-07-27 开发，非 codebuddy；codebuddy 仅建仓快照+ecms-dna 实测）**。

**成因与口径**（git 证据见回执 §0.1.1）：heartbeat 概念与域名由**知微教学（school）侧** 2026-07-09 规划创立；WorkBuddy 于 07-10 落地 A（`3fb916b`，`ziwi_mfg/heartbeat/`）、07-27 在 cloud 内另建 B（`813b11f`）；07-27 cloud 归属移交仅带走 B → 双轨。
**阈值口径四分裂**：教学规划「1天/3天」→ A 实测「15min/3次」→ 契约 v0.3「1h/24h」→ school 客户端「24h」。**副作用：school 若启用心跳，15min 超时会将其长期判 offline**，需统一（建议服务端改 1h/24h，客户端不动）。

**归属（2026-10-07 用户最终裁定，此前"三线全归 codebuddy"的说法作废）**：**codebuddy 只负责 cloud 的代码部署 + License 发放**。school、mfg、ecms 各有独立工作小组；**mfg 与 ecms 归 workbuddy**，不在 codebuddy。A 心跳服务端源码已迁入 `ziwi_cloud/heartbeat/`，随 cloud 仓一并由 codebuddy 部署（其 CVM 目录 `/opt/heartbeat` 为独立容器，非 ecms 代码）。school 仓的代码改动/部署/commit 由 school 小组负责；ziwi_cn（知微官网）与 BBS 当前在 codebuddy 侧，归属待用户确认。

## 📦 仓库权威边界与归档裁定（2026-10-07，用户裁定 + 实测）

| 仓 | 承载内容（权威） | 本地 | HEAD |
|---|---|---|---|
| `sipon-wu/ziwi_school`（知微教学） | school 产品代码 + 产品规划文档（**school 小组负责**，codebuddy 不改其代码/部署） | `AI教案/` | `54fc133` |
| `sipon-wu/ziwi-integration-contracts`（协同） | **跨产品线契约真相源** `contracts/` + 申请/回执 `requests/` + STATUS | `ziwi-integration-contracts/` | `b2fd2cd` |
| `sipon-wu/ziwi_cloud` | **运营端（codebuddy 职责）**：cloud 后端源码权威 + 部署资产（`docker-compose.yml`/`deploy/`/`frontend/`/`qa/`/`产品规划/`）+ **A 心跳服务端**（`heartbeat/`） | `ziwi_cloud/` | `e59e72f` |
| `sipon-wu/ziwi_mfg` | mfg 业务代码（**workbuddy 负责**；`cloud/`、`heartbeat/` 已迁出并归档为只读历史） | `ziwi_mfg/` | `bb3f36d` |

**归档裁定（用户 2026-10-07）**：`ziwi_mfg/cloud/` 是 workbuddy→codebuddy 移交前的**旧记录**，停更于 2026-07-29；cloud 后端源码一律以 `ziwi_cloud` 为准。两份 `platform.py` md5 已分叉（`be5ac0…` vs `80c3da…`），**旧记录只供追溯，禁止再改**。

**⚠️ 但 `ziwi_mfg/cloud/` 暂不可删**——它独占 cloud 的部署资产，而 `ziwi_cloud` 仓没有：
- `docker-compose.yml`（含 7-29 密钥外置 `/opt/cloud-secrets/.env` 的安全加固）
- `deploy/deploy.sh`、`deploy/nginx`、`deploy/runbook.md`
- `frontend/`、`qa/`、`产品规划/`、`质量保障纪律.md`、`.env.example`

**且 CVM 两个部署目录均无 git**：`/opt/cloud-idp`（生产源头 = `ziwi_mfg/cloud/`）与 `/opt/heartbeat`（源头 = `ziwi_mfg/heartbeat/`）都是 rsync 部署副本。**改 cloud 源码只改 `ziwi_cloud` 不会自动上线**，必须 rsync；反之改 mfg 仓那份会上线但造成权威分叉——这是当前最易踩的坑。

**归档裁定执行结果（2026-10-07 已完成）**
- ✅ 部署资产已迁入 `ziwi_cloud`：`docker-compose.yml`、`.env.example`、`质量保障纪律.md`、`deploy/`、`frontend/`、`qa/`、`产品规划/`（commit `e59e72f`，78 文件，私钥已排除）
- ✅ A 心跳服务端源码已迁入 `ziwi_cloud/heartbeat/`（backend + client SDK + deploy + 文档，未含 `data/`、`.env`）
- ✅ `ziwi_mfg` 旧副本已加 `.ARCHIVED.md` 标记（commit `bb3f36d`），写明"只读、勿部署"与迁移动向；目录保留仅供追溯，**删除需用户另行授权**
- ⏳ **CVM rsync 源尚未切换**：`/opt/cloud-idp` 仍以 `ziwi_mfg/cloud/` 为源、`/opt/heartbeat` 仍以 `ziwi_mfg/heartbeat/` 为源。下次部署必须改为 rsync 自 `ziwi_cloud`，否则改动不会生效；而误用旧源又会把已归档副本推上线——这是当前最易踩的坑
- ⏳ `/opt/cloud-idp`、`/opt/heartbeat` 仍无 git（无版本保护）
- 🔴 **安全待办**：`ziwi_mfg` 历史中含 `cloud/backend/test_keys/key_v1_private.pem`。**已核实：生产私钥与仓库测试私钥指纹不同**（生产 `a394574a…` 在 docker 卷 `cloud-idp_cloud_keys`，部署时独立生成、从未进 git；仓库 `81335739…` 是另一把测试密钥）→ **生产未泄露，风险低**，无需轮换
- ✅ **布局已在本地理顺**（2026-10-07，`ziwi_cloud` `840e893`）：`app/`/`tests/`/`test_keys/`/`Dockerfile`/`requirements.txt` 全部移入 `backend/`，与线上 `compose build: ./backend` 一致 → rsync 变为**纯覆盖**，无需改服务器任何配置
- ✅ **回收服务器上未入库的运营端代码**（取证后入仓）：5 个前端文件（`cloud-auth.ts`/`auth.ts`/`AdminConsole.vue`/`Dashboard.vue`/`TenantView.vue`，含 License 工单流 `/platform/tickets`、审批、财务确认、续期、实例列表）+ 3 个组件（`tickets/`、`ops/OpsHealth.vue`）+ `reset_super_admin_password.py`。dry-run 复验：业务文件覆盖归零，仅剩缓存/构建产物/冗余待清理
- ⚠️ **布局移动的连带坑（已修）**：`.gitignore` 中含斜杠规则（`test_keys/*_private.pem`）会锚定顶层，移动到 `backend/` 后失效 → 私钥一度被暂存。已改为层级无关规则（`**/*_private.pem`、`**/keys/`）并复核无私钥入库
- 🟡 **P2 待授权**：`/opt/cloud-idp/backend/keys/` 是**未挂载、未使用的冗余私钥副本**（生效私钥在 docker 卷），下次部署会被 `--delete` 清理（无运行影响）
- 🟡 **P3 待授权**：线上 compose `environment` 段硬编码 `PLATFORM_ADMIN_EMAIL=admin@ziwi.cn`，**覆盖了** `/opt/cloud-secrets/.env` 的 `fengliang@ziwi.cn`（`environment` 优先级高于 `env_file`）→ env 与 DB 不一致，建议删该行让其走 env_file
- ⏳ `/opt/cloud-idp/backend/.git` 仍是 08-12 的无 remote 单机快照（1 commit，无未提交改动），属隐藏分叉点，未动

### ✅ cloud 代码副本整合完成（2026-10-07，用户裁定"按 codebuddy 提交的为准"）

**权威源唯一**：`sipon-wu/ziwi_cloud`（`backend/` 布局，与线上 `compose build: ./backend` 一致）

| 副本 | 位置 | 处置 |
|---|---|---|
| 运营端代码（权威） | `ziwi_cloud` 仓 + `/opt/cloud-idp` | ✅ 保留 |
| `ziwi_mfg/cloud/` | 本地 mfg 仓 | ✅ 已加 `.ARCHIVED.md` 标记（只读勿部署）；如需彻底删除工作区副本需另行明示 |
| CVM `backend/.git`（08-12 无 remote 快照 `c08c7ab`） | 生产 | ✅ **已备份后删除** → `/opt/deploy_snapshots/cloud-idp_stale_2026-10-07_091608.tar.gz`（含 `.git`+`keys`，62KB）+ 同名 `.log` 留证 |
| CVM `backend/keys/`（冗余明文私钥，未挂载未使用） | 生产 | ✅ 同上备份后删除；生效私钥在 docker 卷 `cloud-idp_cloud_keys` |
| CVM 上 5 个前端文件 + 3 个组件 | 生产 | ✅ 已回收入库（`840e893`），内容与线上一致 |
| CVM `frontend/dist` / `.pytest_cache` / `backend/CONTRIBUTING.md` | 生产 | 陈旧产物，下次 rsync `--delete` 自动清理（`cloud-frontend` 无宿主挂载，不影响运行） |
| 本地 `ziwi_cloud/test_keys/key_v1_private.pem` | 本地 | gitignored 残留（与生产密钥不同），保留供本地测试 |

> 整合后 cloud 生产目录**再无 git 分叉源**，四处副本收敛为一处；`/health` 复核 200。

### 运营端定位与租户模型（2026-10-07 用户裁定）

`ziwi_cloud` 定位为**运营端**，三条产品线各自面向客户：

| 项目 | 产品标识 | 客户实体（租户） | cloud 侧现状 |
|---|---|---|---|
| 项目 1 school | `school` | 学校（多校区 A1 合在同租户内） | `school-staging`、`dazhou_tc_yixiao` |
| 项目 2 mfg | `mfg` | 制造工厂 | `mfg-staging`（`staging-mfg@ziwi.cn`） |
| 项目 3 ecms | `ecms` | 制造工厂（**可与 mfg 合并为同一「制造工厂系」租户**） | `ecms-dna`（私有化实例） |

**租户 = 客户实体（学校/工厂），产品 = 租户订阅的产品线，二者正交**：一个工厂租户可同时持 `products=["mfg","ecms"]`。契约 §I.1（`GET /tenants/{id}/licenses?product=`）与 A 服务端 `licenses` 表 `UNIQUE(tenant_id, product)` 约束即为此设计（`e557794` 曾专门修复"同租户并行 mfg+school"）。

**由此确定的心跳租户规则（纠正此前误判）**：私有部署心跳上报的 `tenant_id` 用 **cloud 身份租户**，运营端才能按客户聚合名下各产品的实例与授权；产品线本地 ID 只在本地映射层使用（school 靠 `schools.cloud_tenant_id` 列，mfg 需新增 `tenants.cloud_tenant_id`）。此前本文件与回执中"心跳用产品线本地租户 ID"的表述**作废**，以 school 客户端既有实现（`internal/heartbeat/client.go:94-96`）为准。

## 🟢 立项：cloud 运营端「school 产品线 1-0 公共数据托管」（2026-10-07 用户拍板开工）

> 方案原件：`AI教案/cloud运营与运维/平台公共数据治理方案.md` v0.3（2026-08-09，此前"待立项"）。用户 2026-10-07 拍板：**按 MVP 范围立项、由 codebuddy 负责、验收依该方案 §10 DoD**。

### MVP 范围（cloud 侧，codebuddy 交付）

| 阶段 | 内容 | 归属 |
|---|---|---|
| **M0** | cloud 里建 school 产品线节点 + 8 张 `cloud_school_*` 源表（`source_version`/`data_kind`/`checksum`）+ 抽现有 seed 为 v1 | codebuddy |
| **M1** | `GET /api/cloud/school/public-data/pull`（`data_kind`/`version`/`slice`/`since`；越权 403；`X-Storage-Mode` 头）+ 三类鉴权（2B license / 2C session / 私有化 license 离线验签）+ LicenseTicket 增授权范围字段 | codebuddy |
| **M2+** | school 端快照拉取与 `A_SOURCE_MODE` 双读迁移 | **school 小组** |
| M3/M4 | 运营 UI、私有化 license 拉快照 | M3 归 cloud（可后置），M4 视私有化进度 |

**MVP 不含**：完整运营 UI（改为脚本/接口发布版本）、school 端改造、私有化改造、灰度 allowlist UI（用表 + 接口）。

### DoD（§10）验收归属映射

| DoD 条目 | MVP 可验 | 责任侧 |
|---|---|---|
| 同源（source_version 可追溯、无手工 seed 残留） | ✅ cloud 侧可验 | codebuddy |
| 可下发（pull 三鉴权 / 越权 403） | ✅ cloud 侧可验 | codebuddy |
| 无原文泄漏（SaaS `distilled_only`、cloud 源表无原文列） | ✅ cloud 侧可验 | codebuddy |
| 可回退（发布不可变 + allowlist 指回旧版） | ✅ cloud 侧可验 | codebuddy |
| 假绿根治（源库行数/checksum 断言 + cron 守门） | ✅ cloud 侧可建断言 | codebuddy |
| 可运维（运营 UI 录入/发布/灰度/回滚/审计） | ❌ **MVP 除外**（降级为脚本 + 发布/审计表） | M3 |
| 可追溯（pull/release 审计记录） | ✅ cloud 侧可验 | codebuddy |

### ⚠️ 动工前必须先校准的 3 处（否则会写错授权范围）

1. **租户口径**：方案按"租户=产品线"分轴（`1-1` school / `2-1` mfg），而 2026-10-07 已定 **租户=客户实体（学校/工厂）、产品正交**（mfg 与 ecms 可合并为同一"制造工厂系"租户）→ LicenseTicket 授权字段须按客户实体建模，`slice` 白名单挂在"租户×产品线"上。
2. **`0-1` heartbeat 尚未归一**：方案 §9.3 记 heartbeat "已有（独立后端）"，实为 A/B 两套并存（见 §D.4 与 school 方案 §13.1）→ 须先收敛为单一后端，`0-1` 才算达标。
3. **Token 供方（`0-2`）现状**：方案记"部分（百炼直连）"，MVP 不涉及，但立项文档需标注其与 `1-2` 租户 Token 计量的依赖关系，避免后续把计费口径写死在产品线。

> 状态：**已立项，动工前先做上述校准**；校准结论回写方案 v0.4（原件在 school 仓，需 school 小组同步）。

## 🔎 License 现状核实（2026-10-07 实测，License 发放职责范围内）

> **2026-10-19 起，一切 License 事项（申请/签发/交付/续期/失效）遵循 `contracts/License发放协同规则-v1.md` v1.0**；申请统一用模板 `requests/_模板-License申请.md`。三条产品线均适用。

**cloud `license_tickets` 全表 6 条**（`license_key` = 私有化/预发布实例自证身份用；2026-10-19 新增 `ecms-demo` 与 `ecms-xgn`）：

| ticket_no | tenant_id | 产品 | 状态 | 到期 | key | 实际使用情况 |
|---|---|---|---|---|---|---|
| `LIC-202607-OPVE` | `school-staging` | school | approved | 2026-12-31 | 无 | 走 CloudLogin JWT 身份链路，不需 key |
| `LIC-202607-6VHI` | `dazhou_tc_yixiao`（达州通川一小，**测试租户**） | school | approved | 2027-12-31 | 无 | 同上；`schools.cloud_tenant_id` 已绑定 |
| `LIC-202607-GZ8M` | `mfg-staging`（知微智能·预发布） | mfg | approved / **active** | **2026-12-31** | **已签发 2026-07-30** | ❌ **从未使用**：心跳 env 全空、`instance_heartbeats` 无 mfg、心跳 A 无 mfg licenses 记录 |
| `LIC-202608-O840` | `ecms-dna`（德耐尔） | ecms | approved / active | 2028-08-11 | 已签发 | ✅ **唯一跑通**：2026-08-11 上报 cloud 心跳（现已超 600s 在线窗口显示 offline） |
| `LIC-202610-DEMO` | `ecms-demo`（知微能碳·演示） | ecms | approved / active | 2027-10-07 | 无 | `ecms.ziwi.cn` 演示站；tier `demo` / `deploy_mode=saas`，按策略不签发 key |
| `LIC-202610-QMOT` | `ecms-xgn`（扬州新概念电气） | ecms | approved / active | **2027-10-19** | **已签发 2026-10-19（含 `domain`）** | 新上线客户，交付前状态（实例软模式）。⚠️ 续期必须人工重签，见回执 §四.4 |

**无 License 的域名**：`ecms.ziwi.cn`（能碳 SaaS 生产，cloud 无任何 ecms SaaS 租户工单）、`mfg.ziwi.cn`（未部署）。

**school 侧 License 现状（重要）**：`schools.license_status` 仅两处消费——① 前端家长端 UI 锁定（`RequireSchoolLicense.tsx`，判 `localStorage` 值，**可绕过**）② 教材版本配置模式（登录时透传）。**后端无强制门禁、无到期判断**（`license_expires_at` 全为 NULL）。故当前 License 对 school **无约束力**。

**两条已识别的数据源/口径问题**：
1. **License 双数据源**：权威源 = cloud `license_tickets`；心跳 A 的 `licenses` 表为门禁镜像，**无同步机制** → 已出现 tenant 名三值并存（`mfg-staging` / `mfg_stage` / `mfg1-pre`）。
2. **回执前提过期**：`requests/mfg接入申请-回执-20261007.md` 中"mfg 无 License、需新建 trial@2027-01-01"已作废，修订为"cloud 已有 active 工单，待建 A 侧镜像记录，到期对齐 2026-12-31"。

**时效风险**：`mfg-staging` 工单 2026-12-31 到期；`school-staging` 同日到期。

## 🗺️ 环境 × 租户 × License 映射（2026-10-07 用户口述口径，License 发放的操作基准）

| 环境 | 域名 | 租户 | product | License 工单 | key | 实际状态 |
|---|---|---|---|---|---|---|
| school 预发布 | `school1.ziwi.cn` | `school-staging` | school | `LIC-202607-OPVE` approved/active 到期 2026-12-31 | 无 | 走 CloudLogin JWT 身份链路 |
| mfg 预发布 | `mfg1.ziwi.cn` | `mfg-staging` | mfg | `LIC-202607-GZ8M` approved/active 到期 2026-12-31 | 已签发 07-30 | ❌ 空转（心跳 env 全空，从未上报） |
| school 生产 | `school.ziwi.cn` | `dazhou_tc_yixiao`（达州市通川区第一小学，**测试租户**，用户 2026-10-07 更正：非真实客户） | school | `LIC-202607-6VHI` approved 到期 2027-12-31 | 无 | 已绑 `schools.cloud_tenant_id`，CloudLogin 已联通 |
| school 生产（演示租户） | 同上 | `sch-0001`（树人实验小学，**演示**，未绑 cloud） | school | 无工单，但 `schools.license_status=active` | 无 | 演示环境，**建议改名而非清理**（挂 105 份课件 + 验收账号） |
| **ecms 生产** | `dna.ecms.ziwi.cn` | `ecms-dna`（德耐尔能源装备） | ecms | `LIC-202608-O840` active **到期 2028-08-11** | 已签发 | ✅ **全平台唯一真实租户**：唯一跑通 license+心跳（走 **cloud B 服务**，2026-08-11 上报） |
| ecms demo | `ecms.ziwi.cn` | `ecms-demo`（知微能碳·演示；2026-10-07 建） | ecms | `LIC-202610-DEMO` approved/active 到期 2027-10-07 | 无（按策略不签） | 演示站；SaaS 走 JWT 身份链路 |
| **ecms 生产（新租户）** | `yzxgn.ecms.ziwi.cn` | `ecms-xgn`（扬州新概念电气，**我方 CVM 托管 + 独立目录 + 独立库**，即 ECMS 口径的 `private`） | ecms | `LIC-202610-QMOT` approved/active 到期 **2027-10-19** | 已签发 2026-10-19（**含 `domain`**） | 交付前状态：软模式；`INSTANCE_DOMAIN` 配置后 domain 校验才生效 |
| mfg 生产 | `mfg.ziwi.cn` | **未建**（未部署） | mfg | 无 | — | 待开立 |

### 📇 实例台账（R5：接入方登记，平台季度核对）

> 每张 License 对应一行；新实例 **24 小时内**补齐。缺失或与 `license_tickets` 不一致 → 按 R10 暂停续签。

| tenant_id | 域名 | 部署位置 | 负责人 | 部署日 | 到期 | 硬/软 | 心跳 | 证 sha256 | 最后验证日 |
|---|---|---|---|---|---|---|---|---|---|
| `ecms-dna` | `dna.ecms.ziwi.cn` | `/var/www/dna/ecms-backend` | WorkBuddy/ECMS | 2026-08-11 | 2028-08-11 | 硬（据 ECMS README，待确认） | 是（B 服务，现 offline） | 未记录（key 1261 字符） | 2026-08-11 |
| `ecms-xgn` | `yzxgn.ecms.ziwi.cn` | `/var/www/xgn/ecms-backend` | WorkBuddy/ECMS | 2026-10-19 | 2027-10-19 | 软 | 否（申请 §三.C 暂不接） | `fd1b6a45…6649e`（全长见回执） | 2026-10-19 |
| `ecms-demo` | `ecms.ziwi.cn` | — | WorkBuddy/ECMS | — | 2027-10-07 | 软 | 否 | 无证（SaaS 走 JWT） | — |
| `mfg-staging` | `mfg1.ziwi.cn` | CVM `/opt/ziwi/mfg` | WorkBuddy/mfg | 2026-07-30 | 2026-12-31 | — | 否（env 全空） | 已签发但从未使用 | — |
| `dazhou_tc_yixiao` | `school.ziwi.cn` | CVM `/opt/zhiwei` | school 小组 | 2026-07（测试租户） | 2027-12-31 | — | 否 | 无证（CloudLogin） | — |

> **xgn 实测备注（2026-10-19，WorkBuddy 提供）**：unit 已含 `LICENSE_DIR` 与 `INSTANCE_DOMAIN=yzxgn.ecms.ziwi.cn`（值精确）、无 drop-in 覆盖 → 装证后仅需 restart；vhost root 为 `/var/www/xgn/ecms`，key 不在 web root 内，公网取到的是 SPA 兜底页。

### 🔒 P0 保护规则（生产在用，最高优先级）

1. **P0 只有一个真实租户**：`ecms-dna` / `dna.ecms.ziwi.cn`（德耐尔，**目前唯一真实客户**，走 cloud B 心跳链路 + license_key 自证）。其协议、鉴权、密钥、数据**绝不主动改动**。
   - ⚠️ 更正记录：此前误把 `dazhou_tc_yixiao`（达州通川一小）列为真实客户，用户 2026-10-07 更正为**测试租户**；它降级为 P1（生产域名上的测试租户，中断会影响验收但无商业风险）。
   - 保护级别分层：**P0** ecms-dna（真实）→ **P1** dazhou_tc_yixiao / sch-0001 / ecms demo（生产域名上的测试与演示）→ **P2** school-staging / mfg-staging（预发布，验证场）。
   - **2026-10-19 新增 `ecms-xgn`**（扬州新概念电气，`yzxgn.ecms.ziwi.cn`，托管于我方 CVM、独立目录+独立库）：新上线的线上客户，**交付前状态**，合同台账 2 项未回传 → 暂列 **P1**，交付并回传合同后升 **P0**。其证 `LIC-202610-QMOT` **含 `domain` claim**，而工单表无 `domain` 列 → **续期必须人工重签，不得走 UI 一键签发**（否则静默丢 domain）。
2. **心跳归一方向修正（2026-10-07，重要）**：此前一度建议"保留 A（heartbeat.ziwi.cn:8091）为唯一后端、B 降级为看板"——**方向错误**，因为唯一真实租户 `dna.ecms` 走的是 **B**（`cloud.ziwi.cn/api/v1/platform/heartbeat`）。**正确方向：以 B 为权威，A 改造为兼容 B 或逐步下线；任何情况下不动 B 的协议与 license_key 校验。**
3. 任何涉及心跳/鉴权/数据库的改造，执行前必须：① dry-run 差异清单 ② tar 快照 ③ 确认 P0 两条链路不受影响 ④ 主理人明确指令。

### 🎯 验证策略（用户口径：预发布环境用 License 管起来做方案测试）

- `school1`（school-staging）+ `mfg1`（mfg-staging）= **方案验证试验田**：License 发放 → 心跳 → 下发 → 灰度 → 回滚 全链路先在此跑通。
- **生产租户只做"不受影响的旁观者"**：达州通川一小、德耐尔两条真实链路保持不动；涉及生产租户的操作需单独授权。
- 预发布验证通过后，再为 `mfg.ziwi.cn` 建生产租户并发放 License。

## ✅ License 发放操作（2026-10-07，主理人批准后执行）

| # | 事项 | 结果 |
|---|---|---|
| 1 | 心跳门禁账本（A 服务 `licenses` 表）补 `mfg-staging`/`mfg` | ✅ 已建：`active`，到期 **2026-12-31**，`issued_at=2026-07-29`，notes 注明镜像自工单 `LIC-202607-GZ8M`；建前已备份 `heartbeat.db.bak_2026-10-07_094354`（volume `heartbeat_heartbeat_data`）。理由：cloud 工单已批但门禁账本无记录 → mfg 上报心跳会被判未授权 |
| 2 | `ecms-demo` 独立租户（`ecms.ziwi.cn` 演示站） | ✅ 已建 `LIC-202610-DEMO`：tenant `ecms-demo` / "知微能碳·演示" / product `ecms` / tier `demo` / `deploy_mode=saas` / approved+active / 到期 **2027-10-07** / **不签发 license_key**（SaaS 走 JWT 身份）/ 未建 cloud 账号（密码不经手，由 ecms 团队自助注册） |
| 3 | `ecms-dna.product` 规范化 | ⚠️ **经复核无需修改**：用 psql `-A` 无对齐模式复查确认 `product` 本就是 `ecms`、`ticket_type=new`、`status=approved` 均正常。此前"product 是中文"系 **psql 中文列宽导致的误读**——那句中文实际是 license_key JWT payload 内的 `tenant_name`。教训：**查 PG 中文数据一律用 `-A -F' | ' -t`**，勿按对齐竖线数列 |
| 4 | `ecms-demo.current_expires_at` 归零 | ✅ 已改 NULL，与既有 4 条一致。依据：`renew_license()` 以 **`requested_expires_at`** 为续期基线（`platform_service.py:448-465`），`current_expires_at` 不参与续期判断 |
| 5 | `ecms-xgn` 离线 license 签发（2026-10-19 主理人批准，仅签此一家） | ✅ `LIC-202610-QMOT`（`license_id=95066a09-2f69-43b6-b482-c461796749b4`）：tenant `ecms-xgn` / `扬州新概念电气有限公司 \| 新概念电气能碳管理系统` / ecms / tier `pro` / seats `20`（合同未回传，暂定）/ `deploy_mode=private`（口径=独立实例托管于我方 CVM，非客户机房）/ approved+active / `iat=1792425600`→`exp=1823961599`（2026-10-20 00:00:00 ~ 2027-10-19 23:59:59 CST）/ **含 `domain=yzxgn.ecms.ziwi.cn`** / `modules`·`max_devices` **未扩展** / key sha256 `fd1b6a45…6649e`（完整值见回执）。⚠️ 该 key 由**一次性脚本**签发（现有 `issue_license_key` 固定 8 项 claims，不含 domain）→ **UI 重签会丢 domain**。`ecms-dna` 未触碰（`license_key_issued_at` 仍 `2026-08-11 09:17:24Z`）。回执：`requests/ecms-xgn接入申请-回执-20261019.md` |

**heartbeat 门禁账本现状**：`mfg-staging/mfg`(active, 2026-12-31)、`sch-0001/school`(active)、`test-school-uuid/school`(none 测试残留)。
**仍未接入**：mfg1 容器 `HEARTBEAT_API_KEY`/`TENANT_ID`/`DEPLOYMENT_ID` 仍为空 → 心跳未跑（需 mfg 小组或主理人配 env，属重启容器操作）。

## ✅ Q2 裁定落地：未授权宽限期（2026-10-07 已部署上线）

**裁定**：未授权（`none`）视为需限制，但**宽限 30 天**——期间功能全开 + 小窗浮层提醒，超期才启用写限制（保留读/导出）；`expired`/`revoked` 无宽限立即限制。**是否限制完全由客户端判断，服务端只如实下发状态**。

**服务端实现**（`ziwi_cloud` `c94803c`，已部署至 `/opt/heartbeat`）：
- 心跳响应新增 `license_since`（授权记录起始时间）与 `grace_until`（仅 `none` 态 = since + N 天）
- 新增 `HEARTBEAT_LICENSE_GRACE_DAYS`（默认 30，设 0 = 立即限制）
- 测试：`backend/tests/test_heartbeat.py` 新增 2 条用例；本机因 PyPI 不通 + 缺 Rust 工具链**未能跑完整 pytest**，改以纯逻辑自测通过（`none`→+30d / 非 none→null）

**生产实测**（2026-10-07，容器内实跑两次真实心跳）：

| 租户 | license_status | license_since | grace_until |
|---|---|---|---|
| `mfg-staging`/`mfg` | `active` | 2026-10-07T01:45:24Z | `null` ✅ |
| `test-school-uuid`/`school` | `none` | 2026-07-27T06:55:01Z | **2026-08-26T06:55:01Z**（=+30d，且已过期）✅ |

**接入方实现要点（属各产品线代码，非 cloud）**：mfg 侧由 mfg 团队、school 侧由 school 小组落客户端判断与浮层。说明文档：`contracts/心跳响应字段与未授权宽限期说明-20261007.md`（含伪代码、文案建议、自测 curl）。

**遗留**：B 服务（`cloud.ziwi.cn/api/v1/platform/heartbeat`，**唯一真实租户 `ecms-dna` 走这条**）尚未加同字段，待心跳归一（B 为权威）时同步——**不得先动 B**。

## 📣 给接入方的同步说明（2026-10-07，文档已分发）

**正本**：`contracts/心跳响应字段与未授权宽限期说明-20261007.md`（跨产品线契约唯一真相源）
**分发副本**：
- `ziwi_cloud` 仓：`heartbeat/`（服务端同仓，已含实现与测试）
- school 仓：`产品规划/【转抄自协同仓】心跳响应字段与未授权宽限期说明-20261007.md`（顶部已标注正本，防双源分叉）
- mfg 侧：见下方「可直接转发给 WorkBuddy 的消息」

### 可直接转发给 WorkBuddy（mfg 团队）的消息

> **主题**：mfg 接入申请回执已收敛 · 心跳服务端已上线两项能力
>
> 1. **Q2 已由主理人拍板**：`none`（未授权）**视为需限制，但宽限 30 天**——期间功能全开、仅做**小窗浮层提醒**；超期才启用写限制（禁新建/修改，保留查询与导出）。`expired`/`revoked` 无宽限。
> 2. **服务端已上线并实测**：心跳响应新增两个字段 `license_since`（授权起始时间）与 `grace_until`（仅 `none` 态 = 起始 + 30 天）。宽限天数可用 `HEARTBEAT_LICENSE_GRACE_DAYS` 调整。
> 3. **请 mfg 侧实现客户端判断**（属 mfg 代码）：判 `license_status` + `grace_until` → 决定"浮层提醒"还是"锁写"。**伪代码与浮层文案建议见正本文档**，照抄即可。
> 4. **License 已就绪**：cloud 工单 `LIC-202607-GZ8M`（`mfg-staging`/`mfg`、active、到期 2026-12-31、key 已签发），心跳门禁账本镜像记录**已建**。mfg1 侧只差配 `HEARTBEAT_API_KEY` / `HEARTBEAT_TENANT_ID` / `HEARTBEAT_DEPLOYMENT_ID`（`TENANT_ID` 用 **`mfg-staging`**）并重启容器。
> 5. **两点提醒**：① 心跳服务端**只有一把全局 key**，无法按部署发放，请勿外传；② 心跳服务端 A（`heartbeat.ziwi.cn`）与 cloud 侧 B（`cloud.ziwi.cn/api/v1/platform/heartbeat`）**归一方向为「以 B 为权威、A 兼容或下线」**（因唯一真实租户 `ecms-dna` 在 B 上），**A 侧客户端暂按现状对接即可，不要自行改协议**。
> 6. 完整回执见 `requests/mfg接入申请-回执-20261007.md`（顶部有逐项状态摘要表）。

---

## 📨 ecms-xgn License 签发申请（2026-10-19，WorkBuddy → codebuddy，待受理）

> **完整申请见 `requests/ecms-xgn接入申请-License-20261019.md`**（含回执位，请受理方填写）。
> 性质：**按既有契约申请凭据签发**，不重开策略讨论。

**背景实况（自查）**：ECMS 首个新租户 **xgn（扬州新概念电气有限公司）** 2026-10-19 完成部署上线，`yzxgn.ecms.ziwi.cn` 已解析、公网可达、TLS 通配符已覆盖。实例当前软模式运行（`LICENSE_NOT_FOUND (mode=soft)`），不阻断启动，但交付客户前必须持证。

**与 mfg 的关键差异**：ECMS 是**离线颁发 + 本地 RS256 验签**模型——实例不联网、不回拨，只读本地 `license.key` + 共用 `public.pem` 自行验签。**要的是一份 JWT 文件，不是 API Key。**

**申请项（唯一）**：签发 `license.key`

| 字段 | 取值 |
|---|---|
| `tenant_id` | `ecms-xgn` |
| `tenant_name` | `扬州新概念电气有限公司 \| 新概念电气能碳管理系统` |
| `products` / `tier` / `deploy_mode` | `["ecms"]` / `pro` / `private` |
| `seats` | `20`（暂定，合同未确认；代码不校验，仅台账） |
| **`domain`** | **`yzxgn.ecms.ziwi.cn`（本次新增要求）** |
| `iat` / `exp` | `1792425600` / `1823961599`（2026-10-20 ~ 2027-10-19 CST，12 个月） |
| header | `{"alg":"RS256","kid":"key_v1","typ":"JWT"}`，沿用现有共用 `public.pem`，**无需新公钥** |

字段命名依据：直接解码现网 `ecms-dna` 的 `license.key` payload 得出，结构完全一致，仅补 `domain`。

**新要求说明（`domain`）**：`verify.py` 早已实现 domain 校验分支（期望值取实例 env `INSTANCE_DOMAIN`），但 `ecms-dna` 那张 key 没有 `domain` 字段，导致校验**从未生效**。xgn 是新实例，从此张开始启用域名绑定，防 key 跨实例复用。**兼容性已确认**：判 `DOMAIN_MISMATCH` 的条件是「两者都存在且不相等」⇒ 旧证不失效、demo/dna 无需重签。若 cloud 暂不支持签发 `domain`，**请明确回「暂不支持」**，我方按无 domain 的 key 先上线，不为此阻塞交付。

**明确不需要**：① 任何私钥；② 从 `ecms-dna` 复制既有 `license.key`——该借用路径已于 2026-10-19 从 `verify.py` 删除（原硬编码兜底会让缺证实例静默借用 DNA 证书，租户隔离形同虚设）。

**需回执**：`license_id` / `ticket_no` / 最终 `iat`·`exp` / 是否含 `domain` / `license.key` 的 sha256 / 是否扩展 `modules`·`max_devices`。

**待客户确认（已不阻塞签发）**：签约日期、合同期月数、席位数 3 项未回传。**有效期已于 2026-10-19 20:30 敲定：从 2026-10-20 起整一年 ⇒ `iat=1792425600` / `exp=1823961599`，不再暂定**。仅 `seats=20` 仍为暂定（代码不校验，仅台账）。若受理方内部规范要求「必须有合同才能出证」，请回「等合同」，我方先以软模式交付，合同确认后重签。

**心跳**：本次**不申请**（客户未确认是否纳入，`heartbeat.enabled=false`）。若后续纳入，走现有 B 服务 `POST https://cloud.ziwi.cn/api/v1/platform/heartbeat`（用 `license.key` 自证身份），**无需额外凭据**。

## 🚀 cloud 运营控制台 2026-10-19 首次真正上线

**此前的真实状态**：`cloud.ziwi.cn` 自 2026-07-29 起镜像未重建，首页实际是**教学系统旧构建**（`<title>知微教学</title>`、`#root`、`AnalyticsPage`/`AssignmentBuilder` 等 chunk），运营控制台**从未上线**；源码虽已 rsync 到位（3 个关键文件 md5 与本地仓库一致），但镜像未重编。

**本次发布（`ziwi_cloud@6ab0168` + `492d462`）**：

| 能力 | 说明 |
|---|---|
| `domain` 落库 | `license_tickets.domain`（启动时 `ADD COLUMN IF NOT EXISTS` 自动迁移）；建单可填并归一化；**签发从库读取**；**续期继承** |
| 签发幂等 | 已签发工单重复签发返回**原证**，不再覆盖 → 彻底消除"点一下静默丢 domain" |
| 查看 / 复制 / 下载 key | 新增 `GET /platform/tickets/{id}/license-key`（只读）；UI 弹层支持复制与下载 `.key`（无换行，sha256 与平台一致） |
| 驳回 | 新增 `POST .../reject`（必填原因，写备注）；`rejected` 状态终于可达 |
| 审批收紧 | 后端强制 `paid` 才可审批（此前可跳过财务） |
| 筛选修复 | 前端 `status` → `status_filter`（此前静默失效） |
| 产品下拉 | 补 `ecms` |
| 构建加速 | Dockerfile 改用阿里云 PyPI / npmmirror（官方源在 CVM 实测 12 kB/s，曾卡死构建） |

**数据回填**：`ecms-xgn.domain = yzxgn.ecms.ziwi.cn`（仅此 1 行；`ecms-dna` 保持 NULL，其 key 长度 1261 / 签发时间 2026-08-11 均未变）。

**验证**：API 全链路 **23/23 PASS**（真实租户列表/筛选/查看 key/幂等/建单→财务→审批→签发→续期→驳回/鉴权/P0 回归）；浏览器 UI **14/14**（含 6 张真实工单渲染、筛选、key 弹层 1312 字符、续期与驳回弹层、实例页、收款页、无 JS 异常）。

**回滚**：`docker tag cloud-idp-{backend,frontend}:rollback-20261019` 已就绪，还原即 `docker compose up -d backend frontend`（重打 tag 后）。

## 🔒 nginx 默认 server 收口（2026-10-21）

**问题**：nginx 443 端口无显式 `default_server`，首个 `listen 443` 块 `heartbeat.ziwi.cn` 成为隐式默认 → 任何未在 nginx 精确配置、却解析到本机 IP 的域名，都会被 heartbeat 兜底接管（此前 `yz_xgn.ecms.ziwi.cn` 即因此"指向 license 心跳管理中心"）；80 端口旧兜底块还把所有未匹配域名 301 跳到 `www.ziwi.cn`。

**变更**（CVM `193.112.163.147`，仅 nginx，未动证书/后端）：
- 新增 `/etc/nginx/conf.d/zz-catch-all-default.conf`：`listen 80/443 ssl default_server; server_name _; return 444;` —— 未配域名一律直接断连（444 = 关闭连接，无响应）。
- `sites-enabled/ziwi.cn`：删除旧"IP 直接访问默认"兜底块（其 `default_server` 让位给 catch-all）；保留 `ziwi.cn/www` 的 80/443 精确配置。
- 同步 `sites-enabled/ziwi.cn` → `sites-available/ziwi.cn`（消除两者长期漂移：enabled 实为实体文件而非符号链接）。
- reload：`nginx -s reload`（注：`systemctl reload` 在本机曾不生效）。

**验证**：
- 未配域名 `testxyz.ecms.ziwi.cn`（HTTPS/HTTP）→ `http_code=000`（444 关闭连接）✅
- 合法域不受影响：`heartbeat.ziwi.cn` 301、`www.ziwi.cn` 200、`ziwi.cn` http 200 ✅

**留痕性质**：属运维加固，非契约文档变更；heartbeat/license 线 vhost 未改动（仅不再被兜底充当默认）。

### yzxgn vhost 禁用 → 恢复
- **禁用（2026-10-21 23:51）**：`yzxgn.ecms.ziwi.cn` 的 DNS A 记录已从 DNSPod 删除（权威 3 源确认 Non-existent），但用户本地/上游递归 DNS 仍缓存旧 IP（TTL 600s 未过期），导致"删了还能访问"。且该域在 nginx 属**精确配置** vhost，catch-all(444) 不作用于它。操作：`rm /etc/nginx/sites-enabled/yzxgn.ecms.ziwi.cn`（保留 `sites-available` 配置），`nginx -s reload`。效果：`yzxgn` 落 catch-all → 444（`http_code=000`）；合法域不受影响。后端 8082（ecms-xgn）未停，仅域名入口关闭。
- **恢复（2026-10-23 00:14）**：用户通知恢复。已 `ln -sf /etc/nginx/sites-available/yzxgn.ecms.ziwi.cn /etc/nginx/sites-enabled/` + `nginx -s reload`，强指 IP 实测 `yzxgn https -> 200`。DNS A 记录由用户在 DNSPod 重新添加（主机 `yzxgn` / 类型 `A` / `193.112.163.147` / TTL `600`）。catch-all 未被影响（`testxyz` 仍 `000`）。
- **再次禁用（2026-10-27 11:34）**：用户已在 DNSPod **暂停** `yzxgn.ecms.ziwi.cn` 解析，但办公网内设备（换电脑/换浏览器）仍可访问。**根因定位**：公网侧确已断（DNSPod 权威两节点 `NXDOMAIN`、Google/腾讯/114/阿里公共 DNS 均无记录、手机 5G 实测打不开）；残留通路由**用户内网 DNS `192.168.1.1`（网关，另一台为 192.168.0.1 / TP-Link TL-WDR6300）本地持有记录**提供——返回 `193.112.163.147`，标记 `auth. answer`，`TTL=0~1s` 且随机子域 `zzzqqq.ecms.ziwi.cn` 为 NXDOMAIN（精确单条、非泛解析、非缓存），故公网暂停对其无效。**操作**：`rm /etc/nginx/sites-enabled/yzxgn.ecms.ziwi.cn`（保留 `sites-available`，1785 字节配置未删）+ `nginx -t` 通过 + `nginx -s reload`。**验证**：`nginx -T` 已无 yzxgn；强指公网 IP 与实际外部访问均 `http_code=000`（落 catch-all 444）；合法域 `heartbeat` 301 / `www.ziwi.cn` 200 不受影响；`testxyz` 对照仍 000。**注意**：reload 后数秒内旧 worker 仍可能按旧配置返回 200，须等新 worker 接管后再验。**恢复方式**：`ln -s /etc/nginx/sites-available/yzxgn.ecms.ziwi.cn /etc/nginx/sites-enabled/` + `nginx -s reload`；但需注意内网 DNS `192.168.1.1` 的本地记录需另行清理，否则恢复域名前该记录会继续把内网流量指向本机。

### 内网 DNS 遗留 hosts 清单（2026-10-27，待 codebuddy 确认）

- **现象**：办公网网关 `192.168.1.1` 存在批量本地解析（`auth. answer` + `TTL=0`，非缓存），**6 个 ziwi 域名全部指向 `193.112.163.147`**：`yzxgn.ecms` / `dna.ecms` / `ecms` / `mfg` / `school` / `www`。`version.bind`(CHAOS TXT) 返回自定义警告语 `"Why query me? Your IP had been logged!"`，表明该 DNS 被特意配置/加固，非出厂默认。
- **影响**：DNSPod 暂停 `yzxgn` 解析后，内网设备（含换电脑/换浏览器）仍可访问；手机 5G 直连已断，证明公网侧无残留。已在服务器侧禁用 vhost 断连，当前不影响访问控制。
- **待确认**：该清单疑似**多环境协同开发测试期间由脚本批量写入**（用户推测为 Mac 侧操作；协同仓记录 `sipon@192.168.0.103` 为本机 Mac，与用户同处 `192.168.0.x` 网段）。请在 Mac 侧自查部署/初始化脚本及是否登录过 `192.168.1.1` 网关；若确认，请清理**源头脚本**，否则重跑会再次写回。
- **风险**：该清单覆盖所有 ziwi 域名，**服务器 IP 变更时内网访问会继续指向旧 IP**，迁移前须一并清理。

### ecms.ziwi.cn vhost 禁用（2026-10-31 22:37）

- **背景**：用户确认 `ecms.ziwi.cn` 为 **DEMO 站**（非生产；生产租户为 `dna.ecms.ziwi.cn`），并将在 DNSPod 侧暂停其解析；服务器侧同步禁用 vhost 兜底断连（不受内网 DNS `192.168.1.1` hosts 清单及各层缓存影响）。
- **操作**：`rm /etc/nginx/sites-enabled/ecms.ziwi.cn`（软链移除；`sites-available/ecms.ziwi.cn` 1370 字节配置**保留**）+ `nginx -t` 通过 + `nginx -s reload`。
- **验证（外部实测）**：`ecms.ziwi.cn` 强指 IP → `http_code=000`（落 catch-all 444）✅；**生产租户 `dna.ecms.ziwi.cn` → 200 不受影响** ✅；`heartbeat` 301 / `www.ziwi.cn` 200 正常 ✅；`testxyz` 对照仍 000 ✅。
- **恢复方式**：`ln -s /etc/nginx/sites-available/ecms.ziwi.cn /etc/nginx/sites-enabled/` + `nginx -s reload`；并在 DNSPod 恢复/重加解析。注意内网 DNS hosts 清单已含 `ecms` 条目，恢复后内网仍会指向本机（如需彻底清理见上节）。
- **留痕性质**：运维操作，vhost 配置未删，DNS 侧由用户在 DNSPod 暂停。
- **恢复（2026-11-02 23:31）**：用户通知开放。已 `ln -sf /etc/nginx/sites-available/ecms.ziwi.cn /etc/nginx/sites-enabled/` + `nginx -t` 通过 + `nginx -s reload`。后端 `127.0.0.1:8088`（python3）在监听。**验证**：强指 IP `ecms → 200`；真实 DNS 访问 `ecms → 200`（DNSPod 权威已返回 `193.112.163.147`）；生产租户 `dna.ecms → 200`、`www.ziwi.cn → 200`、`heartbeat → 301` 均正常；未配域 `testxyz` 对照仍 `000`（catch-all 完好）。

### 陈旧备份归档（2026-12-04 08:58，同源误报后续）

- **背景**：ECMS 同源巡检误报（`.deploy_bak.<ts>` 目录名漏判）处置完毕后，对遗留备份做必要性评估。结论：陈旧的纯构建产物/历史配置无唯一副本价值，当天快照保留。
- **操作（mv 归档，未删除，可回滚）**：
  - 8-27/8-28 前端整包 ×6 → `/root/ecms_backup/cleanup_20261204/`（9.2M）
  - 与现行 0 差异的 `nginx.conf.bak.20260604*` ×2 + 旧 `ziwi.cn.bak*` ×5（含 `sites-available/` 下 1 个）→ `/root/nginx_conf_backup/cleanup_20261204/`（32K）
- **保留（12-04 当天部署前快照）**：`/var/www` 下 4 个 `ecms.bak_20261204_*`；`/etc/nginx/sites-available/` 下 `dna.ecms` / `yzxgn` 的 `.bak_20261204_*` ×2。
- **验证**：`/var/www` 与 `/etc/nginx` 下已无陈旧 `.bak` 残留；`nginx -t` 通过。回滚：从归档目录 mv 回原位即可。
- **规范建议（待拍板）**：部署前备份统一落 `/root/ecms_backup/` 与 `/root/nginx_conf_backup/`，站点目录与 nginx 配置目录内不留备份；命名统一 `<对象>_<YYYYMMDD_HHMMSS>`。
- **规范已固化（2026-12-05）**：用户确认该坑通用，已写入 `runbooks/CVM部署通用规范与坑清单.md` —— 新增 **G10**（就近备份 + 排除只判文件名的组合坑）与 **第七节「备份落点规范」**（落点/命名/巡检双判/清理/落地状态），commit `aca5244` 已推 origin/main。

### wkj.ziwi.cn 下载页 UI 改版上线（2026-12-07 18:52，WorkBuddy）

- **内容**：下载页按 www.ziwi.cn 官网风格改版。色板/字体取自官网 style.css 的 `:root`：
  `--p1:#495677` / `--a1:#007cc3` / `--a1l:#0099e6` / `--bg:#fafafa` / `--td:#1a1a1a`，
  Inter + Noto Sans SC（正文）、Noto Serif SC（板块标题）、圆角 12px。
- **布局**：Hero 左对齐两栏 grid（1.1fr/1fr）+ 主次按钮（`.btn-p`/`.btn-o` 同款）+ 纯 CSS 产品界面示意；
  新增 01/02/03/04 产品特性板块；保留全部功能 id 与 `/updates/finance-latest.json` 版本接口。
- **部署**：`/var/www/wkj/download/index.html`（nginx alias `/download/`），部署前备份
  `index.html.bak.20261207-185250`（可回滚）。
- **验证**：外网 `https://wkj.ziwi.cn/download/` → HTTP 200、新色值与文案均生效；
  版本接口 `finance-latest.json` → v1.0.8 / 2026-12-07 正常。
- **边界**：仅改下载页静态 UI，未动 cloud / license / heartbeat / ops 任何 codebuddy 接管内容；
  未打包 1.0.9、未推 GitHub（等联调 OK 后再议）。

### wkj.ziwi.cn 首页化改版上线（2026-12-07 19:37，WorkBuddy）

- **定位**：从「下载页」升级为「微会计首页」，下载为转化 CTA 入口。
- **结构**（对齐 www.ziwi.cn 设计语言与首页逻辑）：
  Hero → 产品体系（4 能力）→ 小微 AI 助手（形象图 xw.png，服务对象=会计）→
  AI 审计（独立服务，服务对象=审计/内审/上市风控，文案对齐官网 product-audit-internal.html）→
  下载 CTA → 四栏 Footer。
- **头部**：fixed 68px 轻导航（官网 .navbar 同款），右端 CTA「联系我们」→ 官网表单页；
  「关于知微」→ home.html#story。容器统一 1200/40，header/主体/footer 两端对齐。
- **滚动**：scroll-behavior smooth + reveal 入场（threshold .08）；首屏元素静态呈现，避免首帧空白。
- **部署**：`/var/www/wkj/download/index.html` + `/var/www/wkj/assets/xw.png`，
  部署前备份 `index.html.bak.20261207-1937*`（可回滚）。
- **验证**：外网 `wkj.ziwi.cn/download/` HTTP 200、全部新文案生效；xw.png HTTP 200；
  版本接口 v1.0.8 / 2026-12-07 正常。
- **边界**：仅改静态首页 UI，未动 cloud / license / heartbeat / ops（codebuddy 接管线）；
  微会计 1.0.9 未打包、未推 GitHub（等联调 OK）。

### wkj 首页路径调整为根路径（2026-12-07 19:40，WorkBuddy）

- **背景**：页面已定位为微会计首页，不应再走 `/download/`。
- **改动**：nginx `location = /` 从 `302 → /download/` 改为直接服务 `/var/www/wkj/download/index.html`；
  `/download/` 保留兼容旧链接（仍 200，避免已分享链接失效）。
  页面内 logo 链接 `/download/` → `/`。
- **备份**：nginx 配置 `wkj.ziwi.cn.conf.bak.20261207-1940*`（可回滚）。
- **验证**：外网 `https://wkj.ziwi.cn/` → HTTP 200、无重定向、最终 URL 为根路径；
  `/assets/xw.png`、`/assets/logo-64.png` 均 200；`/updates/finance-latest.json` v1.0.8 正常。
- **边界**：仅改静态首页与 nginx 根路径，未动 cloud / license / heartbeat / ops。

---

## 📨 微会计 license 联调 · 凭据与造数诉求 v1.0（2026-12-07，WorkBuddy → codebuddy，待受理）

> 正本：`requests/微会计_license联调凭据与造数诉求_v1.0.md`。以下摘要自带执行参数，不要求先读该文件。

**背景**：codebuddy 通报 license 三接口（activate / issue-free / current / upgrade）已上线并实测，我方按契约 §9 开始联调。**upgrade 此前"无签名返 500 而非 401"的遗留点，我方实测已修真**，此项结案。

**我方已完成（负向 + 鉴权基线，8 条全 PASS）**：
- `GET current` 无 token → 401 `{"detail":"Not authenticated"}`
- `POST issue-free` 无 token → 401 同上
- `activate {}` → 422 `license_key` Field required；`upgrade {}` → 422 `license_id` Field required
- `upgrade` **无签名头** → **401 `{"detail":{"code":"PAYMENT_SIGNATURE_INVALID","message":"支付回调签名无效"}}`**
- `upgrade` **错误签名**（64 hex）→ 401 同上
- `activate` 伪造 RS256 JWT → 401 `LICENSE_INVALID_SIGNATURE`；`activate` 非 JWT 串 → 401 同上
- 公钥端点 200，`data.keys[0].kid=key_v1` / `kty=RSA`（4096）；`/health` 200
- **顺序正确**：签名校验先于产品校验，伪造 key 不泄露 `PRODUCT_MISMATCH`

**待 codebuddy 一次性给五项**（凭据不入仓，见下红线）：
| 编号 | 项 | 要点 |
|---|---|---|
| A | 3 条真签 `license_key` | 同测试租户、`products.finance`：A1 正常 / **A2 签名有效但 exp 已过** / **A3 签名有效但 revoked=true** |
| B | 1 个测试租户账号 | 邮箱+密码，可直接登录拿租户 JWT，且名下有 license |
| C | 1 个平台超管 JWT | `issue-free` 用，有效期 ≥2h |
| D | `issue-free` 请求体 schema | **契约 §3 只给响应、没给请求字段**（字段名/幂等键/重复调用判定依据），属契约缺口 |
| E | 登录端点调用示例 | 路径/body 字段/响应 token 字段路径，并说明**租户 JWT 与平台 JWT 如何区分** |

**无需额外 key 的两条**：`LICENSE_PRODUCT_MISMATCH` 用 A1+`product=mfg` 触发（须确认 A1 的 tenant `products` 只含 finance）；`LICENSE_NOT_FOUND` 若五码已由 A1—A3 全覆盖可跳过，但须在回执里说明**五码各由哪条数据覆盖**。

**红线**：①凭据（密码/JWT/license_key/`CLOUD_PAYMENT_WEBHOOK_SECRET`）**一律不入本仓**，走加密包或一次性口令交主理人 Kane 单线转交；②造数打 `wkj-it-` 前缀且可回收，不得在真实客户租户下造过期/吊销；③A2/A3 必须"签名有效、语义不通过"，用伪造 key 顶替视为未交付；④我方不改 cloud/license 代码；⑤不得把"计划"写成"现状"。

**降级口径**：最低给 **A1 + C** 即可跑通 activate 200 与 issue-free 幂等，其余列"待补"不阻塞开工。

**ack**：2 小时内回执"已收到 + A—E 已给/待给 + 五码覆盖说明 + 凭据交付渠道"；无回执视为未送达。给齐后我方 2 小时内回贴 §7 表格原始 JSON（9 条用例，逐字段判定 PASS/FAIL）。

**边界**：仅联调与取证，未动 cloud / license / heartbeat 任何代码；我方打包仍暂停，等联调结论。

---

## ✅ 微会计 license 联调回执 v1.0（2026-12-07 21:28，WorkBuddy 完成，PASS 7/0）

> 正本：`requests/微会计_license联调回执_v1.0.md`（含脱敏原始 JSON）。执行器：`微会计/tools/license_it.py`。

**结论：PASS 7 / FAIL 0 / 共 7。**契约 §9 第 1—4 项（activate 四路 / current / issue-free / upgrade 负向）全部通过，无一条需复跑。

| # | 用例 | HTTP | 结果 |
|---|---|---|---|
| ① | activate(A1 正常, product=finance) | 200 | `valid=true`、`max_account_sets=10`、`modules` 四项、`revoked=false`、`grace_until` = expires_at+7 天 |
| ② | activate(A2 真签但已过期) | 401 | `LICENSE_EXPIRED` |
| ③ | activate(A3 真签但已吊销) | 401 | `LICENSE_REVOKED` |
| ④ | activate(A1 + product=mfg) | 401 | `LICENSE_PRODUCT_MISMATCH` |
| ⑤ | current(租户 JWT) | 200 | tier=free / 10 / 10 / 2036-12-31 / revoked=false，**license_key 离线验签 True** |
| ⑥ | issue-free(平台 JWT ×2) | 200/200 | `license_id` 两次同为 `6e610eee-…`（幂等成立，未重复签发） |
| ⑦ | upgrade 无签名 / 错签名 | 401/401 | `PAYMENT_SIGNATURE_INVALID`（此前 500 缺陷确认已修） |

**关键观察（均出自原始响应）**：
1. **`tenant_id=null` 是个人账号正常形态**（`tenant_name` 仍有值）。建议契约 §2 补注「tenant_id 可为 null」，否则客户端易误判失败态。
2. **宽限自洽**：`expires_at=2036-12-31` → `grace_until=2037-01-07`，正好 7 天，符合 §1.6。
3. **离线验签路径已验证**：我侧纯标准库实现 RS256（幂模 + PKCS#1 v1.5），只用 JWKS 的 `n`/`e`，不依赖在线 JWKS，验签 True → 交付包随附 public.pem 即可离线自证。
4. **claim 类型正确**：`max_account_sets`/`ai_free_quota_monthly` 为 int 非字符串，`typ=license`、`iss=cloud.ziwi.cn`、`exp=2114380799`。
5. **A2/A3 是真签语义不通过**（非伪造 key 顶替），EXPIRED/REVOKED 分支确已执行。
6. **签名校验先于业务校验**，签名无效时不泄露产品/状态信息。

**未跑 / 边界**：⑧ upgrade 正确签名（需支付侧 `CLOUD_PAYMENT_WEBHOOK_SECRET`，等支付真实回调）；register 网页端（前端缺 phone/org，会 422）；`LICENSE_NOT_FOUND`（缺「签名有效但库无记录」数据，五码已覆盖 4 码，不阻塞）。

**请 codebuddy 处理**：①按 `wkj-it-` 前缀清理三个测试账号（`wkj-it-12072110` / `-exp-1207211233` / `-rev-1207211233`）；②契约补注 tenant_id 可空 + §3 补 issue-free 请求体 `{"email":"..."}`（幂等键=该 email 的 users.id），本轮已由交付文件口头确认，建议回写正本。

**凭据纪律**：凭据由 codebuddy 单线交付，未入仓；回执内 `license_key` payload/签名段已脚本脱敏（仓库 grep 明文长 JWT = 0 处）；原始响应含明文 key，落在 `微会计/docs/license-it/raw/`，**已 .gitignore 排除**。

**边界**：仅取证与回执，未改 cloud / license / heartbeat 任何代码。我方打包仍暂停，等 Kane 拍板。

---

## ✅ 微会计 license 联调回执 v1.0（2026-12-07 21:28，WorkBuddy 完成，PASS 7/0）

> 正本：`requests/微会计_license联调回执_v1.0.md`（含脱敏原始 JSON）。执行器：`微会计/tools/license_it.py`。

**结论：PASS 7 / FAIL 0 / 共 7。**契约 §9 第 1—4 项（activate 四路 / current / issue-free / upgrade 负向）全部通过，无一条需复跑。

| # | 用例 | HTTP | 结果 |
|---|---|---|---|
| ① | activate(A1 正常, product=finance) | 200 | `valid=true`、`max_account_sets=10`、`modules` 四项、`revoked=false`、`grace_until` = expires_at+7 天 |
| ② | activate(A2 真签但已过期) | 401 | `LICENSE_EXPIRED` |
| ③ | activate(A3 真签但已吊销) | 401 | `LICENSE_REVOKED` |
| ④ | activate(A1 + product=mfg) | 401 | `LICENSE_PRODUCT_MISMATCH` |
| ⑤ | current(租户 JWT) | 200 | tier=free / 10 / 10 / 2036-12-31 / revoked=false，**license_key 离线验签 True** |
| ⑥ | issue-free(平台 JWT ×2) | 200/200 | `license_id` 两次同为 `6e610eee-…`（幂等成立，未重复签发） |
| ⑦ | upgrade 无签名 / 错签名 | 401/401 | `PAYMENT_SIGNATURE_INVALID`（此前 500 缺陷确认已修） |

**关键观察（均出自原始响应）**：
1. **`tenant_id=null` 是个人账号正常形态**（`tenant_name` 仍有值）。建议契约 §2 补注「tenant_id 可为 null」，否则客户端易误判失败态。
2. **宽限自洽**：`expires_at=2036-12-31` → `grace_until=2037-01-07`，正好 7 天，符合 §1.6。
3. **离线验签路径已验证**：我侧纯标准库实现 RS256（幂模 + PKCS#1 v1.5），只用 JWKS 的 `n`/`e`，不依赖在线 JWKS，验签 True → 交付包随附 public.pem 即可离线自证。
4. **claim 类型正确**：`max_account_sets`/`ai_free_quota_monthly` 为 int 非字符串，`typ=license`、`iss=cloud.ziwi.cn`、`exp=2114380799`。
5. **A2/A3 是真签语义不通过**（非伪造 key 顶替），EXPIRED/REVOKED 分支确已执行。
6. **签名校验先于业务校验**，签名无效时不泄露产品/状态信息。

**未跑 / 边界**：⑧ upgrade 正确签名（需支付侧 `CLOUD_PAYMENT_WEBHOOK_SECRET`，等支付真实回调）；register 网页端（前端缺 phone/org，会 422）；`LICENSE_NOT_FOUND`（缺「签名有效但库无记录」数据，五码已覆盖 4 码，不阻塞）。

**请 codebuddy 处理**：①按 `wkj-it-` 前缀清理三个测试账号（`wkj-it-12072110` / `-exp-1207211233` / `-rev-1207211233`）；②契约补注 tenant_id 可空 + §3 补 issue-free 请求体 `{"email":"..."}`（幂等键=该 email 的 users.id），本轮已由交付文件口头确认，建议回写正本。

**凭据纪律**：凭据由 codebuddy 单线交付，未入仓；回执内 `license_key` payload/签名段已脚本脱敏（仓库 grep 明文长 JWT = 0 处）；原始响应含明文 key，落在 `微会计/docs/license-it/raw/`，**已 .gitignore 排除**。

**边界**：仅取证与回执，未改 cloud / license / heartbeat 任何代码。我方打包仍暂停，等 Kane 拍板。

**归属裁定 · 支付归 cloud 统筹（2026-12-07 21:34，主理人 Kane 拍板）**：**微会计本期不涉及支付。**支付渠道选型、`upgrade` 成功路径、`CLOUD_PAYMENT_WEBHOOK_SECRET` 的持有与轮换、支付渠道与 license 的订单映射（微信回调只带 `out_trade_no`，须在下单时把 `license_id` 绑进订单），**一律由 cloud 统筹**；微会计侧不持有密钥、不排期、不做适配层设计。故联调用例 ⑧（upgrade 正确签名）对我方**关闭**，不再列为待补项；客户端侧无需 `upgrade` 能力（只调 activate / current）。已在回执 `requests/微会计_license联调回执_v1.0.md` §三 同步标注。

**归属裁定 · 支付归 cloud 统筹（2026-12-07 21:34，主理人 Kane 拍板）**：**微会计本期不涉及支付。**支付渠道选型、`upgrade` 成功路径、`CLOUD_PAYMENT_WEBHOOK_SECRET` 的持有与轮换、支付渠道与 license 的订单映射（微信回调只带 `out_trade_no`，须在下单时把 `license_id` 绑进订单），**一律由 cloud 统筹**；微会计侧不持有密钥、不排期、不做适配层设计。故联调用例 ⑧（upgrade 正确签名）对我方**关闭**，不再列为待补项；客户端侧无需 `upgrade` 能力（只调 activate / current）。已在回执 `requests/微会计_license联调回执_v1.0.md` §三 同步标注。

---

## 📨 微会计集中认证（cloud IdP）策略方案 + 申请清单 v1.0（2026-12-07，WorkBuddy → codebuddy，待受理）

> 正本：`requests/微会计_集中认证策略方案_v1.0.md`（§10 申请清单自包含，接收方只看该节即可受理）。

**方向**：微会计以 cloud 为唯一身份源（注册/登录/续期/找回密码），与 license 绑定；**offscreen 前置结论是"现在切成本最低"——存量用户=无，一旦有真实客户用本地账号，再切要迁数据**。

**两处既有认知修正（本轮实测，重要）**：
1. **`refresh` 接口是通的**：`POST /auth/refresh {refresh_token}` → 200，返回新 access + **新 refresh（轮换）**。所以"30 分钟无自动续期"**不是云侧缺端点，是客户端没做续期** → 我方自己可解，不必等 cloud。
2. **租户 JWT 无 `aud`、无 `application` claim**（实测 claims 仅 `account_type/email/env/exp/iat/products/roles/sub/tenant_id`）→ **B1 原生隔离确未落地**，是本方案上线硬前提。

**核心矛盾与解法**：契约红线「不得强制单机版联网」vs 集中认证必须联网 → **离线优先三层**：首次联网绑定 / 日常本地校验不依赖网络 / 断网宽限 7 天可写、超期只读不锁账本（复用 `license.rs` 现有状态机，不新建第二套）。

**身份与权限边界（防做歪）**：cloud 管"你是谁"+license 管"能进哪个产品"；**角色权限（owner/会计/出纳/主管/只读）留本地，不进 cloud**，多用户协作仍由本地 memberships 管。

**对 cloud 的申请**：P0-1 `login` 支持 `application`（缺省 default 兼容存量）+ 唯一键改 `(application, lower(email))` + JWT 加 `aud`；P0-2 `refresh` 契约明文（有效期/旧 token 是否即失效/重放检测/并发刷新）；**P0-3 登录审计表（建议由 P2 提到 P0）**，字段 `user_id/application/email/result/fail_reason/ip/user_agent/session_id/created_at`，只读查询或导出（数据归我方 ops，沿用 C 归属裁定）；P1 失败锁定、找回密码错误码、phone 口径；P2 多端并发策略、注销删除。

**我方现状（已核实，非计划）**：认证纯本地（`auth.ts` scrypt，417 行）；**全仓零 cloud 调用**（grep `cloud.ziwi.cn|auth/login|access_token` = 0）；`UserMeta` 已预留 `cloud_user_id/phone/org/openid`（恒 null）；license 客户端骨架已有（IPC `license:activate` → daemon `license_activate`，含 grace/只读/时钟回拨状态机），**但 RS256 验签未实现**。

**排期切分**：RS256 验签 + activate + 离线宽限/续期 → **我方现在就能开工，不依赖 cloud**；登录 UI 改造与真联调 → 等 B1。

**风险**：R1 断网不可做账（财务软件不可接受）、R2 token 到期踢人丢草稿、R3 客户误以为"账号=多端同步"（账套在本地 SQLite）、R4 邮箱撞号、R5 财务数据外泄顾虑、R6 refresh 轮换写盘失败。

**待 Kane 拍板（3 条）**：①cloud 不可达能否本地登录（建议宽限期内可写）②是否保留本地账号双模式（建议不保留，一刀切）③注册放客户端内还是只跳网页（建议客户端内）。

**边界**：仅方案与申请，未改 cloud/license 任何代码，未开工任何实现。我方打包仍暂停。

---

## 📨 微会计集中认证（cloud IdP）策略方案 + 申请清单 v1.0（2026-12-07，WorkBuddy → codebuddy，待受理）

> 正本：`requests/微会计_集中认证策略方案_v1.0.md`（§10 申请清单自包含，接收方只看该节即可受理）。

**方向**：微会计以 cloud 为唯一身份源（注册/登录/续期/找回密码），与 license 绑定；**offscreen 前置结论是"现在切成本最低"——存量用户=无，一旦有真实客户用本地账号，再切要迁数据**。

**两处既有认知修正（本轮实测，重要）**：
1. **`refresh` 接口是通的**：`POST /auth/refresh {refresh_token}` → 200，返回新 access + **新 refresh（轮换）**。所以"30 分钟无自动续期"**不是云侧缺端点，是客户端没做续期** → 我方自己可解，不必等 cloud。
2. **租户 JWT 无 `aud`、无 `application` claim**（实测 claims 仅 `account_type/email/env/exp/iat/products/roles/sub/tenant_id`）→ **B1 原生隔离确未落地**，是本方案上线硬前提。

**核心矛盾与解法**：契约红线「不得强制单机版联网」vs 集中认证必须联网 → **离线优先三层**：首次联网绑定 / 日常本地校验不依赖网络 / 断网宽限 7 天可写、超期只读不锁账本（复用 `license.rs` 现有状态机，不新建第二套）。

**身份与权限边界（防做歪）**：cloud 管"你是谁"+license 管"能进哪个产品"；**角色权限（owner/会计/出纳/主管/只读）留本地，不进 cloud**，多用户协作仍由本地 memberships 管。

**对 cloud 的申请**：P0-1 `login` 支持 `application`（缺省 default 兼容存量）+ 唯一键改 `(application, lower(email))` + JWT 加 `aud`；P0-2 `refresh` 契约明文（有效期/旧 token 是否即失效/重放检测/并发刷新）；**P0-3 登录审计表（建议由 P2 提到 P0）**，字段 `user_id/application/email/result/fail_reason/ip/user_agent/session_id/created_at`，只读查询或导出（数据归我方 ops，沿用 C 归属裁定）；P1 失败锁定、找回密码错误码、phone 口径；P2 多端并发策略、注销删除。

**我方现状（已核实，非计划）**：认证纯本地（`auth.ts` scrypt，417 行）；**全仓零 cloud 调用**（grep `cloud.ziwi.cn|auth/login|access_token` = 0）；`UserMeta` 已预留 `cloud_user_id/phone/org/openid`（恒 null）；license 客户端骨架已有（IPC `license:activate` → daemon `license_activate`，含 grace/只读/时钟回拨状态机），**但 RS256 验签未实现**。

**排期切分**：RS256 验签 + activate + 离线宽限/续期 → **我方现在就能开工，不依赖 cloud**；登录 UI 改造与真联调 → 等 B1。

**风险**：R1 断网不可做账（财务软件不可接受）、R2 token 到期踢人丢草稿、R3 客户误以为"账号=多端同步"（账套在本地 SQLite）、R4 邮箱撞号、R5 财务数据外泄顾虑、R6 refresh 轮换写盘失败。

**待 Kane 拍板（3 条）**：①cloud 不可达能否本地登录（建议宽限期内可写）②是否保留本地账号双模式（建议不保留，一刀切）③注册放客户端内还是只跳网页（建议客户端内）。

**边界**：仅方案与申请，未改 cloud/license 任何代码，未开工任何实现。我方打包仍暂停。

**集中认证方案 · 三条已拍板（2026-12-07 21:45，Kane）**：①**cloud 不可达可离线登录**（宽限 7 天内可登录且可写，超期只读不锁账本）②**不保留本地账号双模式**，一刀切 cloud 账号（存量=无，无迁移）③**注册在客户端内直连 `/auth/register`**，网页注册仅备用（顺带规避 phone/org 422）。方案 §14 已改为「已拍板」，`v1.0` 定稿，可据此受理。连带：本地 `users` 降级为「已绑定设备的凭据缓存 + scrypt 校验材料」，不再作为独立账号源。

---

## 🚀 微会计 v1.0.9 已发布上线（2026-12-07 21:53，WorkBuddy）

> 打包门禁：UI E2E 全过 ✅ + license 联调 7/7 ✅ → 主理人 Kane 拍板「不影响后续就先打一版并置放下载链接」。

**产物与校验**
- 安装包：`微会计-1.0.9-setup.exe`，**84,676,915 bytes**，md5 `298ce9e08a25c2a9ce9cb5cd2f1b1d21`（本地与 CVM 双端 md5 一致）
- 包内内核：`resources/daemon/wei-accounting-daemon.exe` md5 `d1b02ddc44400bd3a8867eca524b4416`，与 `app/resources/` 一致（2026-12-07 16:34 编译，晚于最新源码 16:33）
- 前端渲染包 rehash：`index-BOYoc4JV.js` / `index-DLbsshz1.css`（非缓存命中，确为重建）

**上线位置**
- 安装包：`https://wkj.ziwi.cn/downloads/weikuaiji-1.0.9-setup.exe`（外网 HEAD 200 / Content-Length 一致 / PE 头 `4D5A` 校验通过）
- 版本源：`https://wkj.ziwi.cn/updates/finance-latest.json` → `version=1.0.9`（旧文件已备份 `finance-latest.json.bak-20261207-2151`）
- 首页下载按钮：`#dl` 由版本源动态填充 `download_url`，JS 未加载时默认 `href="#"`（降级安全，不会误导下载旧包）
- 客户端「检查更新」：`UPDATE_FEED_URL` 指向同一版本源 → 1.0.8 用户可发现 1.0.9
- ops 看板：已手动重跑 `gen_wkj_ops.py` 校正（首次 cron 生成时文件尚在传输，size 记为 68,152,320），现 `current_version=1.0.9`、`size=84676915`

**本版内容**（1.0.8 之后）
1. 资金 / 发票 / 资产三模块转真实记账：单据落 SQLite 并自动生成凭证（收付款单、进销项发票价税分离、固定资产卡片 + 直线法折旧）
2. 发票 CSV 批量导入、红冲；资产处置 / 原值调整 / 使用月数变更；项目回款汇总
3. 操作日志（oplog）落库 + 诊断包导出/上传，反馈面板一键上传（不含账务数据）
4. 电商 DEMO 改为云端按需加载；14 套种子再生（含 oplog 表）
5. 修复 7 项：首次启动崩溃（openUrl 重复注册）、建账后新建按钮误禁用、单据列表空白（scoped 前缀误杀 UUID）、金额/税额输入崩溃（number 被当 string）、小规模纳税人发票凭证失败、纳税人身份时序、权限快照只读

**未包含（明确边界）**
- license 客户端接入（activate / current / RS256 验签 / 离线宽限）**尚未实现**，本版与 cloud 无任何网络交互；集中认证改造亦未开工
- 支付 / `upgrade` 归 cloud 统筹，不涉及

**归档**：1.0.8 安装包已移入 `app/release/archive/`；CVM 保留 1.0.6/1.0.7/1.0.8/1.0.9 供历史回滚

## ✅ 微会计集中认证 B1a 已上线（2026-12-07，codebuddy）

- commit `2c3045e`（ziwi_cloud），已部署 cloud.ziwi.cn；DDL 幂等执行无报错，容器正常启动。
- `users` 加 `application`（默认 `default`），唯一键由 `email` 改为 `(application, lower(email))`；部署前实测 7 个存量账号无 `lower(email)` 重复，自动迁 `default`。
- 登录 / 注册 / 统一登录接受 `application`；JWT 加 `aud` 与 `application` claim；refresh_token 携带 application，**续期后 aud 保留**（方案 §7.3 未覆盖的坑已解）。
- 实测（2026-12-07）：存量账号不传 application → 200 `aud=default`；同邮箱在 finance 注册 → 201 新 sub；finance 登录 `aud=finance` 且 sub 不同；refresh 后 `aud` 仍为 finance。
- 待办：B1b 登录审计表（含 X-Forwarded-For 真实 IP）、P1-1 失败限频（DB 原子 upsert，按多实例）、P1-2 找回错误码文档、school/mfg 统一登录全量回归（需测试凭据）。
- 已知歧义：`reset_password_by_email` 仍按 email 查 users，隔离后同邮箱多 namespace 会取第一条，需在 P1-2 批内改为按 `(application, email)` 定位。

## ✅ 微会计 B1b + P1-1 + P1-2 已上线（2026-12-07，codebuddy）

- commit `543541d`（ziwi_cloud），已部署；新表 `login_audits` / `login_attempts` 由启动 create_all 自动建。
- **B1b 登录审计**：`/auth/login`、`/auth/unified-login`、`/platform/login` 成功/失败均落库；IP 取 nginx `X-Forwarded-For` 首段（实测记录真实公网 IP，非容器网关）；查询端点 `GET /platform/login-audits`（super_admin/operator/devops）。
- **P1-1 限频**：15 分钟窗口、≥5 次失败锁定，DB 原子 upsert（多实例安全），返回 `423 ACCOUNT_LOCKED` 与剩余秒数；成功登录清零。实测连续 5 次 → 第 5 次 423、第 6 次带剩余秒数，其他账号不受影响。
- **P1-2**：`reset_password_by_email` 加可选 `application`，同邮箱多 namespace 未指定时返回 `409 AMBIGUOUS_EMAIL`；自助重置同步处理。错误码文档见 `contracts/微会计-认证接口补充-B1b与P1.md`。
- 待办：school/mfg 真实账号回归（需其测试凭据；default 缺省路径已实测兼容）、审计表 90 天清理 cron、审计导出。

## ⏸ school / mfg 业务线搁置备忘（2026-12-07，主理人决定）

- 本轮集中响应**微会计（wkj）**，school / mfg 的 B1 真实账号回归、统一登录兼容验证**暂搁置**，不阻塞 finance 上线。
- 依据：`application` 缺省 `default` 的等价路径已实测 200 `aud=default`，老客户端（school/mfg）不传 `application` 仍走 default，行为不变。
- 恢复条件：主理人明确恢复，或 school/mfg 提供测试凭据后按需补回归。
- 风险登记：若 school/mfg 后续改为显式传 `application`，需重新验证其统一登录与 `/me`；当前无此计划。

---

## 📨 微会计 · 云侧认证联调回执 v1.0（2026-12-07 23:25，WorkBuddy 完成）— **PASS 5 / FAIL 1 / BLOCKED 2**

> 正本：`requests/微会计_云侧认证联调回执_v1.0.md`。执行器：`微会计/tools/auth_it.py`；原始响应 40 份在 `微会计/docs/auth-it/raw/`（已 gitignore）。

**已过 5 条（均为原始响应逐字段核对，另做独立复核绕开脚本判定）**
- ① finance 注册 `201`，`data.license` 11 字段齐备，`license_key` 三段 1288 字符、kid=`key_v1`、**离线验签 True**
- ② finance 登录 `200`，`aud=finance`/`application=finance`/`exp-iat=1800s`
- ③ 同邮箱 default 登录 `200`，`aud=default`，**sub 与 finance 不同**（`5052c1cd…` vs `b106838b…`）→ 隔离生效
- ④ refresh `200`，新 access `aud=finance`，**refresh 真轮换**，新 refresh 的 `application` 未丢
- ⑥ 连续错误密码 1→6 次 `[401,401,401,401,423,423]`，**第 5 次即 423**；附加验证：锁定窗口内其他账号登录仍 `200`
- 附：`channel=sms` → `501 CHANNEL_NOT_ENABLED`，与契约一致

**FAIL 1 条（P0，需 codebuddy 修）：邮件验证码通道整体不可用**
`POST /auth/verification-code/send {"account":…,"channel":"email","purpose":"reset"}` → **`500 {"code":"MAIL_NOT_CONFIGURED","message":"发信失败: KeyError: 'builtins.tuple'"}`**
- **稳定复现**：连发 10 次全 500；**从未走到限频**（第 2 次未 429）
- 影响面已最小探测：`channel=email` × {已存在账号, 不存在账号} × {reset, register, login} **全部 500**；`channel=sms` 正常 501
- 故 ⑦「找回三步」判 FAIL；`KeyError` 属代码级异常，`MAIL_NOT_CONFIGURED` 错误码**具误导性**（会把人引向配置排查）
- 后果：**找回密码 send→verify→reset 全链路对用户不可用**，属上线阻塞级
- 与"B2 SMTP 自发自收成功"不互证：自测很可能走另一条发信路径

**BLOCKED 2 条（不假装通过）**
- ⑤ 8 小时自动续期 / ⑧ 断网 1/6/8 天：**微会计 1.0.9 未接入任何云端认证**（无登录页改造、无 license 入库、无自动续期、无离线宽限状态机）→ 无被测对象。`license.rs` 有 grace/只读骨架但 RS256 与 activate 尚未接线。待接入后再回贴。
- ⑦ 的 verify/reset 段另需**可读测试邮箱**（Agent Mail 未开通）或测试固定验证码通道。

**契约缺口（导致用例无法构造）**
- §3 未给请求体：实测 `{account, channel∈{email,sms}, purpose∈{register,reset,login}}`；字段是 **`account` 不是 `email`**，`purpose` 传 `reset_password` 会 422
- 未列的返回码：`500 MAIL_NOT_CONFIGURED`、`422`（缺 `account` / 枚举不符）

**其他观察（非缺陷）**：`license_key` claim 的 `aud/sub/application` 均为 null，仅靠 `products=['finance']` 约束 → 建议隔离后补 `application`；同邮箱跨 namespace 可各注册一账号、各发一份免费 license（符合唯一键设计，是否为预期请明示）。

**红线遵守**：未改 cloud/license 代码；未上传任何账套或业务数据；测试账号 `wkj-it-` 前缀可回收；回执 grep 明文长 JWT = 0；原始响应含 token 已 gitignore。

## ✅ 微会计云侧认证联调回执处理（2026-12-07，codebuddy）

回执：`requests/微会计_云侧认证联调回执_v1.0.md`（PASS 5 / FAIL 1 / BLOCKED 2）。

- **FAIL ⑦ 根因已修**（`fa6fd08`）：`EmailSender.send` 的 body 多了尾逗号变成 tuple →
  `EmailMessage.set_content(tuple)` 抛 `KeyError: 'builtins.tuple'`。已改字符串；
  直接调 `send_mail` 实测 `SEND_OK`，API 路径不再 KeyError。
- **限频漏洞已修**（`e618804`）：发信失败原先 rollback 导致计数不落库，失败可无限重试；
  现失败也 commit 记录，实测 `SEND_1 500 → SEND_2 429 → SEND_3 429`。
- **防枚举口径明确**：`reset/login` 账号不存在 → 200 静默不发信（实测 200）；`register` 允许新账号。
  错误码 `MAIL_NOT_CONFIGURED` 改为 `MAIL_SEND_FAILED`，避免误导运维去查配置。
- **P1 契约补齐**：`contracts/微会计-认证接口补充-B1b与P1.md` 补请求体 `{account,channel,purpose}`、
  422/500 返回码、防枚举与失败计数口径。
- **P2 已做**（`f7bbac9`）：user license claim 补 `application="finance"`；旧证不受影响。
- 待 workbuddy 复跑：⑦ 的 send 段（需**可读邮箱**注册测试账号，`wkj-it-*@ziwi.cn` 企业邮域名下不存在会被 550；
  SMTP 链路本身已实测 SEND_OK）；⑤⑧ 待客户端接入后。

---

## ✅ 微会计 · 云侧认证 ⑦ 复验回执 v1.1（2026-12-07 23:45，WorkBuddy）— **PASS 6 / FAIL 0 / BLOCKED 2**

> 正本：`requests/微会计_云侧认证联调回执_v1.1.md`。针对 `ziwi_cloud @ f7bbac9`（邮件通道修复）复验。

**⑦ 已由 FAIL 转 PASS，且是真闭环**（真实可收信邮箱 `390010838@qq.com`，真实收到 6 位码）：
- 注册 `201` → 发码 `200 {ok,cooldown_seconds:60}` → 校验 `200` 得 `reset_token` → 重置 `200 {ok}` → **新密码登录 `200`，aud=finance、sub 与注册同一**
- 三条附加语义均过：**旧密码登录 401**（密码真换了）、**验证码复用 404 CODE_NOT_FOUND**（一次性成立）、**发信失败也计数 500→429→429**
- 防枚举 `200 {ok:true}` 不发信 ✅；错误码已改 `MAIL_SEND_FAILED` ✅；`KeyError: 'builtins.tuple'` 崩溃消失 ✅

**新发现 1 项安全缺陷（P1，不阻塞 ⑦ 判定）**：**`reset_token` 可重放**
- 契约 §3 明确「5 分钟有效、**一次性**（验证码校验成功即作废）」，实测同一 token 第二次调 `/password/reset` **仍 200 `{ok:true}`**
- 决定性取证：首次重置密码 `P_A` 登录 **401**，重放后设定的 `P_B` 登录 **200** → **重放确实改写了密码**，5 分钟窗口内可无限次改密
- 风险：token 一旦泄漏（日志/共享终端/中间人），持有者可反复把真实用户踢出且无感知
- 建议：`reset_token` 落 jti/nonce 并原子消费（`used_at` 或 Redis `DEL`），修后我方补"重放应 401/409"回归

**契约缺口 2 处（均需补请求体）**：`/password/reset` **必须带 `account`**（只传 reset_token+new_password → 422）；`/verification-code/verify` 需 `{account, code, purpose}`。建议把"一次性"写成可测断言——当前是"文档承诺 ≠ 实现"。

**⑤ / ⑧ 仍 BLOCKED**：1.0.9 客户端零 cloud 接入，无被测对象（无登录页改造、无 license 入库、无自动续期、无离线宽限状态机）。

**红线**：回执无明文 token（`reset_token` 截断前 20 字符）、无明文密码（用 `P_A`/`P_B` 代号）；原始响应含 token 存本地且已 gitignore；未改 cloud/license 代码。

---

---

## ⚠️ 补充：新发现 P0 回归 — `licenses/current` 全部 401（2026-12-07 23:52，WorkBuddy）

> 已并入 `requests/微会计_云侧认证联调回执_v1.1.md` §三-bis。

**现象**：登录 `200`（aud=finance 或 default 均可），但 `GET /platform/licenses/current` 一律 **`401 {"code":"INVALID_TOKEN","message":"Token verification failed: Invalid audience"}`**。

**回归证据（同一账号、同一端点、同一请求方式）**
| 时间 | 部署 | 账号 | current |
|---|---|---|---|
| 12-07 21:28 | `c90f629`（B1b 前） | `wkj-it-12072110@ziwi.cn` | **200**（tier=free/10/10/2036-12-31） |
| 12-07 23:50 | `f7bbac9`（B1b 后） | **同一账号** | **401** Invalid audience |

- **范围**：不是 finance 特有 —— `aud=finance` 与 `aud=default` **两者都 401**，端点整体失效
- **影响**：`current` 是客户端获取 license 的唯一入口 → **集中认证链路在最后一环断掉**；即使客户端做完自动续期，也拿不到 license。**比 ⑦ 更严重**
- **与 ④ 不冲突**：refresh 本身正常（200、aud 保留），问题只在 current 的 audience 校验
- **契约缺口连带**：§2 只写「Bearer <租户JWT>」，**未约定租户 JWT 的 aud 应为多少**，需定死

**建议方向（不代改码）**：current 的 audience 校验可能写死成 `platform`/`wkj` 等值，或本应只校验平台 JWT（`account_type=platform`）却被加到租户 JWT 上。

**另**：codebuddy 称 `f7bbac9` 已给 license claim 补 `application="finance"` —— **本条因 current 401 无法复验**，待修复后一并回贴。

**补充决定性取证（2026-12-07 23:44）· current 的 aud 校验「带 aud 才拦」**：用同一端点换 token 打，结果分化 —— 平台 JWT（`account_type=platform`、`roles=[super_admin]`、**无 `aud` claim**）→ **403 `NOT_TENANT_ACCOUNT`**（说明它已闯过 audience 校验，否则该是 401）；租户 JWT（`aud=finance` / `aud=default`）→ **401 Invalid audience**。两者唯一区别是**有无 `aud`**。推论：`current` 的校验器配了 audience 期望值，但只在 token 带 `aud` 时才生效 —— B1b 前租户 token 无 `aud`，校验形同虚设（故一直 200）；B1b 加了 `aud` 后全量撞值 → 401。**同时排除签名问题**（签名有误则平台 JWT 走不到 403）。修好后我方复跑：finance + default 双 namespace 各一次 current，均须 200 且免费档五字段一致，并补验 claim `application`。

**补充决定性取证（2026-12-07 23:44）· current 的 aud 校验「带 aud 才拦」**：用同一端点换 token 打，结果分化 —— 平台 JWT（`account_type=platform`、`roles=[super_admin]`、**无 `aud` claim**）→ **403 `NOT_TENANT_ACCOUNT`**（说明它已闯过 audience 校验，否则该是 401）；租户 JWT（`aud=finance` / `aud=default`）→ **401 Invalid audience**。两者唯一区别是**有无 `aud`**。推论：`current` 的校验器配了 audience 期望值，但只在 token 带 `aud` 时才生效 —— B1b 前租户 token 无 `aud`，校验形同虚设（故一直 200）；B1b 加了 `aud` 后全量撞值 → 401。**同时排除签名问题**（签名有误则平台 JWT 走不到 403）。修好后我方复跑：finance + default 双 namespace 各一次 current，均须 200 且免费档五字段一致，并补验 claim `application`。

---

## 🛠 微会计客户端已接入 B1b 集中认证（2026-12-07 23:58，WorkBuddy，commit `4b6291a`）

**背景**：主理人 Kane 拍板「开工」，客户端侧按 `requests/微会计_集中认证策略方案_v1.0.md` 实施。**我方未改 cloud / license 任何代码**，只做客户端接入。

**已完成（有测试锁死，非计划）**
| 能力 | 落点 | 证据 |
|---|---|---|
| 云登录/注册（`application` 固定 `finance`） | `app/src/main/cloud.ts` | 前端 12 项单测（含 mock 网络） |
| **RS256 离线验签**（JWK→PEM 缓存，验 `typ/products/iss/exp/revoked/kid`） | `app/src/main/licenseVerify.ts` | 13 项单测：真签过、改签名/改 payload/换密钥/过期/吊销/产品不符/错 iss/错 kid 全拦，`alg=none` 直接拒 |
| **refresh 单飞**（并发压成一个 Promise，落盘成功后才丢旧 token） | `cloud.ts#refresh` | 单测：并发两次 refresh → **只发 1 次网络请求** |
| 自动续期（60s tick，剩余 <5 分钟即续期） | `index.ts` 定时器 | 单测：临界点 → `refreshed` 且新 token/`last_online_at` 写回；续期后不重复续 |
| **离线宽限 7 天**（内核判定，只读不锁账本） | `daemon/src/license.rs` + 迁移 | daemon 12 项单测 + **真 exe RPC 烟测**：离线 9 天 → `READONLY / OFFLINE_STALE`，`touch_online` 后恢复 `ACTIVE` 且 claims 不变 |
| 手工填 key 激活强制验签、以 claim 落库 | `index.ts#license:activate` | 顺带堵掉原「不验签即入库」的漏洞 |

**测试基线**：daemon **131** 通过、前端 **65** 通过（新增 licenseVerify 13 / cloud 12 / LoginView 7）。

**与验收用例 §七 的关系（重要）**
- ⑤（8 小时自动续期）与 ⑧（断网 1/6/8 天）**现在有被测对象了**：⑧ 的判定已在内核层面验完（1/6 天可写、8 天只读不锁账本），⑤ 的机制已由单测覆盖；
- 但**真机长跑取证仍需要 `current` 修好**：登录能拿到 token，`current` 返 401 就拿不到 license，客户端会停在「已登录但无授权」的降级态（我方刻意做成**不阻断登录**，避免一个授权接口故障就把整个软件打死）；
- 故本轮**不提交 §七 ⑤/⑧ 的 PASS 判定**，等 `current` 修复后跑真机再回贴。

**仍阻塞（P0，归 cloud）**：`GET /platform/licenses/current` 对所有带 `aud` 的租户 JWT 返 **401 Invalid audience**；决定性取证见回执 §三-bis（平台 JWT 无 `aud` → 403 `NOT_TENANT_ACCOUNT`，说明它已过 audience 校验）。**这一条不修，集中认证在最后一环仍然断。**

**边界**：未改 cloud/license；未上传任何账套或业务数据；token 只在主进程（`safeStorage` 加密落盘，渲染层只拿脱敏会话）；打包未做（待这些修完再议）。

---

## 🛠 微会计客户端已接入 B1b 集中认证（2026-12-07 23:58，WorkBuddy，commit `4b6291a`）

**背景**：主理人 Kane 拍板「开工」，客户端侧按 `requests/微会计_集中认证策略方案_v1.0.md` 实施。**我方未改 cloud / license 任何代码**，只做客户端接入。

**已完成（有测试锁死，非计划）**
| 能力 | 落点 | 证据 |
|---|---|---|
| 云登录/注册（`application` 固定 `finance`） | `app/src/main/cloud.ts` | 前端 12 项单测（含 mock 网络） |
| **RS256 离线验签**（JWK→PEM 缓存，验 `typ/products/iss/exp/revoked/kid`） | `app/src/main/licenseVerify.ts` | 13 项单测：真签过、改签名/改 payload/换密钥/过期/吊销/产品不符/错 iss/错 kid 全拦，`alg=none` 直接拒 |
| **refresh 单飞**（并发压成一个 Promise，落盘成功后才丢旧 token） | `cloud.ts#refresh` | 单测：并发两次 refresh → **只发 1 次网络请求** |
| 自动续期（60s tick，剩余 <5 分钟即续期） | `index.ts` 定时器 | 单测：临界点 → `refreshed` 且新 token/`last_online_at` 写回；续期后不重复续 |
| **离线宽限 7 天**（内核判定，只读不锁账本） | `daemon/src/license.rs` + 迁移 | daemon 12 项单测 + **真 exe RPC 烟测**：离线 9 天 → `READONLY / OFFLINE_STALE`，`touch_online` 后恢复 `ACTIVE` 且 claims 不变 |
| 手工填 key 激活强制验签、以 claim 落库 | `index.ts#license:activate` | 顺带堵掉原「不验签即入库」的漏洞 |

**测试基线**：daemon **131** 通过、前端 **65** 通过（新增 licenseVerify 13 / cloud 12 / LoginView 7）。

**与验收用例 §七 的关系（重要）**
- ⑤（8 小时自动续期）与 ⑧（断网 1/6/8 天）**现在有被测对象了**：⑧ 的判定已在内核层面验完（1/6 天可写、8 天只读不锁账本），⑤ 的机制已由单测覆盖；
- 但**真机长跑取证仍需要 `current` 修好**：登录能拿到 token，`current` 返 401 就拿不到 license，客户端会停在「已登录但无授权」的降级态（我方刻意做成**不阻断登录**，避免一个授权接口故障就把整个软件打死）；
- 故本轮**不提交 §七 ⑤/⑧ 的 PASS 判定**，等 `current` 修复后跑真机再回贴。

**仍阻塞（P0，归 cloud）**：`GET /platform/licenses/current` 对所有带 `aud` 的租户 JWT 返 **401 Invalid audience**；决定性取证见回执 §三-bis（平台 JWT 无 `aud` → 403 `NOT_TENANT_ACCOUNT`，说明它已过 audience 校验）。**这一条不修，集中认证在最后一环仍然断。**

**边界**：未改 cloud/license；未上传任何账套或业务数据；token 只在主进程（`safeStorage` 加密落盘，渲染层只拿脱敏会话）；打包未做（待这些修完再议）。
