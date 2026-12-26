# 决策与进度

## 用户决策队列

主问题用 Q01，子问题用 Q01.01，按顺序分配，保留原编号。每项链接到[主题](discovery/index.md)及相关决定。子项确认后保留其他待决事项。

| 编号 | 问题 | 答复与出处 | 讨论状态 | 关联文档 |
| --- | --- | --- | --- | --- |
| Q01 | AllTrails 参照版本、设备、页面范围及操作路径核对 | 已明确创建出行中的徒步选线场景 | 探索中 | [筛选器选择](discovery/topics/trail-filters.md) |
| Q01.01 | 创建第一页及出行地区来源 | 用户确认方案 B，第一页取消地点，按各活动所选路线和地点自动汇总 | 已确认 | [ADR 0004](adr/0004-outing-location-summary.md) · [用户原话](discovery/topics/trail-filters.md) |
| Q01.02 | 仅部分轨迹进入地图框时是否列出整条路线 | 方案 B，短暂经过仍保留在「途经本区」，降低优先级，仍可选整条路线 | 已确认 | [ADR 0005](adr/0005-trail-pass-through.md) · [用户原话](discovery/topics/trail-filters.md) |
| Q01.03 | 地图选线中起点和框内占比冲突时如何排 | 默认按框内占比降序，同占比优先起点在框内的路线，两项相同保持原顺序 | 已确认 | [ADR 0006](adr/0006-trail-map-ranking.md) · [临安两条路线对照与用户答复](discovery/topics/trail-filters.md) |
| Q01.04 | 在临安搜到临海的大雷山后地图是否跟随 | 修订 C，全库搜索明确命中后地图自动跟随，保留跨区勾选，可返回原视野 | 已确认 | [ADR 0007](adr/0007-trail-search-map-follow.md) · [用户原话](discovery/topics/trail-filters.md) |
| Q01.05 | 搜索临安命中多条路线时地图如何展示 | 自动容纳全部命中轨迹，同步底部卡片，可查看单条全程并逐级返回 | 已确认 | [ADR 0008](adr/0008-trail-search-overview.md) · [用户原话](discovery/topics/trail-filters.md) |
| Q01.06 | 密集路线标记如何区分 | 默认动态聚合，点击数字放大并同步组内卡片，同起点按轨迹编号展开 | 已确认 | [ADR 0009](adr/0009-trail-marker-clustering.md) · [用户原话](discovery/topics/trail-filters.md) |
| Q01.07 | 搜索后手动拖动或缩放地图，卡片和搜索词如何变化 | 用户提出临安案例，待交互演示与讨论 | 探索中 | [用户原话](discovery/topics/trail-filters.md) |
| Q02 | 二维三维地图方案、状态共享、DEM 来源和覆盖方式 |  | 待确认 | [启动时的需求](discovery/topics/start.md) |
| Q03 | 空间查询、媒体查询、出行正式数据模型及接口 |  | 待确认 | [启动时的需求](discovery/topics/start.md) |
| Q04 | 媒体类型、缺失位置的媒体展示与关联规则 |  | 待确认 | [启动时的需求](discovery/topics/start.md) |
| Q05 | 旧代码与旧资料复用、迁移范围及检查方法 |  | 待确认 | [启动时的需求](discovery/topics/start.md) |
| Q06 | 出行的路线要求、创建入口及首页规则 | 2026-12-26 用户确认含徒步须选已有路线，其他活动选地点。创建出行只有一个入口，底栏展开、隐藏与横滑操作已确认。产品首页待定 | 部分确认 | [ADR 0003](adr/0003-outing-route-requirement.md) · [ADR 0010](adr/0010-outing-create-entry.md) · [出行案例](discovery/topics/outing-preparation.md) |

## 后续事项

转交和延期事项保留原问题编号。区分待定设计与已授权任务。

| 来源 | 事项与依赖 | 去向及阶段 | 完成条件 | 规范进度 | 实现进度 | 检查结果 |
| --- | --- | --- | --- | --- | --- | --- |

## 开发任务

2026-12-24 按现行产品定位划分开发任务。Q 编号记录待决定问题；T 编号记录开发工作。任务划分不改变既有业务决定，也不代表业务实现或发布已获授权。

表中依赖表示进入正式实现前需要的前置成果。文档核对、原型检查及不受待定问题影响的准备工作可以并行。每个任务的范围、负责文档、完成条件见[开发计划](engineering/development-plan.md)。

