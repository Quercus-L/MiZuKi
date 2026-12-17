# 安装与更新

## 首次安装

1. 下载 [MiZuKi.zip](https://github.com/Quercus-L/MiZuKi/releases/download/v2.0.0/MiZuKi.zip)，解压到准备长期保留的目录。
2. 在 Microsoft Edge 地址栏输入 `edge://extensions/`，开启「开发人员模式」。
3. 点击「加载解压缩的扩展」，选择解压后的 `extension` 文件夹。这个文件夹里应直接包含 `manifest.json`。
4. 打开或刷新 B 站直播间，点击 MiZuKi 浮窗打开面板。

## 后续更新

从 [GitHub Releases](https://github.com/Quercus-L/MiZuKi/releases) 或项目提供的镜像下载发布者签名的新版 `MiZuKi.zip`。更新前暂停自动任务；如果要备份设置或发言记录，可先在「系统设置 → 更新中心 → 数据备份与迁移」导出，保存到安装目录之外。

### 方法一：手动覆盖

1. 把新版 ZIP 解压到临时目录。关闭正在使用原扩展目录的浏览器，并把旧 `extension` 文件夹备份到其他位置。
2. 用新版的 `extension` 文件夹完整替换原 `extension`，保持原路径，不要卸载扩展。检查原路径下仍直接包含 `manifest.json`，不要变成 `extension/extension`。
3. 打开 Edge，回到 `edge://extensions/`，在 MiZuKi 卡片上点击「重新加载」，然后刷新直播间。

手动覆盖不会运行更新中心的验签和自动备份。请使用可信来源的正式包，并把备份留在原安装目录之外。

### 方法二：使用更新中心

1. 保留下载的签名 ZIP，不用解压。打开「系统设置 → 更新中心」，点击「选择更新包」。若页面无法授权文件夹，可点击「在新标签页打开更新中心」。
2. 按提示选择 Edge 正在加载的原 `extension` 文件夹，再选择安装目录之外的程序备份文件夹。等待写入和校验完成，不用卸载扩展。
3. 回到 `edge://extensions/`，在 MiZuKi 卡片上点击「重新加载」，然后刷新直播间。
