# Rule 契约 (v0)

## 目的

rule 模块将**条件**绑定到**意图声明**。

规则描述：

- **when**: 可解析的、依赖追踪的条件表达式
- **intent**: 受控的、声明式的描述，说明应该激活什么

Rule 本身**不**渲染 UI，也**不**改变宿主状态。
Rule 产生一个**Plan**，由适配器消费。

在 v0 中，rule 存在是为了验证以下最小组合：

- 可观察输入（props，稍后的 state/context/event）
- feedback 样式意图 token（Tailwind 风格子集）
- 适配器端在宿主上实现合并的 token

Rule 有意设计为声明式和面向数据。
它的价值来自可分析性和组合，而非表达能力。

---

## 核心原则 (v0)

- RuleIR 是**纯数据**
- Rule **不**在运行时调用 feedback
- Rule **不**接触宿主或适配器内部
- Rule 运行时评估输入 → 产生 Plan
- 适配器决定**如何以及何时**实现该 Plan

---

## 范围 (v0)

### 包含

- 仅 setup 阶段的规则声明：`def.rule(spec)`
- 带有依赖提取的最小 `WhenExpr` AST
- 受控的 `IntentBuilder`
- RuleIR 生成（纯数据）
- 运行时评估产生样式 token Plan

### 明确排除

- 宿主特定的选择器或伪类
- 任意副作用或作者提供的回调
- 从 rule 直接进行 DOM 或适配器变更
- 超出确定性排序 + 语义合并的跨规则冲突解决
- 超出最小触发门控的持久事件状态

---

## 相关契约

- `feedback/style.use.setup-only.v0`
- `feedback/style.merge.semantic.v0`
- `feedback/style.export.v0`
- `adapter-web-component/feedback.style.apply-to-host.v0`
