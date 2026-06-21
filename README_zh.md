# Repo System Design Skills

一套用于学习真实代码库 system design 的 Codex / Claude Code 组合 Skills。

它的目标不是让 Agent 泛泛总结项目，而是把一个 GitHub 仓库变成一门“源码证据驱动”的系统设计课程：先建立架构地图，再追核心链路，然后分析设计取舍，最后做优化实验和反向提问。

English documentation: [README.md](./README.md)

## 包含什么

```text
repo-system-design-skills/
  codex/
    skills/                 # Codex 格式，包含 agents/openai.yaml
      repo-system-design-lab/
      repo-architecture-mapper/
      repo-flow-tracer/
      repo-design-optimizer/
      repo-design-coach/
  claude/
    skills/                 # Claude Code 格式，SKILL.md + references
      repo-system-design-lab/
      repo-architecture-mapper/
      repo-flow-tracer/
      repo-design-optimizer/
      repo-design-coach/
```

## Skill 列表

| Skill | 用途 |
| --- | --- |
| `repo-system-design-lab` | 总控课程，从仓库总览到链路追踪、设计评审、优化实验和学习复盘。 |
| `repo-architecture-mapper` | 从源码构建架构图、模块边界、部署单元、依赖图和数据所有权图。 |
| `repo-flow-tracer` | 追踪一个具体功能、请求、任务、启动路径或生命周期。 |
| `repo-design-optimizer` | 分析架构优化机会，设计安全的 branch / worktree 实验。 |
| `repo-design-coach` | 通过提问、纠错、复习卡和面试式训练帮助你真正掌握项目设计。 |

## 安装到 Codex

### 安装到某个项目

把 Codex 版本 skills 复制到目标项目：

```bash
mkdir -p /path/to/target-repo/.codex
cp -R codex/skills /path/to/target-repo/.codex/
```

以 Study-Planner 为例：

```bash
git clone https://github.com/Kstheme/Study-Planner.git
cd repo-system-design-skills
mkdir -p ../Study-Planner/.codex
cp -R codex/skills ../Study-Planner/.codex/
```

### 全局安装

把每个 skill 复制到 Codex 全局 skills 目录：

```bash
mkdir -p ~/.codex/skills
cp -R codex/skills/* ~/.codex/skills/
```

然后可以这样使用：

```text
使用 $repo-system-design-lab 带我逐步学习这个仓库的 system design。
先只读分析。请先建立仓库地图，再选择最重要的一条链路深入 trace。
所有结论都必须引用源码文件。
```

## 安装到 Claude Code

### 安装到某个项目

把 Claude Code 版本 skills 复制到目标项目：

```bash
mkdir -p /path/to/target-repo/.claude
cp -R claude/skills /path/to/target-repo/.claude/
```

以 Study-Planner 为例：

```bash
git clone https://github.com/Kstheme/Study-Planner.git
cd repo-system-design-skills
mkdir -p ../Study-Planner/.claude
cp -R claude/skills ../Study-Planner/.claude/
```

然后在 Claude Code 里打开目标项目，使用：

```text
使用 $repo-system-design-lab 带我逐步学习这个仓库的 system design。
先只读分析，并先建立架构地图。
```

## 推荐学习方式

不要一上来问“帮我分析整个项目”。更好的方式是分轮学习，每一轮只解决一个层次的问题。

1. **总览**：用 `repo-system-design-lab`
   - 项目解决什么问题？
   - 运行入口在哪里？
   - 有哪些主要模块、外部依赖和核心链路？

2. **架构图**：用 `repo-architecture-mapper`
   - 画分层架构图、运行时图、依赖图、数据所有权图。
   - 解释为什么模块这样拆。

3. **核心链路**：用 `repo-flow-tracer`
   - 从入口追到业务逻辑、存储、外部服务和结果。
   - 关注错误处理、重试、事务、一致性、缓存、异步边界。

4. **优化评审**：用 `repo-design-optimizer`
   - 按性能、可靠性、扩展性、可维护性、可观测性、安全性找问题。
   - 先设计验证方案，再考虑改代码。

5. **主动学习**：用 `repo-design-coach`
   - 一次回答一个问题。
   - 让 Agent 用源码证据纠正你。
   - 形成复习卡和面试式表达。

## 教程：学习 Kstheme/Study-Planner

