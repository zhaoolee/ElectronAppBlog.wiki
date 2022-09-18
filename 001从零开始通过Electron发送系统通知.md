---
title: 001从零开始通过Electron发送系统通知

tags:

- Electron

- 系统通知

categories:

- ElectronAppBlog

- Electron应用博客连载
---


## 🌈 本节我们实现一个Electron 提醒RSS更新的应用 

- 我们可以订阅RSS源，支持自定义设置爬取的间隔时间。

- 主面板支持增删改查多条RSS源，支持增删改查历史信息。 

- 当我们订阅的RSS源更新时，Electron 应用即可通过系统通知发出提醒，我们点击提醒弹窗即可跳转到对应网页。

- macOS版可以通过Reply直接为RSS更新信息设置标识; Windows版和macOS版都可以通过主面板为RSS信息设置标识。

## 📜 前期准备

- 安装Node.js，Node.js下载页面 https://nodejs.org/en/download/ , 我所使用的Node.js版本为 v16.13.0, Node.js安装完成后，在终端运行`node -v` 可查看版本号；
- 可以稳定查看Github图片的网络环境，测试地址 https://user-images.githubusercontent.com/15868458/190891812-902ea1f7-60cf-4332-b932-963ea4bdf125.gif 
- 安装VSCode 下载地址 https://code.visualstudio.com/download

## 💡 初始化项目

我们将项目命名为 garss (zhaoolee 做过一个名为garss的在线rss抓取项目，这节我们来做garss的桌面端，桌面端系统通知)，为了便于区分, 项目文件夹名为 garss-desktop，后续打包App，App名称可自定义。

```
mkdir garss-desktop
cd garss-desktop
npm init -y
# 为了提升依赖包安装速度，我这里使用 yarn 来代替 npm 进行依赖包安装；
npm install yarn -g
yarn add electron
```

运行以上命令，进行项目初始化

