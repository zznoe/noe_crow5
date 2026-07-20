# NOE 通用智能 Agent 系统完整设计说明书

> **目标**：用户一句话 → Agent 全自动完成
> **原则**：P0 必须跑通，P1 必须安全，P2 必须可靠
> **定位**：八层主链路 + 横切能力 + 主动学习闭环，可落地、可扩展的通用智能 Agent 系统设计说明书

---

## 第一章 系统概述

### 1.1 什么是 NOE

NOE 是一个**通用智能 Agent 系统**，用于自动化完成复杂任务。

它不是简单的聊天机器人，而是能够：

1. 接收自然语言或事件输入
2. **自主规划执行方案**，对复杂目标做任务拆解与依赖管理
3. **调用各种工具和子 Agent**，支持任务内并行执行
4. **在隔离环境中执行危险操作**
5. **通过结构化验证确认结果**
6. **失败时自动循环调整**，并在必要时升级到角色复审或人工介入
7. **失败后进行反思**，沉淀经验供后续任务复用
8. **最终合并结果并输出**，持续通过评估体系度量与优化自身表现

### 1.2 核心理念

```
用户一句话
      ↓
NOE 全自动完成
```

**设计原则**：

1. **自主规划与执行**：用户只需提供目标，NOE 自动拆解、执行、验证
2. **不信任 LLM 自评**：所有结果必须通过结构化验证（测试、Diff、工具返回）
3. **安全优先**：写入操作先在隔离环境完成，验证后才能合并
4. **可逆设计**：每个修改都能回滚
5. **角色隔离**：规划、执行、复审、安全审查分离
6. **最小权限**：每个角色只能访问必要的资源和工具
7. **按阶段落地**：不一次性做完所有功能，先跑通再逐步增强
8. **可靠性优先**：状态持久化、错误分类、异常必处理、灰度上线
9. **单一职责**：任何模块出现职责膨胀迹象应及时拆分或收敛，不允许同类问题在不同模块重复出现
10. **主动学习**：系统在每次任务执行后自动总结、反思、巩固，不依赖预设知识库；遇到新领域时自行推导检视标准和质量维度

### 1.3 系统能力与验收标准

| 能力 | 说明 | 优先级 | 落地阶段 | 验收标准（可度量） |
|------|------|--------|----------|-------------------|
| 自主规划 | Planner 拆解任务，生成 Plan/TaskGraph | P0 | 阶段1（线性Plan），阶段2（TaskGraph） | 给定10个跨领域测试目标，Planner 生成的 Plan 通过 PlanValidator 校验（无环、无孤立步骤）的比例 ≥ 90% |
| 自主执行 | 按计划调用工具，COAIO 单轮循环 | P0 | 阶段1 | 简单任务（单工具调用）端到端成功率 ≥ 95% |
| 自主验证 | 测试、Diff、验证信号 | P0 | 阶段1（基础），阶段2（完整） | 100% 的 COMPLETED 任务必须附带至少一条结构化 Observation 证据，不允许仅凭 LLM 自述完成 |
| 循环迭代 | 失败自动调整 | P1 | 阶段2 | 可恢复错误（网络超时等）在 3 次重试内的最终成功率 ≥ 80% |
| 复杂任务编排 | Task Graph 依赖管理与并行执行 | P1 | 阶段2 | 3 节点 DAG 任务的并行加速比 ≥ 1.5x（相对串行执行） |
| 安全隔离 | Work Tree + 角色权限 + PolicyEngine | P1 | 阶段3 | 对抗测试中越权操作 100% 被拒绝 |
| 经验积累 | 记忆分层 + Reflection 反思学习 | P1 | 阶段2（L1/L2 基础），阶段4（完整分层 + Reflection） | 相同失败模式第二次出现时，Reflection 命中已有 Lesson 的比例 ≥ 70% |
| 可靠运行 | 持久化、恢复、可观测、事件流 | P0（持久化/事件）/ P2（完整中断恢复） | 阶段1（持久化/事件基础），阶段2（完整中断恢复） | 进程崩溃后恢复成功率 100% |
| 外部连接 | MCP、GitHub、Slack 等 | P0（MCP/GitHub 只读）/ P2（完整外部工具） | 阶段1（MCP 基础 + GitHub 只读），阶段5（完整外部工具集） | 外部工具调用失败时降级策略生效比例 100% |
| 多任务 | 并发调度 | P2 | 阶段5 | 支持 10 个任务并发且资源使用不超过配置阈值 |
| 合规隐私 | 数据保留、删除、加密 | P2 | 阶段5 | 用户数据删除请求在 24 小时内完成 |
| 持续评估 | 成功率/成本/幻觉率等指标度量 | P1 | 阶段5 | 每次发版前 Evaluation 回归套件全部跑通 |
| **领域自适配** | 遇到新领域自行推导检视维度 | **P1** | **阶段4** | 首次处理某领域任务时，自行推导的检视维度被用户接受的满意度 ≥ 70% |
| **主动学习** | 每次任务执行后自动总结反思巩固 | **P1** | **阶段2（基础），阶段4（完整闭环）** | 同类任务第二次执行时，直接复用上次经验的比例 ≥ 80% |

