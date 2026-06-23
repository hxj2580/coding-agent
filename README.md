# Coding Agent

一个基于 Python 和 Textual 构建的终端 AI 编码助手。项目包名为 `coding_agent`，提供交互式 TUI、命令系统、工具调用、MCP 接入、权限控制、记忆、子 Agent、团队协作和 Git worktree 辅助能力。

## 运行展示

![Coding Agent running demo](docs/images/coding-agent-demo.svg)

## 功能亮点

- 终端交互界面：使用 Textual 构建聊天、状态栏、权限提示和工具调用展示。
- 多模型配置：支持 `anthropic`、`openai` 和 `openai-compat` 协议。
- 工具系统：内置文件读写、搜索、命令执行、任务管理、Agent 调度等工具。
- MCP 支持：可以通过配置接入外部 MCP server。
- 权限控制：支持默认、计划、自动接受编辑、跳过权限等多种模式。
- 子 Agent 与技能：支持内置 Agent、项目级 Agent、用户级 Agent 和技能加载。
- Worktree 工作流：提供创建、进入、退出和清理 Git worktree 的辅助命令。

## 环境要求

- Python 3.11+
- uv

## 安装

```powershell
uv sync
```

如果不用 `uv`，也可以用普通 Python 环境安装：

```powershell
python -m pip install -e .
```

## 配置

项目启动时会读取以下配置文件，并按顺序合并：

- `~/.coding-agent/config.yaml`
- `.coding-agent/config.yaml`
- `.coding-agent/config.local.yaml`

最小配置示例：

```yaml
providers:
  - name: openai
    protocol: openai
    base_url: https://api.openai.com/v1
    model: gpt-4o-mini
    api_key: ${OPENAI_API_KEY}

permission_mode: default
```

也可以将密钥放在环境变量中：

```powershell
$env:OPENAI_API_KEY = "你的 API Key"
```

## 运行

交互式启动：

```powershell
uv run coding-agent
```

非交互式执行一个提示词：

```powershell
uv run coding-agent -p "总结这个项目的结构"
```

指定权限模式：

```powershell
uv run coding-agent --mode plan
```

## 常用命令

在交互界面中可以使用斜杠命令，例如：

- `/help` 查看帮助
- `/status` 查看当前状态
- `/plan` 进入计划模式
- `/tasks` 管理后台任务
- `/worktree` 管理 Git worktree
- `/mcp` 查看 MCP 连接状态

## 测试

```powershell
uv run pytest
```

## 项目结构

```text
coding_agent/
  agents/        子 Agent 定义、加载与调度
  commands/      交互式命令解析与处理
  context/       上下文管理
  hooks/         钩子系统
  mcp/           MCP 客户端与工具包装
  memory/        记忆与会话摘要
  permissions/   权限检查与沙箱策略
  skills/        技能加载、解析与执行
  teams/         多 Agent 团队协作
  tools/         内置工具实现
  worktree/      Git worktree 工作流
tests/           测试用例
docs/images/     README 展示图片
```

## 许可证

当前仓库未声明许可证。发布前请按实际需要补充 `LICENSE` 文件。
