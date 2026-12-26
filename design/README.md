# 设计记录

按已确认场景记录操作路径、数据流、状态变化和限制。原型注明版本、适用范围和未实现部分。关联需求和模块接口。

## 当前设计依据

[ADR 0002](../adr/0002-frontend-reference.md) 已确认 AllTrails 为地图与路线等对应场景的直接参照；Pinterest 为独立图库参照；装备延续原项目展示。Q01 核对实际界面后记录具体页面和交互。底栏新建出行按 [ADR 0010](../adr/0010-outing-create-entry.md) 执行。整体导航排列与其他页面布局仍待定。

## 当前探索主题

[筛选器选择](../discovery/topics/trail-filters.md) 沿用 AllTrails 对应场景。按 [ADR 0005](../adr/0005-trail-pass-through.md)，在创建出行的徒步选线中，短暂经过的路线在「途经本区」靠后展示，仍可打开详情并选用完整路线。默认排序见 [ADR 0006](../adr/0006-trail-map-ranking.md)。按 [ADR 0007](../adr/0007-trail-search-map-follow.md)，全库搜索明确命中时地图自动跟随。按 [ADR 0008](../adr/0008-trail-search-overview.md)，命中多条时自动展示完整范围和底部卡片。点卡片或单条路线标记查看全程，可返回全部结果，再回搜索前视野。返回保留最新勾选。

按 [ADR 0009](../adr/0009-trail-marker-clustering.md)，密集起点自动合并，数字代表路线条数。点数字放大并同步组内卡片。同起点时展开轨迹，使用与卡片一致的编号。组内查看单条路线后可逐级退回。搜索后手动拖动、缩放的处理见[待讨论事项](../discovery/topics/trail-filters.md)。

[出行创建、报名与准备](../specs/outing-preparation.md) 已明确活动模板、库内选线、共享规划、报名和分阶段准备。按 [ADR 0004](../adr/0004-outing-location-summary.md)，创建第一页只填名称、时间和活动类型。地区来自各活动所选路线和地点。适配手机竖屏、横屏和电脑。路线选择器首屏和装备表头排列见[探索记录](../discovery/topics/outing-preparation.md)。讨论中的操作示意未接入正式服务。

## Q06 底栏新建出行

2026-12-26 [用户已确认](../discovery/topics/outing-preparation.md#q06-创建出行只有一个入口)新建出行的唯一入口放在底部栏中，可展开与隐藏。此前示意图中右上角的按钮取消。产品首页仍待定。

**用户已确认的操作**　以出行列表为例，再点已选中的「出行」或从该项上拉，底栏向上展开，显示「＋ 新建出行」。下拉、再点、点外部或切换栏目收起。保留横滑切换。只有点「新建出行」才打开创建第一页，返回列表时底栏收起。展开或收起不更改出行资料。

手势依据为旧试用版 [useTabGesture.ts](https://github.com/Abrahamcjw/greencamp-journal/blob/817bbb8267a5505ca61141bb025b413ecd958075/src/ui/useTabGesture.ts) 和 [IosTabBar.vue](https://github.com/Abrahamcjw/greencamp-journal/blob/817bbb8267a5505ca61141bb025b413ecd958075/src/components/IosTabBar.vue)。参照 [Open UI · CRED 1814000077](https://github.com/Abrahamcjw/open-ui/blob/main/guides/references/1814000077/DESIGN.md) 的底栏展开与箭头反馈、[AllTrails 1888990315](https://github.com/Abrahamcjw/open-ui/blob/main/guides/references/1888990315/DESIGN.md) 的栏目切换反馈。交互示意已确认，未接入产品或正式数据。
