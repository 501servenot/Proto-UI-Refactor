# 解析和回退契约 (v0)

本文档定义了如何将 raw props 解析为运行时可见的 props
以及如何处理空值或无效值。

---

## PROP-V0-2000 输入分类

对于每个声明的 prop key，raw 输入被分类为以下状态之一：

- **missing**  
  key 不存在于 raw props 对象上。

- **provided-empty**  
  key 存在，但其值为 `null` 或 `undefined`。

- **provided-non-empty**  
  key 存在且其值既不是 `null` 也不是 `undefined`。

- **invalid**  
  提供的非空值验证失败
  (kind / enum / range / validator)。

---

## PROP-V0-2100 公共运行时 API

### get()

- 返回 resolved props 的快照
- 仅包含**声明的 key**
- 永远不包含 `undefined`
- 快照是浅不可变的

### getRaw()

- 返回提供的 raw props 对象
- 可能包含未声明的 key
- 可能包含 `undefined`

### isProvided(key)

- 如果 key 作为 raw props 的**自有属性**存在，返回 `true`
- 值可能是 `undefined`

---

## PROP-V0-2200 Resolved 输出不变量

- Resolved props **永远不包含 `undefined`**
- 规范空值是 `null`
- 所有声明的 key 始终存在于 resolved 快照中

---

## PROP-V0-2300 EmptyBehavior: `accept`

- `accept` **仅适用于 provided-empty 输入**
- 当输入是 provided-empty 时，resolved 值变为 `null`
- `accept` **不**适用于 missing 输入
- Missing 输入继续遵循回退语义
- 无效的 provided-non-empty 输入**不会**变为 `null`
  并遵循回退或 error 规则

---

## PROP-V0-2400 EmptyBehavior: `fallback`（默认）

当 EmptyBehavior 是 `fallback` 时：

- missing 输入 → 回退
- provided-empty 输入 → 回退
- invalid 输入 → 回退

回退链顺序：

1. 先前的有效值（`prevValid`）
2. 默认值栈（`setDefaults`，最新优先）
3. 声明默认值（`decl.default`）
4. 规范空值（`null`）

---

## PROP-V0-2500 EmptyBehavior: `error`

当 EmptyBehavior 是 `error` 时：

- missing 输入 → error，除非存在有效回退
- provided-empty 输入 → error，除非存在有效回退
- invalid 输入 → error，除非存在有效回退

回退选择规则：

- 仅**非空且有效**的值是可接受的
- 如果不存在此类回退，解析**必须抛出**

---

## PROP-V0-2600 先前的有效值 (`prevValid`)

- `prevValid` 仅记录**非空且有效**的 resolved 值
- `null` 永远不会写入 `prevValid`
- 无效输入不会更新 `prevValid`

---

## PROP-V0-2700 验证语义 (v0)

验证仅应用于 provided-non-empty 输入。

### Kind 检查（最小）

- `boolean` → `typeof v === "boolean"`
- `string` → `typeof v === "string"`
- `number` → `typeof v === "number" && !Number.isNaN(v)`
- `object` → `typeof v === "object"`
- `any` → 始终有效

> `null` 由 EmptyBehavior 处理，永远不会到达 kind 验证。

### enum / range / validator

- enum 失败 → invalid
- range 失败 → invalid
- validator 返回 false 或抛出 → invalid

无效值参与回退或 error 处理，
取决于 EmptyBehavior。

---

## PROP-V0-2800 类型可移植性边界

Props v0 有意避免定义严格的类型系统。

- 验证规则是**最小且宽松的**
- 允许复杂类型但不标准化
- 不保证复杂值如何在不同适配器或平台之间传递

此边界被视为**有意的 v0 限制**。