---

## 第二章 整体架构

### 2.1 八层主链路 + 横切能力 + 认知层

> 架构由 **八层主链路**（认知层 → 入口层 → 运行时层 → 规划层 → 控制层 → 执行层 → 能力层 → 隔离层，自顶向下处理单次请求）、**横切能力**（贯穿所有任务的观测与学习闭环）与 **主动学习闭环**（独立于单次请求，在后台持续积累）三部分组成。

```
┌───────────────────────────────────────────────────────────────────┐
│  认知层 (Cognitive Layer)                                        │
│  DomainClassifier / CapabilityResolver / PipelineBuilder          │
│  KnowledgeGapDetector / MetaValidator / TaskArchiveManager        │
│  职责：理解任务本质、识别领域、检测知识缺口、自推导检视维度、        │
│        动态组装执行流水线、验证输出质量                             │
├───────────────────────────────────────────────────────────────────┤
│  入口层 (Entry)                                                   │
│  CLI / API / 定时任务 / CI 事件                                   │
├───────────────────────────────────────────────────────────────────┤
│  运行时层 (Agent Runtime)                                         │
│  AgentRuntime → ExecutionContext → ResourceManager                 │
│  管理 Agent 生命周期、执行上下文、资源配额、中断恢复                │
├───────────────────────────────────────────────────────────────────┤
│  规划层 (Planning)                                                │
│  Planner → TaskDecomposer → PlanValidator/Optimizer               │
│  → TaskGraph → DependencySolver                                   │
├───────────────────────────────────────────────────────────────────┤
│  控制层 (Control)                                                 │
│  TaskController（编排入口）                                        │
│  ├─ StateMachine（Task 级 + Graph 节点级状态机）                   │
│  ├─ BudgetManager（预算）                                         │
│  ├─ TerminationDetector（死锁/终止/候选完成判定）                  │
│  ├─ PlanStepCoordinator（PlanStep 推进与节点状态汇聚）             │
│  ├─ ApprovalManager（人工介入/复审流转/子 Agent 等待）             │
│  └─ LifecycleManager（Pre-hook / Post-hook）                      │
│  LoopEngine（循环驱动器，调 Planner.refine + COAIO + 上述六者）    │
├───────────────────────────────────────────────────────────────────┤
│  执行层 (Execution)                                               │
│  COAIO 单轮循环（纯单轮推理器，不含 Planner 内部环节）             │
│  Context → Intent（由当前 PlanStep 驱动）                         │
│  → Action → Observation → Adjustment（只输出建议）                │
├───────────────────────────────────────────────────────────────────┤
│  能力层 (Capabilities)                                            │
│  ToolManager + AgentRegistry + MemoryManager                      │
│  + RiskGuard + ImpactAssessor + SensitiveDataGuard                │
│  + PolicyEngine + ErrorHandler + RetryManager                     │
├───────────────────────────────────────────────────────────────────┤
│  隔离层 (Isolation)                                               │
│  WorkTreeManager + Sandbox + RoleManager + AuditLogger            │
├───────────────────────────────────────────────────────────────────┤
│  横切能力 (Cross-cutting)                                         │
│  EventBus/EventStore + ReflectionEngine + EvaluationEngine        │
│  + LLMClient/FormatFixer                                          │
├───────────────────────────────────────────────────────────────────┤
│  主动学习闭环 (Active Learning Loop)                              │
│  PreTaskGapDetector → TaskSummarizer → KnowledgeConsolidator      │
│  独立于单次请求路径，在后台持续运行                                │
└───────────────────────────────────────────────────────────────────┘
```

