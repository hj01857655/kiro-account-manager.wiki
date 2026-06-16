# 下载与安装

## 系统要求

- **Windows**: Windows 10/11 64-bit，已内置 WebView2
- **macOS**: macOS 10.15+
- **Linux**: x86_64 / ARM64，需 WebKitGTK 4.0+

## 下载

前往 [Releases](https://github.com/hj01857655/kiro-account-manager/releases/latest) 下载对应平台安装包。

| 平台 | 推荐格式 |
|------|---------|
| Windows | `.msi` |
| macOS | `.dmg` |
| Linux | `.AppImage` / `.deb` / `.rpm` |

## 安装

- **Windows**: 双击 `.msi`，按向导安装。
- **macOS**: 打开 `.dmg`，拖入 Applications。首次运行若提示损坏，执行：
  ```bash
  xattr -cr /Applications/KiroAccountManager.app
  ```
- **Linux AppImage**: `chmod +x` 后直接运行。
- **Linux DEB**: `sudo dpkg -i xxx.deb`

## 首次启动

启动后会弹出欢迎页，提示软件永久免费。之后可在首页查看当前账号配额、切换账号或导入新账号。

## 在线登录

支持 Social（Google / GitHub）和 IdC（BuilderId / Enterprise）两种方式，按页面提示完成 OAuth 授权即可。
