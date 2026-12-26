# 0003 按活动类型确定出行的路线要求

- 日期　2026-12-26
- 状态　Accepted（用户已确认）
- 关联　Q06 的出行创建部分、Q03、T06、T08、T10
- 来源　[出行案例与确认原话](../discovery/topics/outing-preparation.md)

## 背景与选择

旧项目 [0010](https://github.com/Abrahamcjw/greencamp-journal/blob/817bbb8267a5505ca61141bb025b413ecd958075/adr/0010-unified-route-library.md) 允许无路线出行，[0011](https://github.com/Abrahamcjw/greencamp-journal/blob/817bbb8267a5505ca61141bb025b413ecd958075/adr/0011-route-first.md) 将已有路线作为创建前提。全部可选会让徒步缺少可复用的路线，全部必选会迫使直接前往营地或水边的成员额外建路线。

## 决定

勾选徒步时，创建出行必须关联至少一条已存在于统一路线库的路线，可多选。其他活动各选地点。仅有露营、桨板、钓鱼中的一项或多项时，可以不关联任何路线。徒步与其他活动并存时，地点不能抵作徒步路线。

## 影响

在出行的徒步活动上检查库内路线引用。出行整体允许零条路线。路线筛选器返回库内路线，地点活动保留自己的地点和时间。详见[创建、报名与准备规范](../specs/outing-preparation.md)。路线资料缺失时的入库路径、首页和入口排序仍待定。

此决定仅处理[继承范围](../specs/inherited-scope.md)中的路线约束，保留 [0001 产品定位](0001-product-scope.md) 和 [0002 前端参照](0002-frontend-reference.md)。旧仓库及其历史记录保持原样。