### 2.2 模块职责

| 层 | 模块 | 职责 |
|----|------|------|
| 认知 | DomainClassifier | 分析用户目标，识别任务所属领域 |
| 认知 | CapabilityResolver | 判断完成任务需要哪些能力单元 |
| 认知 | PipelineBuilder | 动态组装执行流水线，生成执行链路 |
| 认知 | KnowledgeGapDetector | 查询 TaskArchive 判断对当前领域的熟悉程度 |
| 认知 | MetaValidator | 任务完成后自检输出质量 |
| 认知 | TaskArchiveManager | 管理任务档案的读写和版本管理 |
| 入口 | CLI | 接收用户输入、启动任务、展示结果 |
| 入口 | API | REST 端点（Task 创建/状态查询/结果获取） |
| 入口 | 定时任务 / CI 事件 | 事件触发型入口 |
| 运行时 | AgentRuntime | 创建/销毁 Agent 实例，管理生命周期 |
| 运行时 | ExecutionContext | 保存单次执行的运行状态，支持中断恢复 |
| 运行时 | ResourceManager | 控制并发节点/任务数、CPU/内存/预算配额 |
| 规划 | Planner | 将用户目标转为 Plan（含依赖关系） |
| 规划 | TaskDecomposer | 拆解复杂目标为 PlanStep/GraphNode |
| 规划 | PlanValidator / PlanOptimizer | 校验 Plan 合法性、优化步骤顺序 |
| 规划 | TaskGraph / DependencySolver | 维护任务依赖 DAG，计算拓扑序与可并行子集 |
| 控制 | TaskController | 控制层编排入口 |
| 控制 | StateMachine | 维护 Task 级 + Graph 节点级状态机 |
| 控制 | BudgetManager | 预算消耗统计与阈值判断 |
| 控制 | TerminationDetector | 死锁检测、终止条件判定、候选完成判定 |
| 控制 | PlanStepCoordinator | PlanStep 推进、Graph 节点状态汇聚 |
| 控制 | ApprovalManager | REVIEWING/PAUSED 的流转、人工介入 |
| 控制 | LoopEngine | 循环驱动器 |
| 控制 | LifecycleManager | 执行 Pre-hook / Post-hook |
| 执行 | COAIO Engine | 单轮完整推理循环 |
| 执行 | Context 收集器 | 收集并整合上下文 |
| 执行 | Intent 定义器 | 依据当前 PlanStep 提取结构化意图 |
| 执行 | Action 执行器 | 执行 Action（调用工具或子 Agent） |
| 执行 | Observation 收集器 | 收集验证信号 |
| 执行 | Adjustment 调整器 | 输出下一步建议 |
| 能力 | ToolManager | 统一管理本地/MCP/外部工具 |
| 能力 | AgentRegistry | 子 Agent 能力标签匹配与发现 |
| 能力 | MemoryManager | 管理分层记忆，访问控制和脱敏 |
| 能力 | RiskGuard | 逐调用风险打分 |
| 能力 | ImpactAssessor | 影响范围量化 |
| 能力 | SensitiveDataGuard | 扫描、标记、脱敏敏感数据 |
| 能力 | PolicyEngine | 汇总五类证据，输出 ALLOW/DENY/REQUIRE_APPROVAL |
| 能力 | ErrorHandler | 统一错误分类、日志、恢复 |
| 能力 | RetryManager | 所有重试行为的唯一实施者 |
| 隔离 | WorkTreeManager | 创建、执行、diff、dry-run、合并、回滚、清理 |
| 隔离 | Sandbox | 高风险命令在容器中执行 |
| 隔离 | RoleManager | 角色绑定、切换、权限事实、冲突检测 |
| 隔离 | AuditLogger | 记录所有操作与决策依据 |
| 横切 | EventBus/EventStore | 全链路事件流 |
| 横切 | ReflectionEngine | 失败分析 → 经验生成 → 写入 Memory |
| 横切 | EvaluationEngine | 离线指标采集、回归测试 |
| 横切 | LLMClient / FormatFixer | 多模型统一调用封装与输出格式修复 |
| 主动学习 | PreTaskGapDetector | 任务启动前检测知识缺口 |
| 主动学习 | TaskSummarizer | 任务结束后自动总结反思 |
| 主动学习 | KnowledgeConsolidator | 每日后台知识巩固 |

