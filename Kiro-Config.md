# 规则管理

规则管理用于可视化配置 Kiro IDE 的扩展能力。需要先选择一个项目目录，配置会写入该项目的 `.kiro` 文件夹中。

## MCP 服务

MCP（Model Context Protocol）让 Kiro Agent 能调用外部工具和服务。

### 添加 MCP 服务
1. 进入「规则管理」→「MCP」标签页
2. 点击「添加服务」
3. 选择添加方式：
   - **粘贴 JSON**：直接粘贴 MCP 服务配置 JSON
   - **快速模板**：从预置模板中选择（fetch、memory、codegraph 等）
   - **手动填写**：填写命令、参数、环境变量等

### 管理已有服务
- 查看服务名称、命令、参数
- 启用/禁用单个服务
- 编辑或删除服务
- 服务数量会显示在标签页角标上

## Powers

Powers 是 Kiro IDE 的能力扩展包，类似插件市场：
- 查看已安装的 Powers 列表
- 每个 Power 显示名称和描述
- 可按需启用或禁用

## Custom Agents

自定义 Agent 角色，为不同场景配置专属的 Agent 行为：
- 查看已有的 Custom Agent 列表
- 每个 Agent 有独立的角色提示词和配置
- 支持按项目维度管理

## Skills

Skills 是 Agent 可调用的自定义技能文件：
- 查看项目中的 Skill 文件列表
- 支持启用/禁用单个 Skill
- 显示 Skill 的文件名和路径

## Hooks

Hooks 用于在 Agent 运行的特定节点插入自定义逻辑（需要先选择项目目录）：
- 查看项目中已有的 Hook 文件
- Hook 会在指定事件触发时执行
- 支持启用/禁用开关

## Steering

Steering 文件用于给 Agent 提供项目级的上下文提示：
- 查看项目中的 Steering 文件列表
- Steering 文件会自动注入到 Agent 对话中
- 可按文件匹配规则设置条件生效
- 支持创建和编辑 Steering 文件

## 项目目录选择

- 页面右上角可以选择要管理的项目目录
- 所有配置都会写入所选项目的 `.kiro` 目录下
- Hooks 必须选择项目目录后才能管理
- 切换项目目录后，列表会自动刷新为对应项目的配置