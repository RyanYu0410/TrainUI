# The Subway Nexus — 地铁信息交互原型

[English](README.md) · [简体中文](README.zh-CN.md)

本项目以纽约 G 线为研究对象，将 MTA 实时到站信息转化为更直观的路线图及乘客信息界面，探索如何降低乘客在地铁站内理解复杂交通信息的负担。

## 核心功能

- GTFS-Realtime 实时到站信息解析。
- 横向、纵向及 MTA 风格路线图。
- 深浅色、彩色与黑白显示切换。
- 站点信息、列车详情及实验性路线规划。
- Node.js / Express 后端与浏览器界面。

## 运行

安装 Node.js 18+，执行 `npm ci` 和 `npm start`。如有需要，在本地配置 `MTA_API_KEY`，不要提交密钥文件。访问 http://localhost:3000。

该项目为实验性设计原型，并非 MTA 官方产品。