示例项目：[Kstheme/Study-Planner](https://github.com/Kstheme/Study-Planner)

这个项目很适合作为 system design 学习案例，因为它包含 Streamlit UI、Application Use Case、Domain Model、Agent Workflow、RAG、持久化，以及 Real/Fake 基础设施适配。

### 第 1 轮：仓库总览

```text
使用 $repo-system-design-lab 带我逐步学习 Kstheme/Study-Planner 的 system design。
这一轮只读分析，不要优化，也不要改代码。
请验证 README 和 docs/system-design.md 是否与源码一致，并输出：
1. 项目一句话定位
2. 主要模块和职责
3. 运行入口
4. 外部依赖
5. 最值得深入的 5 条核心链路
所有结论都必须引用源码文件。
```

重点看：

- `study_planner/interfaces/streamlit/app.py`
- `study_planner/application/`
- `study_planner/domain/models.py`
- `study_planner/agents/planner_workflow.py`
- `study_planner/infrastructure/`

### 第 2 轮：架构地图

```text
使用 $repo-architecture-mapper 分析 Kstheme/Study-Planner。
请基于源码输出：
1. 分层架构图
2. 运行时 / 部署图
3. 数据所有权图
4. Fake 模式和 Real 模式切换图
并用源码证据解释每个模块边界。
```

你要重点理解这些分层：

- `interfaces/streamlit`：页面渲染和用户交互。
- `application`：用例编排。
- `domain`：尽量无外部依赖的数据模型。
- `agents`：学习计划生成和重排的 Agent 工作流。
- `infrastructure`：LLM、RAG、数据库、配置等适配器。

### 第 3 轮：学习计划生成链路

```text
使用 $repo-flow-tracer trace “配置学习目标 -> 生成学习计划 -> 保存计划”。
请从 Streamlit 页面开始，一直追到 GenerateStudyPlanUseCase、PlannerWorkflow、Domain Model、校验逻辑和持久化。
输出调用链表、sequence diagram、可靠性说明和有源码依据的设计取舍。
```

### 第 4 轮：Agent Workflow

```text
使用 $repo-flow-tracer 深入分析 PlannerWorkflow。
重点解释 profile、knowledge、resource、planner、critic、output 这些节点如何协作。
请说明 repair loop、Fake/Real LLM 切换、错误处理和 debug trace 的设计。
最后问我 5 个问题检查理解。
```

### 第 5 轮：RAG 链路

```text
使用 $repo-flow-tracer trace “资料上传 -> 解析 -> chunk -> embedding/index -> 检索 -> LLM 回答 -> citation”。
请解释 local services 和 real services 的边界，以及 Milvus、PostgreSQL、LLM 在设计里分别承担什么角色。
```

### 第 6 轮：持久化和状态

```text
使用 $repo-flow-tracer 分析 Study-Planner 的状态和持久化设计。
重点看 Streamlit session_state、StorageService、InMemory repositories、Postgres repositories。
请回答：谁是 source of truth？哪些情况下状态可能不一致？应该如何优化？
```

### 第 7 轮：复盘与重排

```text
使用 $repo-flow-tracer trace “任务完成情况 -> 生成复盘 -> 判断是否需要重排 -> 生成调整计划 -> 保存”。
重点解释如何保护已完成任务、如何校验调整后的计划、哪些失败场景需要处理。
```

### 第 8 轮：系统设计评审

```text
使用 $repo-design-optimizer 对 Study-Planner 做系统设计评审。
先不要改代码。
请从性能、可靠性、可扩展性、可维护性、可观测性、安全性 6 个维度找问题。
每个问题都要包含源码证据、影响、优先级、优化方案和验证方法。
```

### 第 9 轮：安全优化实验

```text
使用 $repo-design-optimizer 为排名最高的 1 个优化点设计安全实验。
请先检查 git 状态。
然后建议 branch 或 worktree 方案，并输出涉及文件、最小有效改动、测试命令、benchmark/verification 和回滚方式。
先不要实现，等我确认。
```

### 第 10 轮：反向教学

```text
使用 $repo-design-coach 考我 Study-Planner 的 system design。
一次只问一个问题。
我回答后，你用源码证据纠正我。
从 Level 1 开始，逐步到 Level 5。
```

## 通用开场 Prompt

对大多数仓库，可以这样开始：

```text
使用 $repo-system-design-lab 把这个仓库当作 system design 案例来学习。
先只读分析。
请先输出有源码依据的架构地图，再推荐 3 条最值得深入 trace 的核心链路。
请区分 Evidence、Inference 和 Open question。
在我明确要求之前，不要优化，也不要改代码。
```

## 使用建议

- 第一轮只读，不要急着优化。
- 要求 Agent 每个架构结论都引用文件和行号。
- 让 Agent 区分 `Evidence`、`Inference` 和 `Open question`。
- 真正改代码前，用 `repo-design-optimizer` 制定 branch 或 worktree 方案。
- 学完后，用 `repo-design-coach` 让 Agent 反过来考你。