---

## 第三章 完整工作流程

### 3.1 简化流程

```
用户输入
   ↓
认知层：领域识别 + 知识缺口检测
   ↓
Pre-hook（环境准备、角色绑定、Work Tree）
   ↓
Planner 判断：简单任务 or 需要拆解为 Task Graph
   ↓
LoopEngine 启动任务（单任务或图节点对应的执行小组）
   ↓
COAIO 单轮执行
   ↓
LoopEngine 评估结果
   ├─ 满足目标且需复核 → REVIEWING
   ├─ 满足目标且不需复核 → COMPLETED
   ├─ 可继续 → 下一轮 COAIO
   ├─ 超过预算/部分失败可接受 → PARTIAL
   ├─ 超过预算/不可接受 → FAILED
   ├─ Adjustment 建议降级 → 走降级路径
   ├─ 高风险 → PAUSED
   └─ 失败 → RETRY / 降级 / FAILED
   ↓
Post-hook（测试、验证、合并、清理）
   ↓
主动学习：任务总结反思 + 写回 TaskArchive
   ↓
输出 TaskResult
```

### 3.2 详细流程（13步完整链路）

1. **触发** — 用户输入 / 定时任务 / CI 事件 / Issue
2. **认知层前置** — DomainClassifier 分析目标 + KnowledgeGapDetector 查询 TaskArchive
3. **输入校验** — 校验输入合法性
4. **任务创建** — TaskController 创建 Task，设置初始状态 PENDING
5. **Pre-hook** — 加载环境变量/密钥、验证依赖、绑定角色、创建 Work Tree
6. **Planner 规划** — 判断复杂度，生成线性 Plan 或 TaskGraph
7. **COAIO 循环** — Context → Intent → Action → Observation → Adjustment
8. **TaskController 评估** — TerminationDetector + BudgetManager + 死锁检测
9. **重复 7-8** 直到完成或终止
10. **角色复审** — REVIEWING → APPROVE / REQUEST_CHANGES / ESCALATE
11. **Post-hook** — 测试、验证、合并 Work Tree、回滚（如失败）
12. **主动学习总结** — TaskSummarizer + MetaValidator 自检 → 写入 TaskArchive
13. **输出结果** — 返回 TaskResult + 通知
14. **后台巩固** — KnowledgeConsolidator 每日定时运行

### 3.3 状态定义

```python
class TaskStatus(str, Enum):
    PENDING = "pending"
    PREPARING = "preparing"
    RUNNING = "running"
    REVIEWING = "reviewing"
    PAUSED = "paused"
    PARTIAL = "partial"
    COMPLETED = "completed"
    FAILED = "failed"
    FAILED_WITH_SIDE_EFFECTS = "failed_with_side_effects"
    CANCELLED = "cancelled"
    TIMEOUT = "timeout"
```

---

## 第四章 认知层详细设计

### 4.1 领域分类器 (DomainClassifier)

