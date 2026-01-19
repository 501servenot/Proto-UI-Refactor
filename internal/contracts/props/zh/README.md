# Props 契约 v0

本目录定义了 Proto UI 中 Props 系统的**v0 行为契约**。

契约描述**运行时必须为真的内容**，而不是系统如何实现。
本目录中的所有保证都被视为**v0 冻结**，并由相应的契约测试覆盖。

---

## 范围

Props v0 契约涵盖：

- 声明合并规则（`define`）
- Raw → resolved 值解析
- 空值 / 无效值处理和回退语义
- Watch 行为（resolved 级别和 raw 级别）

Props v0 **不**涵盖：

- Props 的跨生态系统编码（例如如何通过 HTML 属性传递数组/对象）
- 完整的类型 IR 或模式语言
- 序列化格式或传输保证

---

## 版本策略

- v0 契约在**行为上冻结**
- 可以在 v1+ 中添加新功能，但**v0 行为必须保持可重现**
- 契约测试是行为保证的真相来源

---

## 术语表

### 输入状态（每个 prop key）

- **missing**  
  key 不存在于 raw props 对象上  
  (`Object.prototype.hasOwnProperty.call(raw, key) === false`)

- **provided-empty**  
  key 存在，但值为 `null` 或 `undefined`

- **provided-non-empty**  
  key 存在且值既不是 `null` 也不是 `undefined`

- **invalid**  
  提供的非空值验证失败
  (kind / enum / range / validator)

---

### 规范空值

- **`null` 是 resolved props 中的规范空值**
- `undefined` 永远不会出现在 resolved 快照中

---

### EmptyBehavior

`EmptyBehavior` 控制如何处理空值或无效输入：

- `accept`  
  接受空输入并解析为 `null`

- `fallback`（默认）  
  通过回退链解析

- `error`  
  需要有效的非空回退或抛出

---

### 回退链（有序）

1. 先前的有效值（`prevValid`）
2. 默认值栈（`setDefaults`，最新优先）
3. 声明默认值（`decl.default`）
4. 规范空值（`null`）— 仅在允许时

---

## 类型可移植性说明 (v0)

Props v0 有意使用**弱、可移植的类型语义**。

### 原始类型 (v0 稳定)

- `string`（不区分 char/string）
- `number`（不区分 integer/float）
- `boolean`
- `null`（规范空值）

### 复杂类型

所有非原始值（例如数组、对象、函数）被视为**复杂类型**。

在 v0 中：

- 允许 props 中的复杂值
- 复杂类型的验证是最小的
- 未定义跨生态系统编码或 IR
- 适配器可能以不同方式解释复杂值

这避免了将 Props v0 耦合到 JavaScript/TypeScript 特定的类型系统。

---

## 契约文档

| 区域               | 文档                   | 测试                                   |
| ------------------ | ---------------------- | -------------------------------------- |
| 声明合并           | define-merge.v0.md     | define-merge.v0.contract.test.ts       |
| 解析和回退         | resolve-fallback.v0.md | resolve-fallback.v0.contract.test.ts   |
| Resolved watch     | watch-resolved.v0.md   | watch-resolved.v0.contract.test.ts     |
| Raw watch          | watch-raw.v0.md        | watch-raw.v0.contract.test.ts         |

每个契约部分使用 `PROP-V0-xxxx` 形式的 ID。
