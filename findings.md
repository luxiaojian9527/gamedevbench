# Findings: UnityDevBench 调研结论

## GameDevBench 工程架构（可复用部分）

### 任务结构
每个任务是一个独立目录，包含：
- 引擎项目工程文件
- `task_config.json`（含 `instruction` 字段，即任务指令）
- `task_config_minimal.json`（给 Agent 看的版本，仅含指令，无答案提示）
- 验证脚本（运行后输出 `VALIDATION_PASSED` 或 `VALIDATION_FAILED`）
- 游戏资源文件

### 沙箱隔离机制
- Agent 工作在沙箱拷贝里，看不到验证脚本（防止作弊）
- 验证时才将测试文件注入沙箱目录

### 可直接复用的 Python 框架
- `benchmark_runner.py`：任务调度、结果收集、CSV/JSON 导出
- `solver_factory.py` + `base_solver.py`：Solver 工厂和抽象基类
- `data_types.py`：Token 计价、SolverResult、ValidationResult
- `claude_code_solver.py`：Claude Code 调用逻辑（含 MCP 支持）

### 需要替换的部分
- `constants.py` 中的 Godot 路径/命令 → Unity 路径/命令
- `prompts.py` 中的 Godot 系统提示词 → Unity 系统提示词
- `validation.py` 中的 GDScript 输出解析 → Unity Test Runner XML 解析
- 任务目录中的 `project.godot` → Unity 工程
- `test.gd` → Unity C# 测试脚本

## GameDevBench 任务分析（论文数据）

### 4 大类别分布
1. Gameplay Logic：35.6%（约 47 个）
2. 3D Graphics & Animation：25.7%（约 34 个）
3. 2D Graphics & Animation：19.7%（约 26 个）
4. User Interface：15.9%（约 21 个）

### 任务复杂度
- 平均 106.2 行代码，涉及 5 个文件、3.4 种文件类型
- 82.4% 的任务包含额外资源（图片、字体、着色器、音频）

### 难度分级
- Easy：1-3 步
- Medium：4-8 步
- Hard：9+ 步

### 具体任务示例（论文 Appendix E）
1. Isometric Crusader Animation（精灵动画）→ Unity: Sprite Animation
2. Floating Balls（物理/运动）→ Unity: Rigidbody 2D/3D
3. FPS User Interface（HUD）→ Unity: UGUI Canvas
4. RTS Unit（AI状态、控制器）→ Unity: MonoBehaviour + NavMesh

## Unity 特有任务（GameDevBench 没有覆盖）

这些应该在 Phase 2 补充进任务集：
- Texture Import Settings（纹理导入参数配置）
- Sprite Atlas 配置与引用
- Addressables 分组与加载
- URP/HDRP 管线设置
- Animator Controller 状态机（Unity 独有的工作流）
- Unity Input System（新版）配置
- Assembly Definition 配置

## 验证机制分析

### 方案 A：Unity Test Framework（主选）
- EditMode Test：验证静态结构（组件挂载、参数值）
- PlayMode Test：验证运行时行为
- 命令行：`Unity -runTests -testPlatform editmode -testResults results.xml`
- 解析 XML 结果判断 pass/fail

### 方案 B：YAML 文件解析（辅助）
- 解析 `.prefab`/`.unity`/`.meta` 文件检查结构
- 不需要启动 Unity，速度快
- 适合纯配置类任务（Import Settings、层级结构）

### 推荐组合
- 配置类任务 → 方案 B（快速）
- 脚本/逻辑类任务 → 方案 A（精确）

## 关键约束

- Unity 命令行需要 Unity Hub 安装，License 激活
- Unity Test Framework 的 PlayMode 测试需要 Batchmode + Display
- 任务 zip 在 Git LFS 中，原仓库 LFS 配额超限（无法下载），但对 Unity 版无影响

## benchmark_tasks.yaml 中的任务命名规律

任务名格式：`task_XXXX_agentname_描述`
示例：
- `task_0201_codex_shoot_em_up_quest_hud`
- `task_0202_codex_projectile_step_tracker`

说明任务名本身就包含功能描述，可参考命名 Unity 版任务。