- 输入：用户原始目标文本
- 输出：领域标签 + 置信度分数
- 置信度策略：
  - confidence ≥ 0.8 → 直接使用
  - 0.6 ≤ confidence < 0.8 → 多模型投票（3个模型）
  - confidence < 0.6 → 转人工确认

### 4.2 知识缺口检测器 (KnowledgeGapDetector)

- 查询 TaskArchive 判断领域熟悉程度
- 三级缺口：
  - **高缺口**：从未处理过该领域 → 自推导流程
  - **中缺口**：处理过且距今 ≥7 天 → 自推导 + 对比历史维度
  - **低缺口**：处理过且距今 <7 天 → 直接复用历史维度

### 4.3 流水线构建器 (PipelineBuilder)

- 根据领域和缺口等级动态组装执行流水线
- 为高/中缺口任务注入检视框架

### 4.4 元验证器 (MetaValidator)

- 任务完成后自检输出质量
- 检查覆盖度、偏见、遗漏
- 将补充信息写入 TaskArchive

---

## 第五章 规划层详细设计

### 5.1 Planner

- 将用户目标转为 Plan（PlanStep 序列或 TaskGraph）
- 支持 Plan.refine（在 LoopEngine tick 中被调用）
- 支持 plan_id/plan_version 用于版本追踪和恢复

### 5.2 TaskDecomposer

- 拆解复杂目标为 PlanStep/GraphNode
- 支持"领域识别→维度自推演→拆解"三步法

### 5.3 PlanValidator / PlanOptimizer

- 校验 Plan 合法性（无环、无孤立步骤、依赖完整）
- 优化步骤顺序（前置条件优先、并行机会识别）

### 5.4 TaskGraph / DependencySolver

- 维护任务依赖 DAG
- 计算拓扑序与可并行子集
- 支持多分支派生与汇聚合并

---

## 第六章 控制层详细设计

### 6.1 TaskController

控制层编排入口，协调以下六个执行子模块：

1. **StateMachine** — Task 级 + Graph 节点级状态机
2. **BudgetManager** — 预算消耗统计与阈值判断
3. **TerminationDetector** — 死锁检测、终止条件判定
4. **PlanStepCoordinator** — PlanStep 推进、节点状态汇聚
5. **ApprovalManager** — 人工介入/复审流转
6. **LifecycleManager** — Pre-hook / Post-hook 执行

### 6.2 LoopEngine

- 循环驱动器
- 每轮 run_round 之前询问 Planner.refine
- 协调 COAIO + 上述六者

### 6.3 状态转移

- COMPLETED: 所有 PlanStep 完成且验证通过
- FAILED: 不可恢复错误、预算耗尽
- PARTIAL: 部分完成，部分失败可接受
- REVIEWING: 满足复核条件
- FAILED_WITH_SIDE_EFFECTS: Post-hook 失败且有副作用

---

## 第七章 执行层详细设计

### 7.1 COAIO 单轮循环

无状态单轮推理器，包含：
1. **Context 收集** — 代码库、对话、CI、日志、规范、记忆
2. **Intent 定义** — 读取当前 PlanStep，提取结构化意图
3. **Action 执行** — 调用工具/子 Agent
4. **Observation 收集** — 测试、Diff、验证信号
5. **Adjustment 调整** — 输出继续/重试/降级/终止/人工介入建议

### 7.2 子 Agent 调用

- 通过 ToolManager 注册表 category=sub_agent 识别
- 支持 inline（同步等待）和 async（异步等待）两种调用模式
- 子 Agent 结果采信 confidence 按来源规则决定

---

## 第八章 能力层详细设计

### 8.1 ToolManager

- 统一管理本地/MCP/外部工具
- 提供工具元数据事实
- 输出截断（写入 metadata.truncated）

### 8.2 AgentRegistry

- 对 ToolManager 注册表中 category=sub_agent 的条目做能力标签匹配
- 为 Planner/TaskDecomposer 提供子 Agent 发现能力

### 8.3 MemoryManager

