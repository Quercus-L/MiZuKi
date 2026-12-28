# 安装与更新

适用于桌面版 Microsoft Edge 或 Google Chrome 123 及以上。

## 首次安装

1. 打开 [GitHub Releases](https://github.com/Quercus-L/MiZuKi/releases)，在最新正式版的 Assets／资源中下载 MiZuKi 签名 ZIP（不要选 GitHub 自动生成的 Source code 压缩包）。解压到准备长期保留的目录；两款浏览器都要安装时，请分别解压到不同目录。
2. 使用 Edge 时打开 `edge://extensions/`，开启「开发人员模式」；使用 Chrome 时打开 `chrome://extensions/`，开启「开发者模式」。
3. 在 Edge 点击「加载解压缩的扩展」，或在 Chrome 点击「加载已解压的扩展程序」，选择解压后的 `extension` 文件夹。这个文件夹里应直接包含 `manifest.json`。
4. 打开或刷新 B 站直播间，点击 MiZuKi 浮窗打开面板。

## 后续更新

从 [GitHub Releases](https://github.com/Quercus-L/MiZuKi/releases) 或项目提供的镜像下载发布者签名的新版 ZIP。更新前暂停自动任务；如果要备份设置或发言记录，可先在「系统设置 → 更新中心 → 数据备份与迁移」导出，保存到安装目录之外。

**特别说明：2.2.x 升级到 2.3.0 必须采用方法一。** 本次新增运行文件，旧更新中心无法识别 2.3.0 的文件清单。保留原扩展路径、不卸载，升级后的 2.3.0 可继续使用更新中心安装兼容的签名包。

### 方法一：手动覆盖

1. 把新版 ZIP 解压到临时目录。关闭正在使用原扩展目录的浏览器，并把旧 `extension` 文件夹备份到其他位置。
2. 用新版的 `extension` 文件夹完整替换原 `extension`，保持原路径，不要卸载扩展。检查原路径下仍直接包含 `manifest.json`，不要变成 `extension/extension`。
3. 打开原来使用 MiZuKi 的浏览器，在扩展管理页（Edge：`edge://extensions/`；Chrome：`chrome://extensions/`）点 MiZuKi 的「重新加载」，然后刷新直播间。

手动覆盖不会运行更新中心的验签和自动备份。请使用可信来源的正式包，并把备份留在原安装目录之外。

### 方法二：使用更新中心

1. 保留下载的签名 ZIP，不用解压。打开「系统设置 → 更新中心」，点击「选择更新包」。若页面无法授权文件夹，可点击「在新标签页打开更新中心」。
2. 按提示选择当前浏览器正在加载的原 `extension` 文件夹，再选择安装目录之外的程序备份文件夹。等待写入和校验完成，不用卸载扩展。
3. 回到当前浏览器的扩展管理页，在 MiZuKi 卡片上点击「重新加载」，然后刷新直播间。
