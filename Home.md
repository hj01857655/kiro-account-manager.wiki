# Kiro Account Manager Wiki

**当前版本：v1.9.2** | [GitHub Releases](https://github.com/hj01857655/kiro-account-manager/releases/latest)

这里是 Kiro Account Manager 的文档中心，帮助你快速上手、排查问题。

## 快速开始

- [下载与安装](Quick-Start)
- [账号管理](Account-Management)
- [规则管理](Kiro-Config)
- [Kiro2API 网关](Kiro2API)
- [Kiro IDE 设置](Kiro-IDE-Settings)
- [CLI 会话管理](CLI-Session-Manager)
- [常见问题](FAQ)

## 功能一览

| 功能 | 说明 |
|------|------|
| 多账号管理 | 添加、切换、刷新、批量操作 Kiro IDE 账号 |
| 在线登录 | Google / GitHub OAuth 和 AWS BuilderId / Enterprise SSO |
| 自动换号 | 额度不足时自动切换到下一个可用账号 |
| Kiro2API 网关 | 本地 API 网关，将 Kiro 模型以 OpenAI / Anthropic 接口开放 |
| 规则管理 | 集中管理 MCP、Skills、Hooks、Steering、Custom Agents、Powers |
| Kiro IDE 设置 | 直接管理 IDE 的模型选择、Agent 行为、网络代理等设置 |
| 账号级配置 | 每个账号独立设置代理、机器码、Overage 开关 |
| 快速客户端配置 | 一键配置 Claude Code、Codex 接入网关 |
| CLI 会话管理 | 管理 kiro-cli 远程会话绑定 |
| 隐私模式 | 隐藏界面敏感信息，防止截屏泄露 |
| 多语言 | 支持简体中文、English、Русский |
| 跨平台 | Windows / macOS / Linux（x86_64 + ARM64） |

## 最新更新 (v1.9.2)

### 架构支持
- 新增 **Linux ARM64** 架构支持
- 修复 macOS Intel (x86_64) 构建

### Bug 修复
- 修复账号切换后出现 403 "User is not authorized" 错误 (#132)
- 修复 Claude Code 使用时的 400 "Improperly formed request" 错误 (#131)

## 重要声明

> 本软件永久免费、开源。若有人向你收费，请立即举报，谨防被骗。

## 反馈交流

- GitHub Issues：[提交问题](https://github.com/hj01857655/kiro-account-manager/issues)
- Telegram 频道：[https://t.me/kiro520](https://t.me/kiro520)
- Telegram 讨论组：[https://t.me/ide520](https://t.me/ide520)
- QQ 群：644918166