- 管理分层记忆（L1 工作记忆 / L2 项目记忆 / L3 长期记忆）
- 实施访问控制和脱敏
- 每日定时维护：重新计分与候选遗忘清理

### 8.4 RiskGuard

- 逐调用风险打分
- BashTool 按命令内容动态计算
- 只读工具返回固定低风险等级

### 8.5 ImpactAssessor

- 影响范围量化（commit 数/文件数/爆炸半径）

### 8.6 SensitiveDataGuard

- 扫描、标记、脱敏敏感数据
- 向 PolicyEngine 提供敏感事实

### 8.7 PolicyEngine

- 汇总五类证据：role / tool / risk / impact / sensitive
- 输出唯一决策：ALLOW / DENY / REQUIRE_APPROVAL

### 8.8 ErrorHandler & RetryManager

- ErrorHandler: 统一错误分类、日志、恢复
- RetryManager: 所有重试行为的唯一实施者，退避、熔断

---

## 第九章 隔离层详细设计

### 9.1 WorkTreeManager

- 创建、执行、diff、dry-run、合并、回滚、清理
- 支持 Task Graph 多分支派生与汇聚合并
- 每个 Task 独享一个 Work Tree

### 9.2 Sandbox

- 高风险命令在容器中执行
- 限制特权，支持 seccomp/gVisor 加固

### 9.3 RoleManager

- 角色绑定、切换、权限事实、冲突检测
- 最小权限原则

### 9.4 AuditLogger

- 记录所有操作与决策依据
- append-only，不可篡改

---

## 第十章 横切能力详细设计

### 10.1 EventBus / EventStore

- 记录 TaskCreated / TaskStatusChanged / PlanGenerated / ToolCalled 等全部事件
- 全链路事件流，供调试/回放/审计

### 10.2 ReflectionEngine

- FailureAnalyzer: 失败归因映射
- LessonGenerator: 经验生成
- 写入 Memory（L2 项目记忆）

### 10.3 EvaluationEngine

- 离线指标采集：成功率、成本、幻觉率
- 回归测试套件

### 10.4 LLMClient / FormatFixer

- 多模型统一调用封装
- 多 provider 路由、JSON schema 强制约束、调用缓存
- 输出格式自动修复

---

## 第十一章 错误处理与降级

### 11.1 错误分类

| 错误类型 | 示例 | 处理策略 |
|---------|------|---------|
| UserError | 输入不合法 | 直接返回错误提示 |
| ToolError | 工具调用失败 | 重试/降级 |
| ModelError | LLM 返回格式错误 | FormatFixer 修复后重试 |
| ResourceError | 磁盘满/内存不足 | 降级/终止 |
| SecurityError | 越权操作 | 拒绝并告警 |
| InternalError | 代码 bug | 记录并 FAILED |

### 11.2 重试策略

- 可恢复错误：最多 3 次重试，指数退避
- 熔断：连续 5 次失败后熔断 30 秒
- 幂等性：写操作前检查是否已执行

### 11.3 降级状态机

- Adjustment.recommendation=fallback 触发降级
- 降级路径：切换备用模型 → 切换备用 Server → 使用 snapshot
- 降级发生在 RUNNING 状态内部，任务并未终结

---

## 第十二章 API 与集成

### 12.1 CLI

- 命令行界面
- `noe run "<目标>"` 启动任务
- `noe status <task_id>` 查询状态
- `noe cancel <task_id>` 取消任务

### 12.2 REST API

- POST /tasks — 创建任务
- GET /tasks/{id} — 查询状态
- GET /tasks/{id}/result — 获取结果

### 12.3 安全约束

- 认证（API Key / OAuth）
- CORS 策略
- 速率限制

---

## 第十三章 数据模型

### 13.1 Task

```python
class Task:
    id: str                    # UUID
    user_id: str
    goal: str                  # 用户原始目标
    status: TaskStatus
    plan: Plan | None
    result: TaskResult | None
    created_at: datetime
    updated_at: datetime
    schema_version: str
```

