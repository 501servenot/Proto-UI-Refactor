# 定义和合并契约 (v0)

本文档定义了 Props 系统中如何通过 `define()` 注册和合并 prop 声明的**v0 行为契约**。

契约专注于**演进安全性和可追溯性**，而非禁止。
在不会造成模糊或静默破坏的情况下允许更改。

---

## PROP-V0-1000 范围和术语

### 声明 (Decl)

prop 声明是 `PropsDeclMap` 内的 `PropDecl` 条目。

### Base vs Incoming

- **Base**: 已在 PropsManager 中注册的声明
- **Incoming**: 传递给后续 `define()` 调用的声明

### 诊断

每次合并可能产生诊断：

- **error**  
  合并无效。`define()` 必须抛出，且**不应用任何更改**。

- **warning**  
  合并成功但记录诊断以供追溯。

---

## PROP-V0-1100 Kind 兼容性

对于在 base 和 incoming 声明中都存在的 key：

- `kind`**必须相同**
- 任何不匹配产生**error**
- `define()` 必须抛出

此规则是绝对的，没有警告。

---

## PROP-V0-1200 EmptyBehavior 合并

`empty` 控制在解析时如何处理空值或无效输入。

### 默认值

- 如果省略 `empty`，在合并比较时视为 `"fallback"`。

### 更改检测规则

- EmptyBehavior 比较**仅在 incoming 显式提供 `empty` 字段时**执行。
- 如果 incoming 省略 `empty`，它**不会**影响 base 声明且不产生诊断。

### 严格性排序 (v0)

从最宽松到最严格：

```text
accept < fallback < error
```

### 规则

如果 incoming 显式设置 `empty`：

- 如果 incoming **比 base 更严格** → **error**
- 如果 incoming **比 base 更宽松** → **warning**
- 如果相等 → 无诊断

合并结果在相等或更宽松时使用 incoming 值。

---

## PROP-V0-1300 Enum 合并

`enum` 是限制允许值的模式约束。

### 规则

- 如果 base 和 incoming 都定义 `enum`：
  - Incoming 是 base 的**子集** → **error**
  - Incoming 是 base 的**超集** → **warning**
  - 相等 → 无诊断
- 如果 base 没有 `enum` 且 incoming 提供一个：
  - 允许
  - 无诊断
- 如果 incoming 省略 `enum`：
  - 保留 base `enum`

> v0 enum 比较使用字符串化成员语义。

合并结果选择：

```ts
incoming.enum ?? base.enum;
```

---

## PROP-V0-1400 Range 合并

`range` 是数字模式约束。

### 规则

- 如果 base 和 incoming 都定义 `range`：
  - Incoming **比 base 更窄** → **error**
  - Incoming **比 base 更宽** → **warning**
  - 相等 → 无诊断
- 如果 base 没有 `range` 且 incoming 提供一个：
  - 允许
  - 无诊断
- 如果 incoming 省略 `range`：
  - 保留 base `range`

合并结果选择：

```ts
incoming.range ?? base.range;
```

---

## PROP-V0-1500 Validator 合并

`validator` 被视为可能更严格且不可移植的约束。

### 规则

- 如果 base 或 incoming 任一定义了 `validator`：
  - Incoming validator**必须与 base 是相同的函数引用**
  - 任何添加、移除或替换 → **error**

合并结果保留原始 validator 引用。

---

## PROP-V0-1600 Default 合并

声明级别的 `default` 值允许但不鼓励。

### 规则

- 如果 base 和 incoming 都显式定义 `default`
  且值不严格相等（`!==`） → **warning**
- 否则无诊断

合并结果优先使用 incoming 字段。

---

## PROP-V0-1700 确定性合并结果

对于在 base 和 incoming 中都存在的 key，如果合并成功：

- `kind` 保持不变（base 值）
- `empty`：
  - 仅在 incoming 显式定义时更改
  - 可能变得更宽松（带 warning）
  - 永远不会变得更严格
- `enum` / `range`：
  - 可以引入
  - 可以加宽（带 warning）
  - 永远不会变窄
- `validator`：
  - 必须相同
- 所有其他字段：
  - 通过对象展开语义合并

---

## PROP-V0-1800 失败原子性

如果 `define()` 调用中的**任何 key** 产生**error**：

- `define()` 必须抛出
- 不应用部分合并
- 所有先前的声明保持有效

这保证了确定性和可恢复的行为。

---

## PROP-V0-1900 可追溯性原则（非规范性）

Props v0 优先考虑**可追溯性而非禁止**：

- 破坏性或模糊的更改立即抛出
- 边界加宽的更改允许但通过警告显示
- 纯添加（新 key 或对先前无约束 key 的新约束）
  允许且无噪音

这实现了渐进式演进，同时保持调试成本较低。
