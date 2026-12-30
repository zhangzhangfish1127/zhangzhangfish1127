<div align="center">

<a href="https://ijhub.ccwu.cc">
  <img src="./assets/hero.svg" width="100%" alt="Zhangzhangfish - 像素喷水鲸鱼" />
</a>

</div>

> 试图用 AI 做点东西。项目代码主要由 **DeepSeek** 协作编写。  
> 主线任务是把课本上静态的图表变成能拖、能玩的实验 —— 也就是 **[IJHub](https://ijhub.ccwu.cc)**。

```text
┌──────────────────────────────────────────────────────────────┐
│  STACK  //  HTML5 Canvas · JavaScript · Cloudflare Workers    │
│  MODE   //  Lightweight · Self-hosted · Privacy-first        │
│  LINK   //  ijhub.ccwu.cc  |  zhangzhangfish.dpdns.org        │
└──────────────────────────────────────────────────────────────┘
```

## [01] 重点项目 // IJHUB

<div align="center">

<a href="https://ijhub.ccwu.cc">
  <img src="./assets/ijhub.svg" width="100%" alt="IJHub 初中学习站" />
</a>

</div>

**IJHub 初中学习站** —— 初中全科动态交互实验室。  
入口：**[ijhub.ccwu.cc](https://ijhub.ccwu.cc)** ｜ 源码：**[zhangzhangfish1127/ijhub](https://github.com/zhangzhangfish1127/ijhub)**

| 特性 | 说明 |
| :--- | :--- |
| 40+ 交互实验 | 覆盖光学、力学、运动学、电与磁、化学、生物、地理、数学；拖动滑块，画面、读数、表格同步变化 |
| 无障碍与主题 | 浅色 / 深色 / 跟随系统切换，首帧不白闪；内置 5 种色觉方案，支持键盘操作 |
| 纯本地存储 | 做题记录、最近查看和偏好只存在浏览器本地，支持导出与导入，不经过服务器 |
| 打开即用 | 无需注册、纯静态部署在 Cloudflare Pages；每个模块独立成页，适合课堂直接演示 |

## [02] 其他作品

所有项目的在线入口与导航都收在个人工作台：**[zhangzhangfish.dpdns.org](https://zhangzhangfish.dpdns.org)**

| 项目 | 简介 | 入口 |
| :--- | :--- | :--- |
| **ijhub** | 初中全科动态交互实验室（主项目） | [站点](https://ijhub.ccwu.cc) · [仓库](https://github.com/zhangzhangfish1127/ijhub) |
| **zshare** | 极简文件分享：Worker 接口与权限控制 + S3 中转，支持 5.1MB 分片上传与密码保护 | [站点](https://zshare.ccwu.cc) · [仓库](https://github.com/zhangzhangfish1127/zshare) |
| **openlist-worker** | 运行在 Cloudflare Worker 上的网盘聚合服务，支持 WebDAV 与 S3 | [站点](https://pan.zhangzhangfish.dpdns.org) · [仓库](https://github.com/zhangzhangfish1127/openlist-worker) |
| **ztool** | 浏览器端格式转换工具箱，借助 FFmpeg.wasm 在本地处理图片、音视频与文档 | [站点](https://ztool.ccwu.cc) · [仓库](https://github.com/zhangzhangfish1127/ztool) |
| **zBookshelf** | 在线书架与阅读器，支持 EPUB / PDF 导入和阅读数据持久保存 | [站点](https://zbookshelf.ccwu.cc) · [仓库](https://github.com/zhangzhangfish1127/zbookshelf) |
| **zchat&draw** | 频道聊天 + 无限画布协作画板，由 Durable Objects 支撑多人实时同步 | [站点](https://zchat.ggff.net) · [仓库](https://github.com/zhangzhangfish1127/zchat) |

## [03] 关于这些代码

- 大部分项目是我和 **DeepSeek** 一起写出来的：我提需求、试效果、挑毛病，它负责把想法落成代码。
- 偏好**轻量自托管**和**隐私优先**：能纯静态就不上后端，能在浏览器本地算就不把文件传走。
- 喜欢像素和简单直接的东西。如果 IJHub 对你或身边的初中生有用，欢迎给个 Star。