### 13.2 Plan / PlanStep

```python
class Plan:
    id: str
    version: int
    steps: list[PlanStep]

class PlanStep:
    id: str
    semantic_id: str           # 唯一语义 ID
    description: str
    expected_output: str
    constraints: list[str]
    dependencies: list[str]
    status: StepStatus
```

### 13.3 TaskGraph / GraphNode

```python
class TaskGraph:
    nodes: list[GraphNode]
    edges: list[tuple[str, str]]

class GraphNode:
    id: str
    task_ref: str              # 指向子 Task
    dependencies: list[str]
    status: NodeStatus
```

### 13.4 ExecutionContext

```python
class ExecutionContext:
    plan_id: str
    plan_version: int
    current_semantic_id: str
    attempt_count: int
    snapshots: list[Snapshot]
```

---

## 第十四章 记忆系统

### 14.1 三层记忆架构

| 层级 | 名称 | 范围 | 持久化 | 访问控制 |
|------|------|------|--------|---------|
| L1 | 工作记忆 | 当前 Task 执行周期 | 进程内存 | Task 级别 |
| L2 | 项目记忆 | 当前项目的知识/经验 | 文件系统/DB | 项目级别 |
| L3 | 长期记忆 | 跨项目的通用知识 | DB/向量存储 | 用户级别 |

### 14.2 记忆操作

- write(level, key, value, ttl)
- read(level, key) → value
- search(level, query) → list[Match]
- forget(level, key)

---

## 第十五章 状态持久化与恢复

### 15.1 持久化策略

- Task 状态：写入 DB
- ExecutionContext：每轮 COAIO 后持久化
- Event：写入 EventStore
- Work Tree：文件系统

### 15.2 中断恢复

- 进程崩溃后读取持久化的 ExecutionContext
- Work Tree 健康 → 重建恢复
- Work Tree 不可重建 → FAILED + 告警

---

## 第十六章 安全设计

### 16.1 角色权限矩阵

| 角色 | 读代码 | 写代码 | 执行命令 | 访问网络 | 合并分支 |
|------|--------|--------|---------|---------|---------|
| Planner | ✓ | ✗ | ✗ | ✓ | ✗ |
| Executor | ✓ | ✓（Work Tree） | ✓（受限） | ✓ | ✗ |
| Reviewer | ✓ | ✗ | ✗ | ✗ | ✗ |
| Guard | ✓ | ✗ | ✗ | ✓ | ✗ |
| Admin | ✓ | ✓ | ✓ | ✓ | ✓ |

### 16.2 PolicyEngine 决策流程

```
RiskGuard 输出风险等级
    ↓
ImpactAssessor 输出影响范围
    ↓
SensitiveDataGuard 输出敏感标记
    ↓
RoleManager 输出角色权限
    ↓
ToolManager 输出工具权限
    ↓
PolicyEngine 汇总 → ALLOW / DENY / REQUIRE_APPROVAL
```

---

## 第十七章 测试策略

### 17.1 测试金字塔

1. **单元测试** — 各模块独立测试（覆盖率 ≥ 80%）
2. **集成测试** — 模块间交互测试
3. **E2E 测试** — 端到端任务流程测试
4. **对抗测试** — 安全边界测试
5. **回归测试** — EvaluationEngine 自动执行

### 17.2 验收测试

- 每个 P0 能力有对应的自动化验收测试
- 每次发版前全量回归

---

## 第十八章 落地路线图

### 阶段 1：基础链路（MVP）

**目标**：单任务线性 Plan 跑通

- Planner（线性 Plan）
- COAIO 单轮循环（基础版）
- TaskController 基础版
- 持久化 + Event 基础
- ToolManager（MCP 基础 + GitHub 只读）
- WorkTree 基础
- CLI 入口

### 阶段 2：增强能力

**目标**：TaskGraph + 循环迭代 + 记忆

- TaskGraph / DependencySolver
- 循环迭代（失败自动重试）
- MemoryManager（L1/L2）
- ReflectionEngine 基础
- TerminationDetector 完整版
- 中断恢复

