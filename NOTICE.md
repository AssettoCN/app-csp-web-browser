# 网页浏览器的上游来源与改动说明

- 原作者为 x4fab / AC Modders Team。
- 上游项目为 [ac-custom-shaders-patch/app-csp-defaults](https://github.com/ac-custom-shaders-patch/app-csp-defaults)，对应固定提交中的 [WebBrowser/](https://github.com/ac-custom-shaders-patch/app-csp-defaults/tree/8eac3e9d9dd8fb30da6871c3638ea01cb63f0caa/WebBrowser)。
- 运行时基线为 [CSP AppShelf 官方 1.3.0 ZIP](https://acstuff.club/app/app-loader/app-WebBrowser-1.3.0.zip)。其 SHA-256 为 `259286f092be56f0e42d6ef7be43fca5821cd900c8c25907e4dea5ed3ee80dce`。
- 独立中文版本为 `1.3.0-cn.1`，沿用上游 [MIT 许可证](LICENSE)。

## 拆分与汉化

- 主脚本由 `WebBrowser.lua` 改名为 `csp-web-browser.lua`，对应 `apps/lua/csp-web-browser/`。更新 manifest 的应用元数据，保留原窗口配置、标题和入口。
- 官方 AppShelf 包与固定提交内容一致，差异为文本的 CRLF 换行。所有 35 个 Lua 文件（含 SQLite 组件）和全部资源均来自该包。MIT 原文取自固定提交的仓库根目录。
- 翻译标签页、菜单、书签、历史、下载、权限、设置、密码对话框和常见网络错误。设置的五个页签名用作内部 about: 地址，保留原文。网页内容、CEF 内置界面、浏览器协议、存储键和诊断日志沿用上游。
- 保留 PRELOAD_SQLITE、唤醒触发器及懒加载表达式。浏览器需由 CSP 提供 CEF 后端。
