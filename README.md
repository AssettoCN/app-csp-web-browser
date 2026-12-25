# 网页浏览器（Web Browser）

## 简介与前置要求

在《神力科莎》（Assetto Corsa）中浏览网页、管理标签页和书签，或将常用网页安装为 AC 应用。

这是 AssettoCN 汉化的独立中文版，沿用上游 MIT 许可。应用依赖 Custom Shaders Patch（CSP），请使用 CSP build 2578 或更新版本。网页加载依赖 CSP 提供的 CEF 后端。

## 安装方式

**推荐通过 OpenShelf 游戏内伴侣一键热装。** [查看「网页浏览器」商店详情页](https://openshelf.acmods.cn/apps/csp-web-browser)

也可使用本仓库的 ZIP 安装包。

1. 从 [Releases](https://github.com/AssettoCN/app-csp-web-browser/releases) 下载 `csp-web-browser-v1.3.0-cn.1.zip` 和同一版本的 `SHA256SUMS.txt`。
2. 在下载目录打开 PowerShell，运行 `Get-FileHash .\csp-web-browser-v1.3.0-cn.1.zip -Algorithm SHA256`，将结果中的哈希值与 `SHA256SUMS.txt` 里的对应值比对。
3. 校验一致后，将 ZIP 拖入 Content Manager 确认安装，或将包内的 `apps/` 解压到 Assetto Corsa 根目录。确认 `apps/lua/csp-web-browser/` 下直接包含 `manifest.ini` 和 `csp-web-browser.lua`。

## 使用说明

进入赛道，从应用栏打开 **Web**。按 Ctrl+L 定位到地址栏，输入网址或搜索词后按回车。

- **标签页与书签**　按 Ctrl+T 新建标签页，按 Ctrl+W 关闭当前标签页。按 Ctrl+D 可添加或编辑当前页的书签。
- **浏览器菜单**　点击地址栏右侧的「设置及更多选项」或按 Alt+F，可查看「标签页」「书签」「历史记录」和「下载」。Ctrl+H 可直接打开历史记录，Ctrl+J 可查看下载。
- **安装当前网页**　打开目标网站，在菜单中选择「安装网页应用…」，确认名称和网址后点击「添加」。此后可从 AC 应用栏直接打开该网站，也可在菜单的「网页应用」中管理已安装的网站。
- **浏览器设置**　在菜单中打开「设置」，到 `Browser` 选择搜索引擎，到 `Downloads` 更改下载文件夹。使用网页应用时，请在 `System` 中保持「关闭应用后继续在后台运行」开启。

## 上游来源、许可与汉化

原作者为 x4fab / AC Modders Team。[上游目录 WebBrowser/](https://github.com/ac-custom-shaders-patch/app-csp-defaults/tree/8eac3e9d9dd8fb30da6871c3638ea01cb63f0caa/WebBrowser) 提供源代码，本版运行文件来自 CSP App Shelf 的 [Web Browser 1.3.0 官方安装包](https://acstuff.club/app/app-loader/app-WebBrowser-1.3.0.zip)。

AssettoCN 汉化了菜单、书签、历史记录、下载和设置等界面。设置页签名用于内部地址，沿用英文。上游 MIT 许可原文见 [LICENSE](LICENSE)，改动详情见 [NOTICE.md](NOTICE.md)。
