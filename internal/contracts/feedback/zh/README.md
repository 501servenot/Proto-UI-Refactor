# Feedback Contracts (v0)

## 1. Purpose

Feedback 模块记录**面向用户的样式意图**。

Feedback **不**决定样式在特定宿主上的实现方式。
它**不**在 CSS、类、属性或变量之间做选择。
它**不**调度渲染或更新。

它的唯一职责是以稳定的、与宿主无关的形式**捕获、合并和导出样式意图**，
供适配器和其他内部模块使用。

在 Proto-UI 中，feedback 被有意限制。
它的价值来自于与其他模块的组合，而非独立的表达能力。

---

## 2. Scope (v0)

### v0 中包含的内容

- `feedback.style`
- 静态样式意图记录
- 样式句柄的语义感知合并
- 为适配器和内部消费者导出合并后的样式意图

### v0 中明确排除的内容

- 动态条件（`when` 表达式）
- 选择器或伪类语法
- 渲染策略决策
- 调度策略或时序保证
- 直接 DOM 操作
- 宿主特定的样式语法

如果某个功能需要了解样式**如何**或**何时**应用，
则它不在 feedback 的范围内，属于适配器或更高级的编排模块。

---

## 3. Separation of Concerns

Feedback 参与更大的组合：

- **State**  
  拥有值，但不定义如何观察它们。

- **Expose**  
  定义状态如何对宿主可见（例如属性、CSS 变量）。
  Expose 是宿主级可观察性的唯一来源。

- **Rule**  
  将条件（`when`）绑定到意图。
  Rule 决定意图**何时**激活。

- **Feedback**  
  记录样式意图，不假设实现策略。
  Feedback 不知道条件、暴露或调度。

- **Adapter**  
  根据宿主能力和暴露情况选择实现策略。
  适配器可以将意图编译为 CSS，或通过命令式更新应用它们。

样式意图是否可以编译为 CSS 是**暴露的后果**，
而不是 feedback 本身的属性。

---

## 4. Design Invariants

所有 feedback 实现和消费 feedback 的适配器都必须遵守
以下不变式。

### Invariant 1 — Semantic Stability

给定相同的样式意图序列，feedback 必须产生相同的
合并结果。

合并必须是确定性的，且独立于宿主行为。

---

### Invariant 2 — Order Preservation

Feedback 不得以反转用户交互相对顺序的方式
重新排序样式意图。

根据语义规则，后续意图可能会覆盖先前的意图，
但意图顺序绝不能因调度或批处理而反转。

---

### Invariant 3 — Host Agnosticism

Feedback 不得编码宿主特定的语法、选择器或实现细节。

任何直接编码实现策略的语法（例如基于选择器的
变体或伪类）都被认为不在 feedback 的范围内。

---

## 5. Intent vs. Implementation

Feedback 记录**存在什么**视觉意图，而不是**如何**实现它。

示例：

- "此组件应显示为禁用状态" 是一个意图。
- "使用 `[data-disabled] { opacity: 0.5 }`" 是一个实现。

实现细节可能稍后由适配器根据
暴露和宿主能力推导出来。

允许在 feedback 中使用实现语法会紧密耦合
组件作者与适配器内部，并使系统不稳定。
此合约明确拒绝这种耦合。

---

## 6. Why Feedback Is Intentionally Limited

Feedback 本身并不具有表达力。

这是有意的。

Feedback 不：

- 响应条件
- 跟踪状态
- 执行更新
- 优化渲染

相反，它作为其他模块
（rule、expose、adapter）可以依赖的**稳定语义锚点**。

Proto-UI 中的表达力来自**组合**，而非单个模块。

---

## 7. Related Contracts

本文档定义了以下合约的概念基础：

- `feedback/style.use.setup-only.v0`
- `feedback/style.merge.semantic.v0`
- `feedback/style.export.v0`
- `adapter-web-component/feedback.style.apply-to-host.v0`

每个合约都细化此处描述的特定边界。
