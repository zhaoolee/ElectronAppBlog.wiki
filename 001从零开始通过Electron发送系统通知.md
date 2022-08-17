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


## 初始化项目GaRssNotice

我们将项目命名为 GaRssNotice (zhaoolee 做过一个garss的在线rss抓取项目，这节我们来做garss的本地版，支持发送系统通知，所以命名为 GaRssNotice)

```
mkdir GaRssNotice
cd GaRssNotice
npm init -y
```

为了提升依赖包安装速度，我这里使用 yarn 来代替 npm 进行依赖包安装；

```
npm install yarn -g
yarn add electron
```

![安装完成](https://user-images.githubusercontent.com/15868458/185045790-3e413001-1e2b-44c1-b7ea-0fdd5641d07b.png)


由于中国大陆的网络环境不好，如果`yarn add` 无法安装成功，可以使用淘宝源（淘宝镜像源的版本可能会老一些，为了获取最新的软件源，建议整个科学上网小工具，[科学上网工具可以签到白嫖流量](https://www.v2fy.com/p/109-glados-2021-06-09/) ）

- 为yarn设置淘宝镜像源

```
# 查看当前yarn的软件源 (https://registry.yarnpkg.com)
yarn config get registry

# 为yarn设置淘宝源（身处大陆内地且无法科学上网者特供）
yarn config set registry https://registry.npm.taobao.org

# 为yarn设置官方源
yarn config set registry https://registry.yarnpkg.com
```

- npm设置淘宝镜像源的方法和yarn类似

```
# 查看当前npm的软件源 (官方镜像源为 https://registry.npmjs.org)
npm config get registry

# 为npm设置淘宝源（身处大陆内地且无法科学上网者特供）
npm config set registry https://registry.npm.taobao.org

# 为npm设置官方源（推荐默认）
npm config set registry https://registry.npmjs.org
```

