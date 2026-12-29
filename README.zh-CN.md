<div align="center">

# FlyPPTTimer

**Windows 演讲计时与会场播控**

<a href="https://github.com/Hona-Cao/FlyPPTTimer/releases/latest"><img alt="Windows 10 / 11 x64" src="https://img.shields.io/badge/Windows-10%20%7C%2011%20%28x64%29-0078D6?style=flat-square"></a>
<a href="https://github.com/Hona-Cao/FlyPPTTimer/releases/latest"><img alt="最新版本" src="https://img.shields.io/github/v/release/Hona-Cao/FlyPPTTimer?style=flat-square&label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC"></a>
<a href="https://flyppttimer.cn/"><img alt="官方网站" src="https://img.shields.io/badge/%E5%AE%98%E7%BD%91-flyppttimer.cn-087F78?style=flat-square"></a>
<a href="https://afdian.com/a/caohunan"><img alt="爱发电" src="https://img.shields.io/badge/%E7%88%B1%E5%8F%91%E7%94%B5-FlyPPTTimer-946CE6?style=flat-square"></a>
<a href="https://github.com/Hona-Cao/FlyPPTTimer/stargazers"><img alt="GitHub Stars" src="https://img.shields.io/github/stars/Hona-Cao/FlyPPTTimer?style=flat-square&label=Stars"></a>

