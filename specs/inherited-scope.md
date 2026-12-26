# 已确认业务范围与来源

本文件登记旧项目中仍适用的共识。详细规则须与所列固定版本核对后转入对应规格。本次不直接复制旧项目全部任务或实现。

| 对象 | 保留范围 | 来源 |
| --- | --- | --- |
| 共创 | 单账号、多角色、多人代录、共享编辑、角色卡 | [共创规格](https://github.com/Abrahamcjw/greencamp-journal/blob/817bbb8267a5505ca61141bb025b413ecd958075/specs/co-creation.md) |
| 区域与路线 | AOI 覆盖多条路线；POI；共享地点与路线专属标点；预设及导入路线共用路线库；按地理位置归档 | [地图](https://github.com/Abrahamcjw/greencamp-journal/blob/817bbb8267a5505ca61141bb025b413ecd958075/specs/map.md)、[统一路线库](https://github.com/Abrahamcjw/greencamp-journal/blob/817bbb8267a5505ca61141bb025b413ecd958075/adr/0010-unified-route-library.md) |
| 出行 | 独立创建及持续维护；一次出行可关联多条路线；报名、实际参与、各路线完成分别记录；集合、拼车、采购、备忘、记录与回顾 | [出行](https://github.com/Abrahamcjw/greencamp-journal/blob/817bbb8267a5505ca61141bb025b413ecd958075/specs/outings.md) |
| 装备 | 同款产品卡、规格变体、个人与红色营地样品间的来源库存；归属、携带、实际使用分别记录；保留使用历史 | [装备](https://github.com/Abrahamcjw/greencamp-journal/blob/817bbb8267a5505ca61141bb025b413ecd958075/specs/equipment.md) |
| 清单 | 可复用物品与分类；按人和来源分配；数量缺口与装包确认；复制时重新分工 | [装备](https://github.com/Abrahamcjw/greencamp-journal/blob/817bbb8267a5505ca61141bb025b413ecd958075/specs/equipment.md) |
| 费用 | 普通费用全员均摊；油费合并按乘客均摊，不按车辆分摊；司机不参与油费均摊；集中结算、逐笔确认 | [费用决定](https://github.com/Abrahamcjw/greencamp-journal/blob/817bbb8267a5505ca61141bb025b413ecd958075/adr/0007-expense-splitting.md) |
| 回忆 | 多人补充、时间地点、关联角色与出行、详情间关联访问；减少重复登记 | [回忆](https://github.com/Abrahamcjw/greencamp-journal/blob/817bbb8267a5505ca61141bb025b413ecd958075/specs/memories.md) |
| 图库 | 独立纯视觉浏览；进入详情查看记录及其他关系 | [前端参照](../adr/0002-frontend-reference.md) |

## 旧决定的适用范围

[ADR 0010](https://github.com/Abrahamcjw/greencamp-journal/blob/817bbb8267a5505ca61141bb025b413ecd958075/adr/0010-unified-route-library.md) 允许无路线出行，[ADR 0011](https://github.com/Abrahamcjw/greencamp-journal/blob/817bbb8267a5505ca61141bb025b413ecd958075/adr/0011-route-first.md) 要求先选择路线。中期创建时以 [ADR 0003](../adr/0003-outing-route-requirement.md) 为准。只要包含徒步就必须关联已有路线，其余活动选地点即可。Q06 的首页规则仍待定。创建后再报名、个人选装和汇总按[出行准备](outing-preparation.md)执行。旧版实时定位、运动指标及导航相关规划须按新产品范围检查。保留专业路线信息与用户主动导入实走记录的既有能力，不增加专业导航要求。

正式业务接口、表结构及数据迁移尚未实施。
