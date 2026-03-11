# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 语言偏好

**与用户交流和生成文档时，请使用中文。**
- 所有与用户的对话使用中文
- 所有生成的文档、注释、提交信息使用中文
- 代码中的变量名、函数名等保持英文（遵循 Python/GDScript 规范）

## 文档生成约束

**如无必要，不要主动生成说明或报告文档。**
- 不要主动创建 README.md、说明文档、使用指南等
- 只在用户明确要求时才生成文档
- 优先通过对话向用户解释

## 项目概述

GameDevBench 是一个评估 LLM 代理在 Godot 游戏引擎中完成游戏开发任务能力的基准测试套件，包含 132 个任务。

## 常用命令

### 前置准备

```bash
# 解压任务文件（首次使用前必须执行）
unzip tasks.zip
```

### 运行基准测试

```bash
# 使用 UV 运行基准测试（推荐方式）
uv run python gamedevbench/src/benchmark_runner.py \
  --agent claude-code \
  --model claude-sonnet-4-5-20250929 \
  run --task-list tasks.yaml

# 启用 MCP 截图功能（仅 macOS）
uv run python gamedevbench/src/benchmark_runner.py \
  --agent claude-code \
  --enable-mcp \
  run --task-list tasks.yaml

# 从中断处恢复
uv run python gamedevbench/src/benchmark_runner.py \
  --agent claude-code \
  --resume \
  run --task-list tasks.yaml
```

### 任务管理命令

```bash
# 列出所有可用任务
uv run python gamedevbench/src/benchmark_runner.py list

# 在 Godot 中打开特定任务
uv run python gamedevbench/src/benchmark_runner.py open task_0001

# 验证特定任务
uv run python gamedevbench/src/benchmark_runner.py validate task_0001

# 运行单个任务（用于调试）
uv run python gamedevbench/src/benchmark_runner.py \
  --agent claude-code \
  run task_0001
```

### 关键命令行选项

- `--agent` - 代理类型：`claude-code`、`codex`、`gemini-cli`、`openhands`、`mini-swe`
- `--model` - 模型名称
- `--enable-mcp` - 启用 MCP 服务器（提供 Godot 截图能力，仅 macOS）
- `--use-runtime-video` - 在提示词中追加运行时指令
- `--skip-display` - 跳过需要显示的任务
- `--resume` / `--resume-from FILE` - 恢复中断的基准测试

## 架构概览

### 核心模块

```
gamedevbench/src/
├── benchmark_runner.py   # 核心执行引擎，编排整个基准测试流程
├── base_solver.py        # 所有 Solver 的抽象基类，定义统一接口
├── solver_factory.py     # 工厂模式，通过注册表创建和管理 Solver 实例
├── claude_code_solver.py # Claude Code 代理实现（异步）
├── codex_solver.py       # OpenAI Codex 代理实现
├── gemini_solver.py      # Google Gemini CLI 代理实现（异步）
├── openhands_solver.py   # OpenHands 代理实现（需要 Python 3.12+）
├── mini_swe_solver.py    # Mini-SWE-Agent 代理实现
├── mcp_server.py         # MCP 服务器，提供 Godot 编辑器截图功能
└── utils/
    ├── constants.py      # 全局常量（路径、超时、Godot 配置）
    ├── data_types.py     # 数据模型和 Token 定价表
    ├── validation.py     # 解析 Godot 验证脚本输出
    └── prompts.py        # 统一的任务提示词生成
```

### 任务执行流程

```
load_task_config() → create_task_prompt() → SolverFactory.create_solver()
    → solver.solve_task() → validate_task() → 保存 JSON/CSV 结果
```

### 设计模式

- **工厂模式（SolverFactory）** - 通过注册表动态创建 Solver，新增代理只需注册
- **模板方法（BaseSolver）** - 定义 `solve_task()` 接口，各 Solver 提供具体实现
- **数据驱动** - 任务通过 YAML 文件配置，每个任务包含 `task_config.json` 和 GDScript 验证脚本

### 数据模型（data_types.py）

- `SolverResult` - 代理执行结果（success、duration、token_usage、cost_usd）
- `ValidationResult` - Godot 验证结果（success、message、details）
- `TokenUsage` - Token 统计及 `calculate_cost()` 方法，内含各模型定价表

## 环境变量

参考 `.env.example`，关键变量：

| 变量 | 用途 |
|------|------|
| `ANTHROPIC_API_KEY` | Claude Code 代理 |
| `OPENAI_API_KEY` | Codex 和 OpenHands |
| `GEMINI_API_KEY` | Gemini CLI |
| `GODOT_EXEC_PATH` | Godot 可执行文件路径（默认在 PATH 中查找） |
| `GODOT_SCREENSHOT_DISPLAY` | macOS 显示号（MCP 截图功能使用） |

## 注意事项

- MCP 截图功能仅在 **macOS** 上可用，使用 AppleScript 实现
- OpenHands 代理需要 **Python 3.12+**
- 任务文件（`tasks/` 目录）以 zip 形式分发，防止数据泄露，运行前需先解压
- 结果保存在 `results/` 目录，包含每个任务的 JSON 文件和汇总 CSV
