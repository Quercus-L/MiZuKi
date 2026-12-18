# MiZuKi

支持一键去除活动页、周表显示、快捷表情栏、网页充电表情、弹幕与 SC 归档、用户标记、自动亲密度任务和红包提醒。

## 下载

- [GitHub Releases](https://github.com/Quercus-L/MiZuKi/releases)（在最新正式版的 Assets／资源中下载 MiZuKi 签名 ZIP）
- [蓝奏云下载文件夹（国内备用）](https://mizhuki.lanzoue.com/b01jtn15sd)（提取码：`2407`）

## 文档与反馈

[安装与更新](docs/INSTALL.md) · [隐私说明](PRIVACY.md) · [项目声明](NOTICE.md) · [反馈与建议](https://github.com/Quercus-L/MiZuKi/issues/new/choose)

## 为什么做 MiZuKi？

听说弥月的直播间要用一个月的活动页。我还是习惯平时的直播间布局，每次都手动输blanc/又太麻烦，就做了个开关，一键切回普通直播间
<details>
<summary> </summary>

b站这个活动页真烂吧😅

</details>

电脑上的表情栏容易点到滑块，充电表情在电脑端还用不了。我就做了个快捷表情栏，默认替换原生表情栏，也能在设置取消

<details>
<summary> </summary>

发个表情，还考起鼠标操控了😅

</details>

还有，有时候挂着黑听，红包来了都不知道。所以就加个提示音

<details>
<summary> </summary>

😡👉🏻从邪恶舰包手下救了我白字兄弟命，~~B站你干的好啊~~

</details>

MiZuKi 就是从这几件小事开始的。最初是做给自己和朋友用的，后来一边看直播一边加功能，到现在功能差不多齐全了，想了想还是发出来吧，也许有人和我一样需要呢。

<details>
<summary> </summary>

太强了，给6.3Astra大人👻了

</details>

## 看直播时

### 打开首页，就能看这周播什么

首页的「本周直播安排」会从主播动态里找周表。找错了可以手动选图，也能点回原动态看完整内容。

<img src="weekly-schedule.png" alt="直播周表示例" width="560">

### 红包来了，自动提醒

在已经打开的直播间里，可以为红包和天选时刻开启弹窗、提示音或系统通知。此扩展只能提醒，实际参与还是需要你点的说

### 把常用工具收进贴边小窗

小博兔和横向胶囊两种悬浮窗都能拖到边缘收起，需要时再展开。从小窗可以打开表情栏、查看发言记录。大小、透明度和贴边时露出多少，都可以调。

<details>
<summary> </summary>

xbt原来你长这样，真是顶萌啊，我们重新认识一下吧😘😘😘

</details>

| 样式 | 展开 | 贴边收起 |
| --- | --- | --- |
| 小博兔 | <img src="floating-bunny-open.png" width="140" alt="小博兔悬浮窗展开"> | <img src="floating-bunny-docked.png" width="126" alt="小博兔悬浮窗贴边收起"> |
| 横向胶囊 | <img src="floating-capsule-open.png" width="235" alt="横向胶囊悬浮窗展开"> | <img src="floating-capsule-docked.png" width="155" alt="横向胶囊悬浮窗贴边收起"> |

## 常用表情

表情栏默认显示「最近使用」和「收藏」。右键可收藏。固定表情栏后，遇到发送限频会提示等待；哪些表情能发仍以 B 站的账号和直播间权限为准。充电表情默认排序在最后，可以点✏️手动排序。设置界面也可以取消替换原生表情栏，充电表情还是会在哦

表情栏新版界面预览（2.1.6 测试版）：

| 标准模式 | 最小模式 |
| --- | --- |
| <img src="emoji-picker.png" alt="标准模式：可搜索、查看最近使用和收藏的表情栏" width="440"> | <img src="emoji-picker-compact.png" alt="最小模式：保留固定、分类和表情发送区" width="148"> |

## 发言记录与醒目留言（SC）

### 在万千弹幕里找出熟悉的人

<details>
<summary> </summary>

已标记👀

</details>

点一下发言就能选择标记用户，给对方加个备注或高亮。标记可以只在当前直播间生效，也能跨房间使用。想听到谁的发言提醒，可以单独给那个人开启提示音。

想回看某位普通观众的弹幕，要先标记对方并开启「记录发言」。醒目留言（SC）默认记录，不用先标记。记录保存在本地，内容来自扩展运行期间在已打开直播间收到的新消息。

### 醒目留言归档前后

2.1.6 测试版界面预览（示例已打码）。归档后，右侧副票消失，主票留下撕口；点「移回待处理」即可还原。

**待处理**

<img src="sc-pending.png" alt="待处理的醒目留言：带完整副票和归档按钮" width="760">

**已归档**

<img src="sc-archived.png" alt="已归档的醒目留言：右边留有撕口，并在原位显示移回待处理" width="760">

## 粉丝牌任务

首页也能看粉丝牌任务进度。任务可手动开始，或单独给某个房间开启进房执行。

## 安装与更新

- **安装**：支持桌面版 Edge 和 Chrome 123+。解压安装包，打开对应浏览器的扩展管理页（`edge://extensions/` 或 `chrome://extensions/`），开启开发者模式，加载直接包含 `manifest.json` 的 `extension` 文件夹。
- **更新方法一 · 手动覆盖**：解压发布者签名的新版 ZIP，退出浏览器并先备份旧 `extension`，再用新版的 `extension` 完整替换原文件夹。不卸载扩展、不改原路径，也不要套成 `extension/extension`。回到当前浏览器的扩展管理页重新加载，再刷新直播间。
- **更新方法二 · 更新中心**：在 MiZuKi 的「系统设置 → 更新中心」选择签名 ZIP（无需解压），按提示选原安装目录和单独的备份目录。完成后，回到当前浏览器的扩展管理页重新加载，再刷新直播间。详见[安装与更新](docs/INSTALL.md#后续更新)。

## 反馈与建议

[报告问题](https://github.com/Quercus-L/MiZuKi/issues/new?template=bug_report.md) · [提出想法](https://github.com/Quercus-L/MiZuKi/issues/new?template=feature_request.md)

报错时带上扩展版本、浏览器版本，以及你怎么点、实际看到了什么。截图前请遮住无关的昵称、UID 和聊天内容，不要附登录信息或完整备份。

## 关于这个项目

MiZuKi 是免费的非官方粉丝项目，与哔哩哔哩、弥月Mizuki及其所属机构无隶属关系。我负责提需求、试用和调整方向，自行实现部分的代码和界面均由 AI 完成。第三方代码和素材另见[项目声明](NOTICE.md)，本地数据的保存和删除方式见[隐私说明](PRIVACY.md)。

MiZuKi 自有代码采用 [MIT 许可证](LICENSE)，仅限 Quercus-L 有权授权的部分。第三方代码及素材的许可另见[项目声明](NOTICE.md)。