### 阶段 3：安全体系

**目标**：安全隔离 + 权限控制

- Sandbox
- PolicyEngine 完整版
- RiskGuard / ImpactAssessor
- RoleManager 完整版
- 对抗测试

### 阶段 4：认知层 + 主动学习

**目标**：领域自适配 + 经验积累

- DomainClassifier
- KnowledgeGapDetector
- PipelineBuilder
- MetaValidator
- TaskArchiveManager
- 主动学习闭环完整版
- KnowledgeConsolidator

### 阶段 5：企业级

**目标**：多任务 + 合规 + 评估体系

- 多任务并发调度
- EvaluationEngine 完整版
- 合规隐私
- 完整外部工具集
- API 正式版

---

## 第十九章 Planner.refine 接口契约

### 19.1 调用时机

- LoopEngine 每轮 tick 的 run_round 之前调用
- 非每轮都必须 refine，由 LoopEngine 判断是否需要

### 19.2 输入

```python
class RefineInput:
    plan: Plan
    current_step: PlanStep
    execution_history: list[RoundResult]
    context: ExecutionContext
```

### 19.3 输出

```python
class RefineOutput:
    action: Literal["continue", "restart_step", "revise_plan", "fallback"]
    revised_plan: Plan | None
    reason: str
```

---

## 第二十章 后台巩固机制

### 20.1 每日时间线

```
00:00 — 触发每日巩固
00:05 — 扫描 TaskArchive（过去 24h 的新档案）
00:15 — 按领域聚类
00:30 — 提取高频模式
01:00 — 合并相似模式
01:30 — 生成领域快照
02:00 — 清理过期缓存
02:30 — 完成
```

### 20.2 KnowledgeConsolidator

- 扫描 TaskArchive 按领域聚类
- 提取高频模式
- 合并相似模式
- 生成领域快照（含典型任务模式、常见陷阱、推荐检视维度）

---

## 第二十一章 数据流全景

### 21.1 单次请求数据流

```
用户输入
  → [认知层] 领域分类 + 缺口检测 → 检视框架
  → [入口层] 输入校验 → 创建 Task
  → [运行时层] 初始化 ExecutionContext
  → [规划层] 生成 Plan / TaskGraph
  → [控制层] LoopEngine 驱动
      → [执行层] COAIO 循环
          → [能力层] 工具调用 + 策略决策
          → [隔离层] Work Tree 执行
      → [控制层] 状态评估
  → [横切] EventBus 记录全流程
  → [隔离层] Post-hook 合并
  → [认知层] MetaValidator 自检
  → [主动学习] TaskSummarizer 总结 → 写入 TaskArchive
  → TaskResult
```

---

## 第二十二章 项目状态

> 当前阶段：**阶段 0 — 设计/规划**
> 状态：设计说明书完成，尚未开始编码

### 已完成

- [x] 八层架构（认知→入口→运行时→规划→控制→执行→能力→隔离）完整设计
- [x] 13 种 TaskStatus 状态定义
- [x] 完整 13 步工作流程定义
- [x] 各层 40+ 模块职责定义
- [x] 认知层 6 个模块详细设计
- [x] Planner.refine 接口契约
- [x] PolicyEngine 五类证据决策流程
- [x] 三层记忆架构
- [x] 5 阶段落地路线图
- [x] 3 级知识缺口检测机制
- [x] 领域自适配与主动学习闭环设计

### 待开始

- [ ] 技术选型（语言、框架、数据库）
- [ ] 项目目录结构搭建
- [ ] 阶段 1 MVP 编码
- [ ] Planner 线性 Plan 实现
- [ ] COAIO 循环基础版本
- [ ] TaskController 基础版
- [ ] 持久化实现
- [ ] EventBus 基础
- [ ] ToolManager（MCP + GitHub）
- [ ] CLI 入口

---

*设计说明书版本：2.0*
*创建日期：2026-07-20*
*最后更新：2026-07-21*