| 编号 | 任务 | 工作组 | 前置任务 | 来源或关联问题 | 规范进度 | 实现进度 | 检查结果 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [T01](engineering/development-plan.md#t01) | 产品参照与页面操作路径 | 准备 | 无 | Q01、Q06 | 探索中 | 未开始 | 未检查 |
| [T02](engineering/development-plan.md#t02) | 来源代码与数据复用检查 | 准备 | 无 | Q05 | 待完善 | 未开始 | 未检查 |
| [T03](engineering/development-plan.md#t03) | 技术方案与数据接口 | 准备 | T02 | Q02–Q06 | 待完善 | 未开始 | 未检查 |
| [T04](engineering/development-plan.md#t04) | 独立工程与共享服务基础 | 基础 | T02、T03 | Q03、Q05 | 待完善 | 未开始 | 未检查 |
| [T05](engineering/development-plan.md#t05) | 角色库与共创关系 | 基础 | T04 | 共创规格 | 待完善 | 未开始 | 未检查 |
| [T06](engineering/development-plan.md#t06) | 地理数据与统一路线库 | 空间 | T04 | Q01.02–Q01.06、Q02、Q03 | [部分明确](specs/outing-preparation.md) | 未开始 | 未检查 |
| [T07](engineering/development-plan.md#t07) | 共用二维三维地图与 DEM | 空间 | T04、T06 | Q02 | 待完善 | 未开始 | 未检查 |
| [T08](engineering/development-plan.md#t08) | 地图探索与专业路线预览 | 空间 | T01、T06、T07 | Q01、Q02、Q06 | [部分明确](specs/outing-preparation.md) | 未开始 | 未检查 |
| [T09](engineering/development-plan.md#t09) | 媒体存储、EXIF 与空间查询 | 记忆 | T04、T05、T06 | Q03、Q04 | 待完善 | 未开始 | 未检查 |
| [T10](engineering/development-plan.md#t10) | 独立出行与成员安排 | 出行 | T01、T04、T05、T06 | Q03、Q06 | [部分明确](specs/outing-preparation.md) | 未开始 | 未检查 |
| [T11](engineering/development-plan.md#t11) | 装备产品、规格、库存与展示 | 出行 | T01、T04、T05、T09 | 装备规格 | 待完善 | 未开始 | 未检查 |
| [T12](engineering/development-plan.md#t12) | 旅行前清单、备忘与采购 | 出行 | T08、T10、T11 | 出行及装备规格 | [部分明确](specs/outing-preparation.md) | 未开始 | 未检查 |
| [T13](engineering/development-plan.md#t13) | 共同记录与出行回顾 | 记忆 | T05、T08、T09、T10、T11 | Q03、Q04 | 待完善 | 未开始 | 未检查 |
| [T14](engineering/development-plan.md#t14) | 独立图库与全局空间记忆 | 记忆 | T01、T07、T09、T13 | Q01、Q04 | 待完善 | 未开始 | 未检查 |
| [T15](engineering/development-plan.md#t15) | 费用登记与集中结算 | 出行 | T10、T12 | 费用决定 | 待完善 | 未开始 | 未检查 |
| [T16](engineering/development-plan.md#t16) | 旧资料迁移与全程验收 | 验收 | T08、T12、T13、T14、T15 | Q05、全部适用规格 | 待完善 | 未开始 | 未检查 |

## 回顾与恢复

按日期记录主题、回顾链接、用户确认的调整和下次继续的位置。

### 项目启动

2026-12-24：独立项目按 BDG 初始化。产品范围见 [ADR 0001](adr/0001-product-scope.md)，前端参照见 [ADR 0002](adr/0002-frontend-reference.md)。

**下一步**　核对 AllTrails 实际页面与操作路径，补充技术选型与复用检查。当前无业务代码、无测试结果、无部署。

### 任务划分

2026-12-24：建立 T01–T16，保留 Q01–Q06 及已有答复。工作分为准备、基础、空间、出行、记忆及验收。T01 和 T02 可并行开展。Q 编号只有在存在影响范围的未决选择时进入用户决策；常规资料核对和技术设计按协作规则执行。

### T01 开始：筛选器选择

2026-12-24 用户指定从筛选器开始。已核对 AllTrails 官方筛选说明。早期对筛选目标的理解已按 12 月 26 日的[范围澄清](discovery/topics/outing-preparation.md#行前准备从哪里开始)修正。原讨论保留在[筛选器主题](discovery/topics/trail-filters.md)。未确认新增功能，未实施代码。

### 2026-12-26 记录出行流程，继续路线筛选器

用户确认 Q06 的创建条件，详见[出行规范及验收场景](specs/outing-preparation.md)。Q06 产品首页部分保留。T01、T08、T10、T12 相关设计边界见[待核对事项](discovery/topics/outing-preparation.md)。本轮只更新文档，未实施、未验收、未发布。

同日用户在 [Q01.01](discovery/topics/trail-filters.md) 确认创建第一页取消地点，按各活动所选路线和地点自动汇总出行地区。见 [ADR 0004](adr/0004-outing-location-summary.md)。Q06 的徒步选线规则保持有效。

同日确认 [Q01.02](adr/0005-trail-pass-through.md) 保留短暂经过的路线、[Q01.03](adr/0006-trail-map-ranking.md) 地图默认排序、[Q01.04](adr/0007-trail-search-map-follow.md) 搜到明确目标后地图自动跟随，以及 [Q01.05](adr/0008-trail-search-overview.md) 多条搜索结果自动同屏，地图与卡片联动。旧库轨迹仅用于离线对照。

同日确认 [Q01.06](adr/0009-trail-marker-clustering.md) 密集标记默认聚合，同起点展开轨迹并按编号联动卡片。下一项 [Q01.07](discovery/topics/trail-filters.md) 讨论搜索后手动拖动或缩放时的卡片和搜索词。无结果、多选区等细节仍待讨论。本轮只更新文档，未实施、未验收、未发布。

### 2026-12-26 行前准备的起点

按[用户澄清](discovery/topics/outing-preparation.md#行前准备从哪里开始)，从社团已经确定去哪玩开始梳理[行前准备](specs/outing-preparation.md)。不设计目的地推荐。Q01.01 至 Q01.06 保持有效。Q01.07 的手动拖动和缩放、Q06 的首页和入口位置仍未决定。本次仅澄清需求范围，不增加开发任务。

### 2026-12-26 Q06 确认底栏新建出行

唯一入口位于底栏「出行」的展开区域，见 [ADR 0010](adr/0010-outing-create-entry.md)。用户确认了[交互示意](design/README.md#q06-底栏新建出行)。T01、T10 尚未完成产品实现与验收。产品首页仍待定。下次从[徒步和露营的组合填写](discovery/topics/outing-preparation.md)继续。
