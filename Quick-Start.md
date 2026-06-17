# 下载与安装

## 系统要求

- **Windows**: Windows 10/11 64-bit，已内置 WebView2
- **macOS**: macOS 10.15+（Intel 和 Apple Silicon 均支持）
- **Linux**: x86_64 / ARM64，需 WebKitGTK 4.1+

## 下载

前往 [Releases](https://github.com/hj01857655/kiro-account-manager/releases/latest) 下载对应平台安装包。

| 平台 | 架构 | 推荐格式 |
|------|------|---------|
| Windows | x86_64 | `.msi` |
| macOS | Intel (x86_64) | `.dmg` |
| macOS | Apple Silicon (aarch64) | `.dmg` |
| Linux | x86_64 | `.AppImage` / `.deb` / `.rpm` |
| Linux | ARM64 (aarch64) | `.AppImage` / `.deb` |

## 安装

- **Windows**: 双击 `.msi`，按向导安装。
- **macOS**: 打开 `.dmg`，拖入 Applications。首次运行若提示损坏，执行：
  ```bash
  xattr -cr /Applications/KiroAccountManager.app
  ```
- **Linux AppImage**: `chmod +x` 后直接运行。
- **Linux DEB**: `sudo dpkg -i xxx.deb`
- **Linux RPM**: `sudo rpm -i xxx.rpm`

## 首次启动

启动后会弹出欢迎页，提示软件永久免费。之后可在首页查看：
- 当前 Kiro IDE 绑定的账号信息和配额详情。
- 账号总数、可用/不可用比例、Pro 账号数量、总体使用率。
- 网关运行状态。

## 在线登录

支持两种方式：

### Social 登录（Google / GitHub）
1. 点击「添加账号」→「在线登录」→「Social」。
2. 选择 Google 或 GitHub。
3. 浏览器完成 OAuth 授权后自动回调写入账号。

### IdC 登录（BuilderId / Enterprise）
1. 点击「添加账号」→「在线登录」→「IdC」。
2. 选择 BuilderId 或 Enterprise。
3. Enterprise 需填写 `start_url`、`region`（可选 `client_id` 和 `client_secret`）。
4. 完成设备授权流程后写入账号。

## 导入已有账号

- **从 Kiro IDE 导入**：自动读取本地 `kiro-auth-token.json`。
- **从 JSON 导入**：按格式导入批量账号数据。
- **从 kiro-cli 导入**：读取 CLI 保存的认证信息。