![初始化项目](https://user-images.githubusercontent.com/15868458/190844987-46574c48-d330-4b5a-bcab-07ce68249602.gif)

使用VSCode查看项目根目录package.json，可以看到Electron版本信息

<img width="1186" alt="image" src="https://user-images.githubusercontent.com/15868458/190844462-2ce9d811-4ade-498d-90f9-85d6abc8079c.png">

企业开发者可能会用到的小技巧: 这里的Electron 版本号 `^20.1.4` 开头有个 `^` , 这个代表自动升级小版本, 通俗理解就是, 目前的大版本号是 20, Electron未来发布的, 20开头的版本, 每次重装Electron 包，都会自动升级， 如果你是为企业开发Electron应用, 对Electron 的稳定性高，或者接入了指定Electron版本的第三方服务（比如声网Agora），可以把`^`符号直接删掉, 这样就锁定了Electron版本。如果需要升级使用新特性, 再手动改package.json中的Electron版本号。

## 🎯 初始化项目出现问题的解决方案

由于中国大陆的网络环境不好，如果`yarn add` 无法安装成功，可以使用淘宝源（淘宝镜像源的版本可能会老一些，为了获取最新的软件源，建议整个科学上网小工具，[签到白嫖科学上网工具流量Chrome扩展工具推荐](https://www.v2fy.com/p/109-glados-2021-06-09/) ）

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

## 🔨 开始开发

- 在项目根目录创建index.html , 写入以下内容(写什么内容都行, 符合html规范即可)

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GaRSS</title>
</head>
<body>
    <div id="root">
        <h1>GaRSS</h1>
        <p>实时获取RSS更新推送</p>
    </div>
</body>
</html>
```

- 在项目根目录创建main.js ,完成创建窗口的逻辑

```Node.js
const { app, BrowserWindow, Notification } = require('electron');
const path = require('path');

// 创建主程序窗口
const createWindow = () => {
    const win = new BrowserWindow({
      width: 800,
      height: 600
    })
    // 加载index.html文件
    win.loadFile(path.join(__dirname, 'index.html'))
}

function main () {
    // 当app准备好时，创建窗口
    app.whenReady().then(()=>{createWindow();})
}

main();
```

- 修改package.json, 设置项目启动脚本, 配置入口文件

```
{
  "name": "garss-desktop",
  "version": "1.0.0",
  "description": "",
  "main": "main.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "dev": "electron ./main.js"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "dependencies": {
    "electron": "^20.1.4"
  }
}
```

我们在scripts中新增了`"dev": "electron ./main.js"` 用于启动项目; 重新配置main字段为 `main.js`, 声明了项目入口文件；

### 🤔 为`main`字段配置入口文件`main.js`有什么用？

- 其一：代码是写给人看的，配置入口文件，可以让开发者能快速找到项目入口

- 其二：配置入口文件后，我们可以将dev对应的`"electron ./main.js"` 替换为 `"electron ."` 

## 🚀 启动项目

在终端中进入项目根目录，运行 npm run dev , 即可顺利启动项目

![从终端启动项目](https://user-images.githubusercontent.com/15868458/190849071-1e47e91f-e980-4648-aac6-1918a8d0d355.gif)

## 🔮 界面开发: 接入Webpack, React 等完善开发工作流

Electron 的界面是基于web网页的, 为了便于后续维护, 我们采用2022年流行的React进行开发, 为了便于开发，我们需要安装Webpack及相关插件完善前端开发工作流。


```
# 安装Webpack 及相关插件
yarn add webpack webpack-cli html-webpack-plugin webpack-dev-server --dev

# 安装Babel (配置到Webpack 进行React代码转义)
yarn add babel-loader @babel/core @babel/preset-react --dev

# 安装React
yarn add react react-dom

# concurrently 用于并行执行「前端Web热更新工作流」与「Electron进程」
yarn add concurrently --dev
```
- 创建React目录

```
# 在根目录新建src文件夹，在src 文件夹内新建web文件夹, 存放React文件
mkdir -p ./src/web
# 在web文件夹下新建index.jsx 作为React入口
touch ./src/web/index.jsx
```

在index.jsx中写入测试内容

```
import React from 'react';
import ReactDOM from 'react-dom';


const App = () => {
    return (
        <div>
        <h1>GaRSS App</h1>
        {[
            {title: "阮一峰的网络日志", url: "http://www.ruanyifeng.com/blog/atom.xml"},
            {title: "方圆小站", url: "https://fangyuanxiaozhan.com/feed/"}
        ].map((atom)=> <p key={atom.url}>
            <a href={atom.url}>{atom.title} | {atom.url}</a>
        </p>)}
        </div>
    );
}

ReactDOM.render(<App />, document.getElementById('root'));
```
这里是标准的React 入口文件, 在App组件中, 展示了 「阮一峰的网络日志」和 「方圆小站」的 RSS订阅地址；

最后一行`ReactDOM.render(<App />, document.getElementById('root'));`，将App组件注入到index.html 内id为**root**的DOM中

但React代码，不能直接运行在浏览器中，我们需要使用Babel进行转义

- 在根目录新建Babel配置文件 `.babelrc`
```
touch .babelrc
```
在 .babelrc 中写入以下内容
```
{
  "presets": ["@babel/preset-react"]
}
```
Babel功能非常丰富，我们目前只用到React转义，所以一行配置就够用了，但Babel无法仅凭一个配置文件，就能编译React 代码，我们还需要将Babel配置到现象级打包工具Webpack中，Webpack就像是无限手套，Babel就像是灵魂宝石，以上比喻并不严谨，无限手套能镶嵌的宝石数量是有上限的，Webpack可以无上限地接入大量插件。

### 🍭 闲话Webpack (没兴趣可以跳过) 
Webpack虽然常被称作打包工具，但能力不仅限于「打包」，Webpack可以在开发阶段提供热更新服务，让我们无需刷新页面，即可查看新代码的页面效果。
Webpack的理念有点像微信，追求大而全，webpack配置的复杂程度，被中外广大程序员老哥们诟病，有痛点就有解决方案，后面出现了各类配置简化的打包工具，如rollup ，vite ，从实用主义的角度出发，当前阶段，Webpack依然是首选，因为它运行稳定，功能丰富，即使遇到难搞的配置，也可以在技术社区找到解决方案。

- 在根目录创建Webpack web开发配置文件 `web.dev.webpack.config.js`, 写入以下内容

Webpack 官方的配置文件名为 webpack.config.js, 但为了区分「开发环境 dev」与「生产环境 prod」的配置，我们一般会使用一目了然的的文件名，比如web.dev.webpack.config.js  就代表用于 「web」.「开发环境」.「webpack配置文件」

```
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');

module.exports = {
    mode: "development",
    entry: path.join(__dirname, 'src', 'web', 'index.jsx'),
    output: {
        path: path.join(__dirname, 'src', 'web-dist')
    },
    plugins: [
        new HtmlWebpackPlugin({
          template: path.join(__dirname, 'index.html'),
        })
    ],
    module: {
        rules: [
            {
                test: /\.jsx$/,
                exclude: /node_modules/,
                use: {
                    loader: 'babel-loader',
                    options: {
                        presets: ['@babel/preset-react']
                    }
                }
            }
        ]
    },
    devServer: {
        static: {
            directory: path.join(__dirname, 'src', 'web-dist'),
        },
        port: 6800,
        hot: true,
        allowedHosts: 'all',
    }
};
```
`web.dev.webpack.config.js`通过`devServer`配置了支持热更新的开发服务器，并通过rules配置，设置以`.jsx`结尾的React文件，都通过`@babel/preset-react` 进行编译运行。

- 更新main.js


```Node.js
const { app, BrowserWindow, Notification } = require('electron');
const path = require('path');

// 创建主程序窗口
const createWindow = () => {
    const win = new BrowserWindow({
      width: 800,
      height: 600
    })
    // 生产环境, 加载index.html文件
    // win.loadFile(path.join(__dirname, 'src', 'web-dist', 'index.html'))
    /*开发阶段
    使用webpack-dev-server热更新, 提升开发效率, 
    这里延迟1秒，是为了等待webpack-dev-server启动
    */
    setTimeout(()=>{
        win.loadURL('http://localhost:6800');
    }, 1000);
}

function main () {
    // 当app准备好时，创建窗口
    app.whenReady().then(()=>{createWindow();})
}

main();
```

以上更新，主要是将主界面「加载本地文件」改为「加载URL内容」，可以非常方便地进行web界面开发，后面进入打包流程的时候，我会进行环境变量配置，完善代码。
延迟1000毫秒loadURL，是为了保证webpack热更新启动，当然这里的1000毫秒是我的经验值，如果你的Electron无法顺利显示内容， 而浏览器访问 http://localhost:6800 可以看到内容，可以将1000改为3000

- 修改package.json 中名为 `dev` 的script

```
"dev": "concurrently 'electron ./main.js' 'webpack serve --config web.dev.webpack.config.js' "
```

我们可以通过npm run dev查看React运行的效果，以及web热更新是否运行正常

![检测React运行状态以及热更新](https://user-images.githubusercontent.com/15868458/190891812-902ea1f7-60cf-4332-b932-963ea4bdf125.gif)


这里使用了 concurrently 这个开发依赖包，作用是可以同时运行 `electron ./main.js` 和  `webpack serve --config web.dev.webpack.config.js` 一键启动「包含热更新的web开发服务」和「electron 主进程」，如果你不喜欢这种过于简化的启动方式，可以分别配置 `"dev-electron": "electron ./main.js"` 和 `"dev-web": "webpack serve --config web.dev.webpack.config.js"` ， 然后先后在命令行两个窗口运行 `dev-web` 和 `dev-electron` 即可。

当前的package.json为

```json
{
  "name": "garss-desktop",
  "version": "1.0.0",
  "description": "",
  "main": "main.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "dev": "concurrently 'electron ./main.js' 'webpack serve --config web.dev.webpack.config.js' "
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "dependencies": {
    "electron": "^20.1.4",
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
  },
  "devDependencies": {
    "@babel/core": "^7.19.1",
    "@babel/preset-react": "^7.18.6",
    "babel-loader": "^8.2.5",
    "concurrently": "^7.4.0",
    "html-webpack-plugin": "^5.5.0",
    "webpack": "^5.74.0",
    "webpack-cli": "^4.10.0",
    "webpack-dev-server": "^4.11.0"
  }
}
```



## 🔫 做一个Notification弹窗测试

我们在点击「阮一峰的网络日志」或「方圆小站」旁边的「获取最新内容」，可以触发main.js的爬虫程序，爬虫获取rss内容成功后，会触发Notification弹窗提醒，弹窗会展示最新的文章「标题」以及「所属的博客」。这个爬虫功能，后面可以做成定时任务，这样，我们就可以近乎实时地收到支持RSS网站更新文章的信息了。

在src文件夹中，新建desktop文件夹，用于存放electron相关逻辑文件，然后在desktop文件夹中新建 notification.js ，用于存放发起Notification的逻辑，我们只需在main.js中引入notification.js，即可运行notification.js 内部的逻辑，这样的好处在于，可以减少单个文件的代码量，也便于后续排错。

## 📲 从Electron主进程中获取数据

main.js 运行 Electron 主进程，主进程可以运行爬虫程序，直接从互联网获取数据


（未完待续，进度40%）

