<div align="center">

# FlyPPTTimer

**专为演讲、答辩、教学与会议现场打造的 Windows PPT / PDF 放映计时与会场播控工具**

[![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011%20(x64)-0078D6?style=flat-square&logo=windows)](https://github.com/Hona-Cao/FlyPPTTimer/releases/latest)
[![Release](https://img.shields.io/github/v/release/Hona-Cao/FlyPPTTimer?style=flat-square&label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC)](https://github.com/Hona-Cao/FlyPPTTimer/releases/latest)
[![Afdian](https://img.shields.io/badge/%E7%88%B1%E5%8F%91%E7%94%B5-%E8%B4%AD%E4%B9%B0%E9%AB%98%E7%BA%A7%E7%89%88-946CE6?style=flat-square)](https://afdian.com/a/caohunan)
[![Stars](https://img.shields.io/github/stars/Hona-Cao/FlyPPTTimer?style=flat-square)](https://github.com/Hona-Cao/FlyPPTTimer/stargazers)

[下载最新版](#下载与安装) · [爱发电购买高级版](https://afdian.com/a/caohunan) · [使用教程](docs/USER_GUIDE.zh-CN.md) · [官方网站](https://flyppttimer.cn/) · [English](README.md)

</div>

---

打开 PowerPoint、WPS 演示或全屏 PDF 开始放映时自动计时，支持刘海屏外观、页码范围计时、多屏显示、手机远程遥控与会场背景/讲者播控，让演讲控时和现场衔接更省心。

<p align="center">
  <img src="docs/media/readme/v1.20.2/hero-notch-slideshow.jpg" alt="FlyPPTTimer 刘海屏计时器在 PPT 放映中的实际效果" width="100%">
</p>

## 16 分钟快速上手视频

<p align="center">
  <a href="https://www.bilibili.com/video/BV1jzyszfEAa/" target="_blank">
    <img src="docs/media/readme/quick-start-video-BV1jzyszfEAa.jpg" alt="16 分钟快速了解 FlyPPTTimer 视频教程" width="760">
  </a>
</p>

<p align="center">
  <a href="https://www.bilibili.com/video/BV1jzyszfEAa/"><strong>▶ 在哔哩哔哩观看：16 分钟快速了解 FlyPPTTimer</strong></a>
</p>

## 下载与安装

[v1.20.5 更新说明](docs/RELEASE_NOTES_v1.20.5.zh-CN.md)

- **GitHub 下载**：[Releases 最新版](https://github.com/Hona-Cao/FlyPPTTimer/releases/latest)（更新日志见 [全部版本](https://github.com/Hona-Cao/FlyPPTTimer/releases)）
- **Gitee 国内镜像**：[Gitee Releases](https://gitee.com/hona-cao/fly-ppttimer/releases)
- **官方网站**：[flyppttimer.cn](https://flyppttimer.cn/)

| 版本类型 | 适用场景 | 说明 |
| --- | --- | --- |
| **便携版**（`portable-win-x64.zip`） | 会议 U 盘、临时演讲电脑、免管理员权限 | 解压后双击 `FlyPPTTimer.exe`，配置保存在程序目录中 |
| **安装版**（`setup-win-x64.zip`） | 个人常用电脑、固定会议室/讲台电脑 | 带安装向导，支持开始菜单快捷方式与开机自启 |

> 系统要求：Windows 10 / 11（64 位）。

## 核心功能

### 1. 自动放映计时与页码范围计时

- **放映联动**：支持 Microsoft PowerPoint、WPS 演示与全屏 PDF，进入放映自动开始，退出放映自动停止或重置；支持设置防误退缓冲时间与黑名单（指定文稿不触发计时）。
- **多种计时模式**：支持倒计时、正计时与无限计时；支持按文稿名称单独设定时长。
- **页码范围计时**：同一份 PPT 或 PDF 内可按页码区间分段计时（如不同汇报人合并在同一份文稿中），切入指定页码自动开始或重置计时。
- **多阶段提醒**：支持声音、闪烁与颜色变化提醒，以及简单模式 / 自定义多节点提醒规则。

| 时长设置与页码范围计时 | 放映联动与提醒设置 |
| :---: | :---: |
| <img src="docs/media/readme/v1.20.2/timer-page-range.png" alt="时长设置与页码范围计时" width="440"> | <img src="docs/media/readme/v1.20.2/reminders-behavior.png" alt="放映联动与提醒设置" width="440"> |

### 2. 多屏外观、刘海屏与快捷操作

- **丰富外观**：内置多种配色主题、字体字号与窗口布局，支持贴边**刘海屏**样式与单行精简显示，不遮挡幻灯片正文。
- **多屏独立显示**：演讲台主屏与观众大屏分别显示，支持开启独立计时大屏、逐页显示控制与多显示器记忆位置。
- **快捷键与触控白板优化**：支持全局快捷键（开始/暂停、重置、加减时间、显隐窗口）、悬浮窗单击/双击自定义交互，以及开机自启。

| 外观、主题与刘海屏设置 | 快捷键、窗口操作与开机自启 |
| :---: | :---: |
| <img src="docs/media/readme/v1.20.2/appearance-display.png" alt="外观与显示设置" width="440"> | <img src="docs/media/readme/v1.20.2/hotkeys-startup.png" alt="快捷键与窗口设置" width="440"> |

### 3. 手机远程遥控与浏览器大屏（高级版）

- **扫码即控**：局域网内用手机、平板或另一台电脑的浏览器扫码即可连接，无需安装任何客户端。
- **宽屏三列工作台**：在 iPad 或电脑浏览器中自动展开为「计时控制 + 演示文稿 + 会场播控」三列同屏布局，适合导播台与场控人员使用。
- **浏览器大屏与无线传文件**：支持将全屏计时画面投放到任意浏览器设备（如讲台前返显平板），也支持局域网扫码上传 PPT / PDF 到现场电脑并远程切换。

<p align="center">
  <img src="docs/media/readme/v1.20.2/remote-widescreen.png" alt="宽屏浏览器三列远程遥控工作台" width="92%">
</p>

<p align="center">
  <img src="docs/media/readme/v1.20.2/remote-control-window.png" alt="桌面端远程控制与投影模式快捷切换" width="560">
</p>

### 4. 会场播控：会议背景、暖场视频与讲者切换（高级版）

- **会议背景与暖场**：在空闲或两场汇报间隙，自动在观众大屏显示会议主视觉图片、PDF 页面或暖场视频，告别尴尬的电脑桌面与切换画面。
- **讲者衔接**：为每位讲者配置照片介绍与关联 PPT / PDF，一键切换下一位讲者并平滑转场，同时保留原窗口焦点。

| 会议背景与观众屏预览 | 讲者设置与关联文稿 |
| :---: | :---: |
| <img src="docs/media/readme/v1.20.2/venue-backgrounds.png" alt="会议背景设置" width="440"> | <img src="docs/media/readme/v1.20.2/speakers-settings.png" alt="讲者设置" width="440"> |

### 5. 情景模式与演示复盘

- **情景模式**：将不同场景（如学术会议、毕业答辩、课堂教学）的时长、外观、提醒与会场配置保存为独立预设，一键切换。
- **演示复盘**：自动记录每场放映与每一页的停留时长，支持导出复盘报告，方便赛前排练和会后整理。

<p align="center">
  <img src="docs/media/readme/v1.20.2/scenarios.png" alt="情景模式预设" width="480">
</p>

## 免费版与高级版

基础演讲计时功能**永久免费**，满足绝大多数个人演讲、答辩与课堂使用；高级版面向会议场控、大型活动与远程遥控需求，内置 **7 天完整功能试用**。

| 功能 | 免费版 | 高级版 |
| --- | :---: | :---: |
| PPT / WPS / PDF 自动放映计时 | ✅ | ✅ |
| 单文稿时长规则与页码范围计时 | ✅ | ✅ |
| 倒计时 / 正计时 / 无限计时与多阶段提醒 | ✅ | ✅ |
| 外观主题、刘海屏样式、多屏显示与快捷操作 | ✅ | ✅ |
| 情景模式与演示复盘 | ✅ | ✅ |
| 手机 / 平板浏览器远程遥控与无线传文件 | — | ✅ |
| 浏览器全屏计时大屏（返显屏） | — | ✅ |
| 会议背景、暖场视频与讲者一键切换 | — | ✅ |
| 投影模式快捷切换与远程播控工作台 | — | ✅ |

### 获取高级版

前往 **[爱发电 · FlyPPTTimer 主页](https://afdian.com/a/caohunan)** 即可直接购买：

- **3 个月**：¥5
- **1 年**：¥10
- **永久授权**：¥20

> **自动激活说明**：在软件内点击「立即购买」跳转至爱发电完成付款后，**2–3 秒内自动激活**，无需手动等待发货；支持随时在软件内**自助取消激活**，方便更换电脑或转移设备。老版本手动激活码同样继续支持。

## 常见问题

**为什么点击下载或首次运行时 Windows Defender 会提示？**  
软件为个人独立开发，未购买商业代码签名证书，部分安全软件或 SmartScreen 可能会出现未知发布者提示。请务必仅从本仓库 [GitHub Releases](https://github.com/Hona-Cao/FlyPPTTimer/releases/latest)、[Gitee Releases](https://gitee.com/hona-cao/fly-ppttimer/releases) 或官网下载。

**支持哪些演示软件？**  
支持 Microsoft PowerPoint、WPS 演示，以及常见浏览器/阅读器的全屏 PDF 放映。

**手机远程控制需要联网吗？**  
不需要外网，只要电脑与手机/平板连接在同一个局域网（或手机热点）下即可使用。

**更多详细配置说明在哪里看？**  
请查看完整图文教程：[用户使用指南](docs/USER_GUIDE.zh-CN.md)。

## 反馈与交流

- **问题反馈 / 功能建议**：[GitHub Issues](https://github.com/Hona-Cao/FlyPPTTimer/issues)
- **作者邮箱**：`caohunan@foxmail.com`
- **QQ 反馈交流群**：`1019155045`
- **许可说明**：本仓库发布的文件与文档请见 [LICENSE](LICENSE) 与 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## Star History

<a href="https://star-history.com/#Hona-Cao/FlyPPTTimer&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Hona-Cao/FlyPPTTimer&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=Hona-Cao/FlyPPTTimer&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=Hona-Cao/FlyPPTTimer&type=Date" />
 </picture>
</a>
