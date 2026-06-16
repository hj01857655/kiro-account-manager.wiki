# 规则管理

规则管理用于集中配置 Kiro IDE 的扩展能力，入口在左侧「规则管理」。

## MCP 服务器

MCP（Model Context Protocol）让 Agent 能调用外部工具：
- 在「MCP 服务」页点击「添加服务」。
- 支持直接粘贴 JSON 配置，或使用快速填充模板（如 `fetch`、`memory`、`codegraph` 等）。
- 保存后会写入当前项目的 Kiro 配置。

## Skills

Skills 是 Agent 可调用的自定义技能：
- 按项目启用/禁用。
- 支持导入本地 skill 目录。

## Hooks

Hooks 用于在 Agent 运行前后插入自定义逻辑：
- 创建 `.kiro.hook` 文件。
- 按文件名自动识别，支持启用开关。

## Steering

Steering 文件用于给 Agent 提供项目级上下文提示：
- 支持为不同文件匹配规则添加提示词。
- 可按项目初始化默认 Steering 模板。

## Custom Agents / Powers

- **Custom Agents**：自定义 Agent 角色提示词。
- **Powers**：扩展 Agent 能力开关，按需安装。
