# Task Plan: Unity AI 开发基准套件（UnityDevBench）

## 目标

基于 GameDevBench（Godot 版）的工程范式，构建一套 Unity 版基准测试套件，用于量化评估 Claude Code + Unity Skill 体系在 Unity 游戏开发任务中的能力。

## 背景与意义

- **用户产品**：Unity AI 开发助手，核心架构为 Claude Code + Unity MCP + Skills
- **Skills 是核心资产**：无法训练模型，但可通过 Skill 增强 Agent 的 Unity 领域能力
- **基准的用途**：
  1. 量化当前工具能完成多少 Unity 开发任务
  2. 发现短板 → 指导 Skill 研发路线图
  3. 追踪每次 Skill 迭代后的能力变化
  4. 正向飞轮：跑基准 → 发现短板 → 补 Skill → 再跑基准

## 核心原则

- 基准是**客观标尺**，任务设计基于"Unity 开发常见任务"，独立于现有 Skill
- 参考 GameDevBench 的工程范式，不在 Godot 版本上直接修改
- 新建 `gamedevbench-unity/` 目录，与 Godot 版完全隔离

## 任务来源策略

GameDevBench 的 132 个 Godot 任务约 **80% 可改造为 Unity 版本**，因为：
- 任务的游戏机制概念是引擎无关的（物理、AI、HUD、动画等）
- 论文原文承认"Godot's environment strongly resembles Unity"
- 4 大类别均有 Unity 直接对应方案

| Godot 类别 | 占比 | Unity 对应 |
|------------|------|-----------|
| Gameplay Logic | 35.6% | C# MonoBehaviour |
| 3D Graphics & Animation | 25.7% | Unity Animator、材质、相机 |
| 2D Graphics & Animation | 19.7% | Unity 2D、Sprite Animator |
| User Interface | 15.9% | UGUI / UI Toolkit |

约 20% 涉及 Godot 特有工具的任务需替换为 Unity 特有任务（Addressables、Import Settings、URP 管线等）。

## 阶段规划

### Phase 1：建立框架 ⬜ pending
- [ ] 创建 `gamedevbench-unity/` 目录结构
- [ ] 搭建 benchmark runner（基于 Godot 版改造）
- [ ] 确定任务模板结构（Unity 项目模板 + task_config.json）
- [ ] 确定验证机制（Unity Test Framework）

### Phase 2：任务集设计 ⬜ pending
- [ ] 分析 GameDevBench 132 个任务描述，逐一评估可改造性
- [ ] 确定第一批 20 个任务（覆盖 4 大类别）
- [ ] 编写任务指令（Unity/C# 术语）
- [ ] 创建对应 Unity 初始工程模板

### Phase 3：验证机制实现 ⬜ pending
- [ ] 建立 Unity Test Framework 验证框架
- [ ] 为第一批 20 个任务编写验证脚本
- [ ] 接入 benchmark runner，实现自动化验证

### Phase 4：闭环验证 ⬜ pending
- [ ] 用 Claude Code + 现有 Skills 跑第一批 20 个任务
- [ ] 分析结果，识别 Skill 短板
- [ ] 验证整体流程可行性

### Phase 5：扩展 ⬜ pending
- [ ] 基于 Phase 4 经验批量改造剩余任务
- [ ] 补充 Unity 特有任务（资源导入、Addressables 等）
- [ ] 集成到 CI/CD

## 关键决策记录

| 决策 | 选择 | 理由 |
|------|------|------|
| 是否复用 Godot 任务 | 是，80% 改造 | 游戏机制概念引擎无关 |
| 与 Godot 版关系 | 完全隔离，新建目录 | 避免互相干扰 |
| 验证机制 | Unity Test Framework | 精确、原生支持、可自动化 |
| 任务范围 | 除原始资源生成外全部 | 与用户工具能力边界一致 |
