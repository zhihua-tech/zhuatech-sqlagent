# ZhuaTech SQLAgent

## 查询任务台账与执行历史

通过正式工作台下达、查询和反馈查询任务。进度取自真实数据；按部门隔离，提交支持回执重放与并发冲突检查。详情关联同部门同编号的核算异常。主管可暂停执行、调整数量与截止日、记录原因并恢复，历史回执保留提交时的进度。升级依次执行 Flyway 至 V4。[操作和回执说明](docs/EXECUTION.md)。

## 只读查询结果与扫描资源预算：异常处理与独立复核

在 [专项核算工作台](docs/REVIEW-DESK.md) 查看结果，选择异常条目登记、修正和提交复核。附只读权限核对结果、执行计划编号及参数绑定依据。支持退回重提、逾期筛选和逐版查阅，提交人不能复核自己的记录。执行核算不写库，确认登记后保存选中记录及处置历史。升级需执行 Flyway V2。

2026-10-23 功能更新：**命名 SQL 参数绑定检查**。扫描命名参数，跳过字符串、标识符、行注释和块注释，识别缺失或多余绑定；拒绝未闭合字面量。不执行 SQL，不替代数据库只读账号、SQL 解析器和权限控制。 [接口、操作与边界说明](docs/AI_PRACTICAL_UPGRADE_20261023.md)。

[简体中文](README.md) | [English](README.en.md)

企业数据查询智能体社区源码版：把自然语言问题转换为带权限门禁、扫描限制、SQL 预览和审计证据的安全查询计划。

[![Java 21](https://img.shields.io/badge/Java-21-245b82)](backend/pom.xml) [![Spring Boot](https://img.shields.io/badge/Spring_Boot-4-2f6f9e)](backend/pom.xml) [![Vue 3](https://img.shields.io/badge/Vue-3-42b883)](frontend/package.json) [![MySQL 8](https://img.shields.io/badge/MySQL-8-4479a1)](compose.yaml) [![License](https://img.shields.io/badge/license-personal_noncommercial-c4873b)](LICENSE)

由[知华科技（上海如静知华信息科技有限公司）](https://www.zhuatech.cn/)设计与维护。Java 根包为 `cn.zhuatech.sqlagent`。


## 本次升级：只读查询结果与扫描资源预算

根据执行计划估计的扫描行数、结果行数及平均行宽核对资源门槛，同时要求只读事务和参数绑定声明。不会执行SQL或证明SQL语法安全。

新增已认证的结构化录入工作台（`/operations.html`），支持批量核算、逐条结果依据、分级复核和CSV/完整JSON导出。结果由真实后端算法计算，不是预置演示数字。所有数值精确传递，不调用外部模型。

**单独执行核算**时：不写库、不审批、不自动执行财务、签署、销毁或设备控制。输入条件满足不是执行授权。[算法、输入边界与接口说明](docs/OPERATIONS-REVIEW.md)。
## 控制面，而不只是 SQL 生成器

SQLAgent 将问题、候选表、预计扫描量、敏感数据和读写意图放进同一次决策。社区版用本地可测试规则生成 SQL 草案；写操作、非法表标识会直接阻断，敏感字段与大表扫描进入人工复核。

![SQLAgent 管理控制台](docs/images/sqlagent-admin.png)

管理端用于维护数据连接、安全策略、查询队列和人工复核记录。

![SQLAgent H5 查询工作台](docs/images/sqlagent-h5.png)

移动工作台适合分析师查看查询计划、数据字典、审批状态并反馈结果偏差。

### 已实现

- 自然语言查询任务和 SQL 安全计划接口 `POST /api/ai/sql/plan`
- 只读门禁、租户条件、敏感字段控制、扫描量分级和非法标识拦截
- JWT 岗位权限、管理端与响应式 H5 工作台
- MySQL + Flyway 数据版本，H2 自动化测试，Docker Compose 一键编排
- 不依赖外部大模型、不需要 API Key，便于本地学习和二次研究

## 本地体验

```bash
cd frontend
npm install
npm run dev:demo
```

打开 `http://localhost:5173`，可使用 `planner / Demo@2026` 进入治理端，或使用 `operator / Demo@2026` 进入分析师端。所有人物、数据源和查询记录均为虚构演示数据。

后端启动、数据库配置与接口示例见 [部署文档](deploy/README.md)、[API 文档](docs/api.md)和[架构说明](docs/architecture.md)。

## 使用边界

本工程仅能用于个人、非商业性的学习、研究和技术交流，**不得商用**。企业内部使用、生产部署、SaaS、项目交付、品牌替换、收费服务或二次销售，必须事先取得上海如静知华信息科技有限公司书面授权；完整条款见 [LICENSE](LICENSE)。

企业数据治理、自然语言查询、私有模型接入、OPC/业务系统集成、软件项目外包和深度定制，请访问[知华科技官网](https://www.zhuatech.cn/)或扫码咨询：

| 技术与方案咨询 | 商业授权及定制 |
| --- | --- |
| ![微信咨询二维码一](docs/images/zhuatech-wechat-consulting.png) | ![微信咨询二维码二](docs/images/zhuatech-wechat-consulting-2.png) |

关键词：企业 SQL Agent、自然语言查数、Text-to-SQL、数据治理、数据安全、Java AI 源码、知华科技、上海如静知华信息科技有限公司。

## 企业 SQL 执行策略

`POST /api/enterprise/sqlagent/execution-policy` 对真实候选 SQL 执行只读、单语句、表白名单、租户条件、敏感字段用途、扫描成本和结果行数门禁，返回放行、安全改写、人工复核或拒绝，并生成审计哈希。详见[SQL 执行策略说明](docs/ENTERPRISE_SQL_EXECUTION_POLICY.md)。

## 查询发布与运行时控制

`POST /api/enterprise/sqlagent/query-release` 继续校验验证样例、字段血缘、参数绑定、脱敏、超时、结果上限、扫描规模和审批职责分离，并生成可追踪发布指纹，输出 `APPROVE / REVIEW / REJECT`。详见[查询发布门禁](docs/ENTERPRISE_QUERY_RELEASE.md)。

<!-- Copyright 2026 上海如静知华信息科技有限公司 -->

## 输入对照与版本化快照

在既有「只读查询结果与扫描资源预算」基础上，新增 `/comparison.html`：基准与候选两组数据都由当前真实算法重算，按编号展示新增、移除、逐字段变化和精确数值差，支持筛选、分页和全量导出。原核算入口可导出输入快照，对照页经后端完整校验后整体导入；失败不覆盖当前输入。

快照区分项目、字段契约及算法版本。建议较宽松不代表风险已下降，输入摘要不是签名；操作人和时间仅为响应元数据，不是持久化审计。本次未新增模型调用或业务写入，也不代表全系统生产认证。详见[输入对照操作与接口说明](docs/INPUT-COMPARISON.md)。
