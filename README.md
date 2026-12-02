# Codex 本地连接器

Codex 本地连接器为开拍啦AI导演台提供本机聊天接口。连接成功后，导演台可以列出可用模型，并通过所选模型发送对话。

## 系统要求

Windows x64，需安装 Chrome 或 Microsoft Edge。当前发布版本为 1.0.2，提供图形安装包。[下载 Windows x64 安装包](https://github.com/huang20cheng-blip/kaipaila-codex-connector/releases/download/v1.0.2/KaipailaCodexConnector-1.0.2-Windows-x64.exe)

## 使用方法

1. 退出旧版连接器，再下载并运行新版。点击「登录 Codex」，在单独打开的浏览器窗口中完成验证。完成或取消后，连接器会清理本次临时浏览器资料。
2. 保持连接器窗口打开。在开拍啦AI导演台中打开「导演助手 → 渠道设置」，点「检测连接器」，按界面提示完成连接。
3. 从返回的模型中选择聊天模型，保存渠道，点「连通测试」。

## 许可与第三方组件

Windows 安装包内含 CLIProxyAPI 8.1.1，其 Windows x64 可执行文件由上游以 MIT 许可发布。原始许可文本、下载来源和校验值保存在本仓库。[第三方声明](THIRD-PARTY-NOTICES.md) · [MIT 许可原文](LICENSE-CLIProxyAPI.txt) · [来源与 SHA-256](CLIProxyAPI-SOURCE.json)