[**下载最新版**](https://github.com/Hona-Cao/FlyPPTTimer/releases/latest) · [Microsoft Store](https://apps.microsoft.com/detail/9P57R5FH5JNC) · [官网](https://flyppttimer.cn/)<br>[使用教程](docs/USER_GUIDE.zh-CN.md) · [更新日志](CHANGELOG.md) · [English](README.md)

</div>

<p align="center">
  <a href="docs/media/showcase/zh-CN/01.webp"><img src="docs/media/showcase/zh-CN/01.webp" width="100%" alt="演讲现场的悬浮倒计时与手机遥控页"></a>
</p>

用 PowerPoint、WPS 演示或全屏 PDF 作报告时，讲者能看到剩余时间、当前页码和本页用时。坐在台下的主持人可以用手机翻页、调整时间，会务人员可以在电脑上管理文稿、监看演示桌面、切换会场画面。

## 第一次使用

1. **选择版本。** Windows 10 / 11 64 位电脑可从 [GitHub 下载最新版](https://github.com/Hona-Cao/FlyPPTTimer/releases/latest) 或使用 [国内镜像](https://gitee.com/hona-cao/fly-ppttimer/releases)。临时借用电脑选 Portable，解压后运行；固定讲台电脑选 Setup，解压后按向导安装。
2. **设好时间。** 例如答辩限时 8 分钟，在“时长设置”中填入 8 分钟，选择倒计时。想看已经讲了多久就用正计时，没有结束时间就用无限计时。
3. **试放一页。** 打开已安装的演示软件，进入放映。确认计时窗出现在预期的屏幕上，再试一次翻页和结束放映。

[观看 16 分钟入门视频](https://www.bilibili.com/video/BV1jzyszfEAa/) · [完整图文指南](docs/USER_GUIDE.zh-CN.md) · [历史版本](https://github.com/Hona-Cao/FlyPPTTimer/releases)

## 放映开始，计时器跟着走

在“放映联动”中设置放映开始时是否自动计时、退出时是否重置。误按 Esc 后还要接着讲，可以设置意外退出保护，留出重新进入放映的时间。若其他全屏软件干扰识别，可把相应程序加入禁用列表。

<p align="center">
  <a href="docs/media/showcase/zh-CN/02.webp"><img src="docs/media/showcase/zh-CN/02.webp" width="100%" alt="按文稿设置放映时长"></a>
</p>

## 选对模式，中途切出也不用重新计时

| 现场情况 | 计时模式 | 实际效果 |
| --- | --- | --- |
| 每人限时 8 分钟，轮流放映 | **自动** | 按放映联动设置启动和重置计时 |
| 讲到一半要演示软件或浏览网页 | **连续** | 离开放映仍继续计时，回到原稿接着讲，放映另一份文稿时重新计时 |
| 先介绍嘉宾，主持人发令后才计时 | **手动** | 由你按下开始、暂停、继续或停止，切换文稿不会自动起表 |

全局计时模式在电脑和遥控页之间同步。某位讲者有特殊安排时，在文稿列表中为该文件单独指定模式，其他文稿仍沿用各自的设置。

<p align="center">
  <a href="docs/media/showcase/zh-CN/03.webp"><img src="docs/media/showcase/zh-CN/03.webp" width="100%" alt="自动、连续与手动计时的适用场景"></a>
</p>

## 把提醒留到讲者需要的时候

例如报告共 15 分钟，在还剩 3 分钟时播放提示音，最后 30 秒让计时窗闪烁。可以分别设置各个提醒点、提示音或语音，遥控页的进度条会标出提醒位置。到时后是否继续计时、超时文字和背景用什么颜色，都可以提前设好。

<p align="center">
  <a href="docs/media/showcase/zh-CN/04.webp"><img src="docs/media/showcase/zh-CN/04.webp" width="100%" alt="设置闪烁和语音提醒"></a>
</p>

## 决定计时窗放在哪块屏幕

在扩展屏幕下，只勾选讲台屏幕，讲者就能看时间，观众屏幕仍显示完整文稿。需要全场一起看时间时，可以选择全部屏幕，也可以打开独立计时大屏。

- **避开正文**　选择窗口锚点和偏移，或用贴边的刘海屏样式。单行布局可以把时间、逐页用时和页码放在一起。
- **看清数字**　按投影环境调整字体、配色和透明度。电脑计时窗隐藏页码和逐页用时后，遥控页仍可查看识别到的页码和本页用时。
- **重复使用**　把课堂、答辩和会场的配置分别保存为情景模式。常用的计时操作也能绑定快捷键。

<p align="center">
  <a href="docs/media/showcase/zh-CN/05.webp"><img src="docs/media/showcase/zh-CN/05.webp" width="100%" alt="单行计时窗与外观设置"></a>
</p>

## 手机翻页，平板控场

电脑和控制设备接入同一可信局域网。打开电脑端的“远程控制”，启动服务，用手机扫描“手机遥控”二维码。平板或另一台电脑也可以用浏览器打开控制链接。

手机上左右滑动切换计时、演示和会场页面。可以从头或从当前页放映，上一页、下一页、跳转到指定页，临时黑屏或结束放映。讲者需要多一点时间时，可直接增加 30 秒或 1 分钟。

只需要给讲者看时间时，使用“浏览器大屏”的只读链接。控制链接和二维码请只交给工作人员。

<p align="center">
  <a href="docs/media/showcase/zh-CN/06.webp"><img src="docs/media/showcase/zh-CN/06.webp" width="100%" alt="手机端计时与翻页界面"></a>
</p>

## 在控台处理演示电脑上的弹窗

启用远程桌面后，可以把监看画面放进遥控工作区，也可以在新标签页全屏查看。选择要看的屏幕，按网络状况调整分辨率和帧率，或交给自动模式处理。

多台设备可以同时看画面。需要关闭弹窗、切换窗口或输入文字时，点击“发起控制”。同一时间只有一台设备能操作，当前操作者释放或断开后，其他人才能接手。电脑可用键鼠，手机和平板可用触控板手势。

<p align="center">
  <a href="docs/media/showcase/zh-CN/07.webp"><img src="docs/media/showcase/zh-CN/07.webp" width="100%" alt="浏览器内监看演示电脑并发起操控"></a>
</p>

## 多位讲者共用一台电脑

会前按出场顺序添加 PPT 和 PDF，搜索文件名、筛选格式、调整顺序，或隐藏暂时不用的文稿。每份文稿可以单独开关计时、设置时长和模式。

**共用一份文稿时**，可以给不同页码范围分配时长。例如前 10 页由第一位讲者汇报，第二位从第 11 页开始，进入新范围时按对应规则计时。

**临时换稿时**，从当前设备选择文件，经过局域网发送到演示电脑。如果文件已经在演示电脑上，开启文件浏览权限后从“被控电脑”直接选择，省去重复上传。素材库支持多选，按用途把文件加入相应列表。

<p align="center">
  <a href="docs/media/showcase/zh-CN/08.webp"><img src="docs/media/showcase/zh-CN/08.webp" width="100%" alt="在遥控端调整文稿出场顺序"></a>
</p>

## 从开场画面切到讲者，再切回会场

- **会议背景**　会前播放暖场视频或主视觉，放映结束后按设置恢复背景。
- **讲者介绍**　添加讲者照片并关联文稿，按出场顺序管理。需要先确认素材时，关闭“点击即放映”，选中后再播放。
- **图片轮播**　按播放顺序点选图片，缩略图上的序号对应实际顺序。确认后选择间隔并开始轮播。
- **会场副屏**　在同一局域网的另一台设备上打开副屏链接，将画面投影到会场副屏。这里可以展示素材，与只显示时间的浏览器大屏分开使用。

<p align="center">
  <a href="docs/media/showcase/zh-CN/09.webp"><img src="docs/media/showcase/zh-CN/09.webp" width="100%" alt="按选定顺序轮播会议背景"></a>
</p>

## 同时照看主会场与分会场

在同一局域网内发现并配对演示电脑，通过顶部设备标签切换，也可以单独打开某个会场。切换前先核对设备名称，避免给错误的会场翻页。

进入“编辑布局”，把计时、监看、文稿和会场模块拖到顺手的位置。模块可停靠、组合成标签或悬浮。平板上长按模块内容区即可移动，拖动分隔线可调整大小。完成编辑后，模块内的按钮恢复可用。

<p align="center">
  <a href="docs/media/showcase/zh-CN/10.webp"><img src="docs/media/showcase/zh-CN/10.webp" width="100%" alt="通过设备标签切换主会场与分会场"></a>
</p>

## 排练与复盘

排练后查看总用时和每页停留时间，找到需要精简的部分。保存排练基准后，可以比较后续演讲的进度，也可以导出报告供团队复盘。

## 帮助与反馈

- [使用指南](docs/USER_GUIDE.zh-CN.md) · [提交问题或建议](https://github.com/Hona-Cao/FlyPPTTimer/issues) · [支持作者](https://afdian.com/a/caohunan) · [Star 历史](https://star-history.com/#Hona-Cao/FlyPPTTimer&Date)
- [作者邮箱](mailto:caohunan@foxmail.com) · QQ 交流群 **1019155045**
- [许可说明](LICENSE) · [第三方声明](THIRD_PARTY_NOTICES.md) · [商标说明](TRADEMARKS.md)

## 版本对比

| 功能 | 免费版 | 高级版 | 企业版 |
| --- | :---: | :---: | :---: |
| 三种计时模式、文稿规则与页码范围计时 | ✓ | ✓ | ✓ |
| 自定义外观、多屏计时窗、快捷键 | ✓ | ✓ | ✓ |
| 提示音、闪烁、基础复盘 | ✓ | ✓ | ✓ |
| 情景模式 | 1 个 | 最多 8 个 | 最多 8 个 |
| 多点提醒、自定义语音、排练进度对比 | — | ✓ | ✓ |
| 手机遥控、文件传输、浏览器计时大屏 | — | ✓ | ✓ |
| 远程桌面、多机联控、会场播控与副屏 | — | ✓ | ✓ |
| 子码签发、名额回收、设备离线激活 | — | — | ✓ |
| 获取方式 | 长期免费 | [爱发电](https://afdian.com/a/caohunan) · 可试用 7 天 | [联系作者](mailto:caohunan@foxmail.com) |
| 激活方式 | 无需激活 | 应用内发起购买后自动激活，或输入激活码；换机前可自助取消激活 | 管理员签发在线或离线子码 |
| 授权期限 | 不限 | 3 个月 ¥5 / 1 年 ¥10 / 永久 ¥20 | 按设备数量与期限洽询 |
