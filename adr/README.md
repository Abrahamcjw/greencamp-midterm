# 架构决策记录（ADR）

一份文件记录一项可独立确认的选择。文件名用四位递增编号和英文短名。记录日期、状态、背景、备选方案、决定、理由、影响、关联问题和规范。保留状态变更日期和原因。

候选为 Proposed（待确认），用户确认后改为 Accepted（已确认），拒绝后改为 Rejected（已拒绝）。暂停用 Suspended（已暂停），注明恢复条件。无替代方案且停止适用时用 Deprecated（已废弃）。

实质变更新建记录。新决定确认前保留原有效决定。全部替代后原记录改为 Superseded（已被替代），双方互链。部分替代时注明各自有效范围。保留历史正文。同步索引和受影响的规范、设计及任务。

| 编号与链接 | 状态 | 适用范围 | 关联问题 |
| --- | --- | --- | --- |
| [0001 产品定位与范围](0001-product-scope.md) | Accepted | 项目范围 | 启动 |
| [0002 前端产品参照](0002-frontend-reference.md) | Accepted | 前端设计 | Q01 |
| [0003 按活动类型确定出行的路线要求](0003-outing-route-requirement.md) | Accepted | 出行创建与已有路线关联 | Q06（创建部分） |
| [0004 根据各活动所选路线和地点汇总出行地区](0004-outing-location-summary.md) | Accepted | 创建首屏、出行地区来源 | Q01.01 |
| [0005 保留短暂经过选区的路线](0005-trail-pass-through.md) | Accepted | 创建出行时的徒步地图筛选 | Q01.02 |
| [0006 徒步地图选线按框内占比排序](0006-trail-map-ranking.md) | Accepted | 创建出行时的徒步地图默认排序 | Q01.03 |
| [0007 全库搜索命中目标路线后地图自动跟随](0007-trail-search-map-follow.md) | Accepted | 创建出行时的徒步搜索与跨区选择 | Q01.04 |
| [0008 多条搜索结果自动同屏](0008-trail-search-overview.md) | Accepted | 创建出行时的徒步搜索结果总览与单条预览 | Q01.05 |
| [0009 密集路线标记自动聚合与同起点展开](0009-trail-marker-clustering.md) | Accepted | 创建出行时的徒步路线标记、分组和预览 | Q01.06 |
| [0010 从底部栏新建出行](0010-outing-create-entry.md) | Accepted | 唯一新建入口、展开和收起、横滑切换及返回 | Q06（入口部分） |
