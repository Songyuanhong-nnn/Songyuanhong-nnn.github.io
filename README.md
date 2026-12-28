# Songyuanhong-nnn · 个人主页

> 把每一天，过成自己的作品。

个人作品集与项目索引：**<https://songyuanhong-nnn.github.io/>**

## 项目一览

| 项目 | 简介 | 入口 |
|---|---|---|
| **矩阵化简器 MatrixReducer** 🆕 | 单文件离线矩阵工具：行最简形（RREF）、逐步演示、手写识别（分数 / 复数）、练习模式与在线训练；Android APK + 网页版 | [项目主页 · 8 语言教程](https://songyuanhong-nnn.github.io/MatrixReducer/) · [在线使用](https://songyuanhong-nnn.github.io/MatrixReducer/app/matrix-reducer.html) · [Releases](https://github.com/Songyuanhong-nnn/MatrixReducer/releases/latest) |
| **朝夕 Zhaoxi** | 离线优先的日程 / 习惯 / 专注 App（Android · Web PWA · Windows） | [产品官网](https://songyuanhong-nnn.github.io/zhaoxi/) · [网页版](https://songyuanhong-nnn.github.io/zhaoxi/webapp/) · [下载](https://github.com/Songyuanhong-nnn/zhaoxi/releases/latest) |
| **BatteryLink** | 跨设备电量、拓扑与远程控制（Android · BLE + LAN） | [子站](https://songyuanhong-nnn.github.io/HuiYE/batterylink/) · [Releases](https://github.com/Songyuanhong-nnn/BatteryLink/releases/latest) |
| **Gilbert Obfuscator** | 单文件图片混淆 / 解混淆工具，网页内直接运行 | [在线子站](https://songyuanhong-nnn.github.io/gilbert-obfuscator/) · [仓库](https://github.com/Songyuanhong-nnn/Gilbert-Obfuscator) |
| **辉晔生物 HUIYE BIOTECH**（子项目） | RPA-CRISPR 掌上呼吸道健康方案展示页 | [子项目页](https://songyuanhong-nnn.github.io/huiye/) |
| **Minecraft 作品集** | 独立开发、地图与插件 | [作品集](https://songyuanhong-nnn.github.io/index2.html) |

> 说明：**辉晔生物只是子项目**，相关页面收纳在子项目站 <https://songyuanhong-nnn.github.io/HuiYE/>；主站以作品集与项目索引为主。

## 矩阵化简器 MatrixReducer · v1.7.0

可自定义矩阵行数 / 增广列、手动行变换或高斯–约当自动化简的单文件矩阵工具：先出答案再从第一步动态回放，每一步可来回切换、可回退到任意一步，全链路可溯源。

- **在线体验（8 国语言教程）**：<https://songyuanhong-nnn.github.io/MatrixReducer/>
- **网页版直接打开**：<https://songyuanhong-nnn.github.io/MatrixReducer/app/matrix-reducer.html>
- **Android APK · 离线 HTML**：<https://github.com/Songyuanhong-nnn/MatrixReducer/releases/latest>
- **源码**：<https://github.com/Songyuanhong-nnn/MatrixReducer>

| 能力 | 说明 |
|---|---|
| 精确数域 | 有理数精确运算，支持分数、负数、小数与复数（`2+3i`、`1/2+3/4i`） |
| 自动化简 | 高斯–约当消元，主元与被消行高亮，逐步演示 |
| 手写识别 | 离线 15 类字符模型，支持多位数、小数、分数、复数与分段续写 |
| 在线训练 | 写自己的字符并标注，交叉熵 + 错分惩罚 + 遗忘惩罚微调模型 |
| 练习模式 | 随机出题、计时、按步数给 S/A/B/C 评级 |

---

## 朝夕 Zhaoxi · v2.11.0

**语言 / Languages：** 简体中文 · [English](#english) · [日本語](https://songyuanhong-nnn.github.io/zhaoxi/tutorials.html#lang-ja) · [한국어](https://songyuanhong-nnn.github.io/zhaoxi/tutorials.html#lang-ko) · [Español](https://songyuanhong-nnn.github.io/zhaoxi/tutorials.html#lang-es) · [Français](https://songyuanhong-nnn.github.io/zhaoxi/tutorials.html#lang-fr) · [Deutsch](https://songyuanhong-nnn.github.io/zhaoxi/tutorials.html#lang-de) · [Русский](https://songyuanhong-nnn.github.io/zhaoxi/tutorials.html#lang-ru)

![朝夕 Zhaoxi](https://songyuanhong-nnn.github.io/zhaoxi/assets/img/cover-16x9.jpg)

> 给重要的事一个位置，给坚持的事一个日历。

## 这是什么

**朝夕 Zhaoxi** 是一款本地优先（离线可用）的日程与专注 App：把一句话倒进去，规则引擎自动拆成作业 / 考试 / 会议 / 任务；日历和课表自己排期；像素小镇、小朝、日记本和 4×4 习惯日历把每天的自律变得具体。Android 原生 + 跨端网页（iPhone / Android / Windows / macOS / Linux），中文 / English 全界面，不注册也能用。

- **一句话拆解**：按「时间节点 + 事件」分段，一个时间点可以挂多个任务；口水词、量词自动过滤。
- **日历与课表**：自适应月历、周概览跟手滑动切周、智能排期自动避让；可粘贴课表，拍照识别准考证。
- **像素小镇 · 专注**：木工坊 / 陶窑 / 织造坊 / 巧工阁 / 星象台；食堂吃饭、后厨帮厨、钓鱼、套圈、集市与做饭；8 位居民按真实时钟生活，可对话、送礼、邀约同行。
- **小朝、日记本、桌面组件**：小朝养成 5 阶段；每天一页日记自动带统计；4×4 习惯日历组件直接钉在桌面。
- **内置每日英语新闻**：CET-4/6 短文，点词查中文释义，滑到文末并查过词自动打卡 +5 工分。
- **可选 AI 与 MCP**：可接入自己的 OpenAI 兼容模型；手机 AI 助手（小爱同学等支持 MCP 的 Agent）填上服务地址即可读写日程。
- **网页云端版**：邮箱 + 密码注册 / 登录、邮箱验证码找回密码；累计工分榜与使用时长榜（只显示昵称）；数据行级隔离保护。
- **本地优先**：数据默认只存本机；AI 配置、OCR、专注、组件对所有人开放，无广告、无内购。

当前版本：**v2.11.0**（Android 8.0+ · 跨端网页 / PWA · Windows 桌面版 · iOS 源码工程）

## 怎么下载

按你的设备选一行，照做即可；装好不需要注册账号，离线也能用。

### Android

1. 下载 APK：[`zhaoxi-v2.11.0.apk`](https://github.com/Songyuanhong-nnn/zhaoxi/releases/download/v2.11.0/zhaoxi-v2.11.0.apk)（约 17.3 MB，versionCode 285）或 [官方站点直链](https://songyuanhong-nnn.github.io/zhaoxi/assets/zhaoxi-v2.11.0.apk)
2. 点开安装包，允许「安装未知应用」，一路下一步；覆盖安装会保留已有数据
3. 也可以到 [Releases 最新版](https://github.com/Songyuanhong-nnn/zhaoxi/releases/latest) 下载，应用内会自动检查更新

### iPhone / iPad

1. 用 **Safari** 打开 [跨端网页版](https://songyuanhong-nnn.github.io/zhaoxi/webapp/)
2. 点底部分享按钮 → 「添加到主屏幕」
3. 桌面出现「朝夕」图标，离线可用，数据存在本机（这是 iPhone 上可直接使用的正式形态）

### Windows

1. 到 [Releases 最新版](https://github.com/Songyuanhong-nnn/zhaoxi/releases/latest) 下载 `zhaoxi-pc-v2.11.0.exe`（约 9.3 MB）
2. 双击运行，会用 Edge / Chrome 的应用窗口打开，数据存在本机

### 网页版 / 跨端包 / iOS 源码

- 任意浏览器直接打开：[在线网页版](https://songyuanhong-nnn.github.io/zhaoxi/webapp/)（账号与排行榜只在[云服务地址](https://zhaoxi-rank.app.workbuddy.host/)登录）
- 自托管：下载 [`Zhaoxi-Web-v2.11.0.zip`](https://github.com/Songyuanhong-nnn/zhaoxi/releases/download/v2.11.0/Zhaoxi-Web-v2.11.0.zip)，解压后用任意静态服务器打开
- 原生 iOS 壳：下载 [`zhaoxi-ios-v2.11.0-source.zip`](https://github.com/Songyuanhong-nnn/zhaoxi/releases/download/v2.11.0/zhaoxi-ios-v2.11.0-source.zip)，用 Xcode 打开并填自己的开发团队后签名安装

更多截图、教程和验证说明：[产品官网](https://songyuanhong-nnn.github.io/zhaoxi/) · [八国语言图文教程](https://songyuanhong-nnn.github.io/zhaoxi/tutorials.html) · [自动识别设备的安装向导](https://songyuanhong-nnn.github.io/zhaoxi/install.html)
## 这个主页还有什么

- [矩阵化简器 MatrixReducer](https://songyuanhong-nnn.github.io/MatrixReducer/)：离线矩阵工具 · 8 语言教程 · Android APK + 网页版
- [产品官网 · 朝夕](https://songyuanhong-nnn.github.io/zhaoxi/)：功能、界面、下载与验证
- [子项目站 HuiYE](https://songyuanhong-nnn.github.io/HuiYE/)：收纳子项目页面
  - 子项目：[辉晔生物](https://songyuanhong-nnn.github.io/huiye/) · [BatteryLink](https://songyuanhong-nnn.github.io/HuiYE/batterylink/) · [Gilbert Obfuscator](https://songyuanhong-nnn.github.io/gilbert-obfuscator/)
- [Minecraft 作品集](https://songyuanhong-nnn.github.io/index2.html)
- 更多仓库：[github.com/Songyuanhong-nnn](https://github.com/Songyuanhong-nnn)
- 主页源码就在本仓库：`index.html` 是上面的主页，纯静态、无追踪脚本；英文/数字用 Times New Roman，中文用微软雅黑

---

## English

**Zhaoxi** is an offline-first planner and focus app: one sentence becomes homework, exams, meetings and tasks; a calendar and timetable that schedule themselves; a pixel town, a virtual pet, a diary and a 4×4 habit widget. Native Android plus a cross-platform web app (iPhone / Android / Windows / macOS / Linux), Chinese / English UI, usable without an account.

### How to install

- **Android**: download [`zhaoxi-v2.11.0.apk`](https://github.com/Songyuanhong-nnn/zhaoxi/releases/download/v2.11.0/zhaoxi-v2.11.0.apk) (~17.3 MB, Android 8.0+), open it and allow "install unknown apps".
- **iPhone / iPad**: open the [web app](https://songyuanhong-nnn.github.io/zhaoxi/webapp/) in Safari → Share → "Add to Home Screen". It works offline and keeps data on device.
- **Windows**: download `zhaoxi-pc-v2.11.0.exe` from [Releases](https://github.com/Songyuanhong-nnn/zhaoxi/releases/latest) and double-click it.
- **Any OS / web**: use the [online web app](https://songyuanhong-nnn.github.io/zhaoxi/webapp/) directly, or self-host [`Zhaoxi-Web-v2.11.0.zip`](https://github.com/Songyuanhong-nnn/zhaoxi/releases/download/v2.11.0/Zhaoxi-Web-v2.11.0.zip).
- **iOS native shell**: download [`zhaoxi-ios-v2.11.0-source.zip`](https://github.com/Songyuanhong-nnn/zhaoxi/releases/download/v2.11.0/zhaoxi-ios-v2.11.0-source.zip) and sign it in Xcode with your own team.

Product site: <https://songyuanhong-nnn.github.io/zhaoxi/> · Tutorials in 8 languages: <https://songyuanhong-nnn.github.io/zhaoxi/tutorials.html>

---

Also see: [MatrixReducer live demo](https://songyuanhong-nnn.github.io/MatrixReducer/) · [HuiYE sub-project site](https://songyuanhong-nnn.github.io/HuiYE/)
