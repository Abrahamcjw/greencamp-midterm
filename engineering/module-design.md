# 模块设计

按真实调用列出职责、输入输出、数据归属、失败处理、调用方和扩展方式。检查已有模块能否复用。共享规则集中维护，项目差异由明确接口传入。

## 来源与候选结构

- [原项目主分支](https://github.com/Abrahamcjw/greencamp-journal/tree/7eea17b8dc1bc861b9d2fce137a46b37d8bd5342) 具有 Vue、TypeScript、MapLibre GL、Cloudflare Workers、D1、R2、媒体处理及装备组件。
- [开发分支](https://github.com/Abrahamcjw/greencamp-journal/blob/817bbb8267a5505ca61141bb025b413ecd958075/DEMO.md) 已有 Three.js、三条路线的 DEM 地形、文件导入、出行及库存试用实现。试用数据与正式服务分开。
- 建议核对地图与地理查询、路线、出行、媒体、装备、角色各自的职责及共享接口；当前尚未确认最终模块划分或技术选型。
- 旧代码在完成引用、数据及测试检查后按需移入新仓库。新项目不继承旧部署配置、账号或正式数据。

见[任务表](../TASKS.md) Q02–Q05。
