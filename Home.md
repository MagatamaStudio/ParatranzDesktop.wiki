# Paratranz Desktop

paratranz.cn（汉化协作平台）的 Windows 桌面客户端，另有 Android 版。界面就是站点本身，翻译工作台的全部功能原样可用；在此之上加了站点没有的东西。

下载：[Releases](https://github.com/MagatamaStudio/ParatranzDesktop/releases/latest) — 桌面端有便携版和安装版，Android 是 APK（0.2.0 起提供）。

## 它多出来什么

- 屏蔽项目和用户：从列表、搜索、成员、讨论、私信、动态里去掉，被屏蔽项目的接口请求根本不发出去
- 插件：把 .user.js / .css 丢进一个文件夹就生效，认 Tampermonkey 的头部注释
- 提醒：新私信与站内消息弹系统通知，任务栏也给痕迹
- 多账号：每个账号一个独立登录状态的窗口，可以同时开
- 托盘常驻与全局快捷键
- Android 版：同一份屏蔽引擎的 WebView 壳，名单和设置与桌面端导出文件通用

## 文档

- [[使用指南]] — 装完先看这个：登录、顶栏、屏蔽、托盘、快捷键
- [[Android 版]] — 装 APK、手机上的入口与差异、通知收不到怎么办
- [[屏蔽规则详解]] — 什么东西会被整条去掉，什么只脱名，为什么译文一条都不会少
- [[插件编写]] — 头部注释支持哪些字段，脚本运行在什么时机
- [[常见问题]] — SmartScreen、找不到托盘图标、关窗后怎么再打开、Android 装不上 / 收不到提醒、npm install 之后没有可执行文件
- [[架构与自检]] — 给改代码的人：注入怎么发生、两份实现怎么防止跑偏、怎么跑 23 步真机自检

源码与实现说明见 [仓库 README](https://github.com/MagatamaStudio/ParatranzDesktop)。
