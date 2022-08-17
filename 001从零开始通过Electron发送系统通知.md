---
title: 001从零开始通过Electron发送系统通知

tags:

- Electron

- 系统通知

categories:

- ElectronAppBlog

- Electron应用博客连载
---


## 本节我们实现一个Electron 提醒RSS更新的应用

- 我们可以订阅RSS源，支持自定义设置爬取的间隔时间。

- 主面板支持增删改查多条RSS源，支持增删改查历史信息。 

- 当我们订阅的RSS源更新时，Electron 应用即可通过系统通知发出提醒，我们点击提醒弹窗即可跳转到对应网页。

- macOS版可以通过Reply直接为RSS更新信息设置标识; Windows版和macOS版都可以通过主面板为RSS信息设置标识。


## 初始化项目

```
mkdir GaRssNotice
cd GaRssNotice
npm init -y
npm install yarn -g
yarn add electron
```

