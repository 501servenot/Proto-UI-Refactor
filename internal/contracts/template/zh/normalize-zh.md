# 模板规范化 (v0)

本契约定义了 Proto UI 如何规范化 `TemplateChildren`。

> 范围：核心模板编写语法规范化（`normalizeChildren`）。
> 非目标：DOM 补丁、适配器提交行为或保留的运行时语义。

---

## 为什么规范化？

Proto UI 模板旨在：

- 平台无关
- 可序列化/可调试
- 跨宿主确定性

规范化使编写语法可预测：

- 数组在定义的策略下扁平化
- `null` 表示"空"
- `undefined` 是非法的（可移植编写）
- 布尔值是非法的（避免宿主特定的真值/假值泄漏）

---

## 类型 (v0)

- `TemplateChild` = `TemplateNode | string | number | null`
- `TemplateChildren` = `TemplateChild | TemplateChild[] | null`

> 注意：`undefined` 有意从编写语法中排除。

---

## 契约：默认规范化策略

**默认**规范化策略是：

- `flatten = "deep"`
- `keepNull = false`

含义：

### 1) `undefined` 输入规范化为 `null`

如果**顶级输入**是 `undefined`，结果是 `null`。

理由：作者可见的规范空值是 `null`。

### 2) `null` 子项默认被视为空（移除）

- 当 `keepNull = false` 时，在子项数组中遇到的任何 `null` 都会被移除。
- 如果所有子项都被移除，最终输出变为 `null`。

### 3) 布尔子项是非法的

如果在任何级别遇到布尔值，规范化抛出。

理由：布尔值经常出现在类似 JSX 的模式中，但它们的含义是宿主依赖的，
并且损害可移植性。使用 `null` 表示空，或完全返回/省略子项。

### 4) `undefined` 子项是非法的

如果 `undefined` 作为子项遇到（不是顶级输入），规范化抛出。

理由：`undefined` 泄漏宿主特定行为并破坏可移植性。

### 5) 数组扁平化

使用 `flatten="deep"`：

- 嵌套数组递归扁平化为单个扁平列表。

使用 `flatten="shallow"`：

- 允许一级数组
- 深度超过 1 的嵌套数组抛出

使用 `flatten="none"`：

- 数组是非法的，规范化抛出

### 6) 结果形状的规范化

处理后：

- 如果输出列表为空 → 返回 `null`
- 如果它恰好包含一个子项 → 返回该子项
- 否则 → 返回子项的扁平数组

---

## 验证边界（重要）

`normalizeChildren` (v0) **不验证**对象子项是否是格式良好的 `TemplateNode`。

它只强制执行编写语法可移植性规则：

- 扁平化策略
- `null` 过滤（除非 `keepNull=true`）
- 对布尔值 / `undefined` 抛出

这意味着作为子项遇到的**任何非 null 对象**可能保留在输出中，即使它不是有效的 `TemplateNode` 形状。

理由：

- Proto UI 针对多个宿主和多种语言运行时。
- 在 v0 中，核心规范化有意保持轻量级。
- 更严格的 `TemplateNode` 验证保留给未来版本或工具。

### 适配器应该做什么

适配器/编译器**必须**将规范化输出视为稳定的输入形状：

- 不要依赖接收嵌套数组（在默认策略下）。
- 不要依赖 `undefined` 的出现。
- 将 `null` 视为规范空子项。
- 如果宿主需要严格的 `TemplateNode` 验证，它应该在提交/编译时验证
  并抛出确定性错误。

---

## 示例（默认策略）

输入 → 输出

- `undefined` → `null`
- `null` → `null`
- `"a"` → `"a"`
- `["a", null, "b"]` → `["a", "b"]`
- `["a", ["b", ["c"]]]` → `["a", "b", "c"]`
- `[null, null]` → `null`

抛出：

- `[true]`
- `["a", undefined]`
- （当 `flatten="shallow"` 时）`["a", ["b", ["c"]]]`
- （当 `flatten="none"` 时）`["a"]`（数组本身非法）

保留对象（v0 边界）：

- `[{}]` → `{}`（不验证为 TemplateNode）
- `[{ type: "div", children: "x" }]` → `{ type: "div", children: "x" }`

---
