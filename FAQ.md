# 常见问题

## 登录相关

### 在线登录回调没反应

1. 确认首次启动时已完成 `kiro://` 协议注册
2. 关闭浏览器中之前的 OAuth 回调页，重新登录
3. 多账号登录时建议用浏览器无痕模式，避免 cookie 冲突

### Token 刷新失败

- Social 账号：点击「刷新」按钮，若提示 refresh_token 失效，需要重新在线登录
- IdC 账号：确认 client_id 和 client_secret 仍然有效
- 企业账号：可能是 start_url 或 region 变更，需要重新导入

## 切换账号

### 切换后提示 bearer token invalid

Token 已过期。先点击「刷新」按钮更新 Token，刷新成功后再切换。

### 切换后 Kiro IDE 没反应

1. 确认「设置」中 Kiro IDE 路径配置正确
2. 手动重启 Kiro IDE 使新 Token 生效
3. 检查 Kiro IDE 是否正在运行中

### 封禁/失效账号无法切换

这是正常行为。被封禁或 Token 失效的账号不允许切换，避免写入无效 Token。

## 安装相关

### macOS 打开应用提示"已损坏，无法打开"

macOS Gatekeeper 安全限制。在终端执行后重新打开：

`ash
xattr -cr /Applications/KiroAccountManager.app
`

### Windows MSI 安装提示"已安装相同版本"

直接覆盖安装即可，无需先卸载。

### Linux AppImage 无法运行

确保已安装 WebKitGTK 依赖：
`ash
# Ubuntu/Debian
sudo apt install libwebkit2gtk-4.1-0

# Fedora
sudo dnf install webkit2gtk4.1
`

## 网关相关

### 网关返回 401

API Key 不正确。检查客户端配置的 Key 是否与网关「API Key 管理」中的一致。

### 网关返回 403

- 所选账号被封禁、失效或额度已用完
- 若使用分组/指定账号路由，确认账号在对应范围内
- 检查是否开启了「仅本地访问」但从外部地址请求

### 网关返回 400

- 检查请求格式是否符合 OpenAI / Anthropic 接口规范
- 确认模型映射配置正确（请求的模型名能被网关识别）

### Claude Code / Codex 连接不上网关

1. 确认网关已启动（状态显示「运行中」）
2. 确认 Base URL 和 API Key 配置正确
3. 使用「快速配置客户端」按钮一键写入配置
4. 重启 Claude Code / Codex 使配置生效

## 其他

### 点击关闭按钮后应用还在运行

默认关闭窗口后隐藏到系统托盘。右键托盘图标选择「退出应用」彻底关闭。可在设置中关闭「关闭到托盘」选项改为直接退出。

### 自动换号没有触发

1. 确认在「设置」中已开启自动换号
2. 确认有其他可用账号（非封禁/失效状态）
3. 检查触发阈值设置是否合理
4. 检测间隔未到时不会触发（默认每分钟检查一次）

### 配额信息不准确

点击「刷新」按钮同步最新配额数据。配额数据来源于 Kiro 服务端，可能有几分钟延迟。

### 如何备份所有账号数据

在账号管理页面全选账号，导出为 JSON 文件。导入时选择该 JSON 文件即可恢复。