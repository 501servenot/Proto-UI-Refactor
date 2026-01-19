# state.v0.md

> 状态：草案 – 实现就绪（契约优先）
> 本契约指定 Proto UI **state**：语义状态槽、可见性、句柄、事件、生命周期和集成。

---

## 0. 范围和非目标

### 0.1 范围

State 提供：

- 具有显式规范和验证的语义状态槽（状态机倾向）。
- `StateId`（内部身份）+ 必需的 `semantic`（人类语义标签）。
- 基于句柄的能力（get/set/watch/subscribe），具有严格的阶段规则。
- `expose` 和 `rule` 的集成点。

### 0.2 非目标

- 状态变更**不得**调度组件更新。
- 实现**不得**从读取（`get()`）进行隐式依赖跟踪。

---

## 1. 术语

- **StateSpec**：结构化类型+约束声明。
- **StateId**：状态槽的内部唯一标识符，在实例内稳定。
- **semantic**：必需的语义标签（参见 §6）。
- **Visibility**：private / protected / public。
- **Prototype-side**：在原型运行时内，具有 `run` 句柄。
- **App-side**：外部消费者，无 `run` 句柄。

### 1.1 Hook 安装上下文

Hook 安装上下文仅在通过官方设施（例如 `defineAsHook`）安装 hook 时存在。
提升决策基于**动态执行上下文**，而非调用站点位置。

---

## 2. 外观：定义 API

状态槽通过 `def.state.*` 定义。

- 每个定义**必须**接受 `semantic: string`。
- 每个定义**必须**记录提供者元数据（来源原型/hook）。
- 每个定义返回一个状态句柄，其可见性取决于上下文（§5）。

支持的规范类别（v0）：

- `bool`
- `enum`（字符串枚举）
- `string`（严格回退）
- `number.range`
- `number.discrete`

---

## 3. 句柄和能力

### 3.1 常见操作

- `get(): V`

  - 在 setup 和 runtime 中允许。
  - **不得**创建订阅或隐式依赖。

- `setDefault(v: V)`

  - 仅 setup 阶段。

- `set(v: V, reason?: StateSetReason)`

  - 仅 runtime 阶段。
  - 当值更改时发出通知（§9）。

- `watch(cb)`

  - 仅 setup 阶段注册；回调在运行时运行。
  - 原型作用域（卸载时自动清理）。

- `subscribe(cb)`

  - 允许在运行时注册（仅 app-side）。
  - 外部作用域；调用者拥有清理；此外，实例断开时自动取消订阅（§10）。

### 3.2 能力矩阵

#### private

- get ✅
- setDefault ✅（仅 setup）
- set ✅（仅 runtime）
- watch ❌
- subscribe ❌

#### protected

- get ✅
- setDefault ✅（仅 setup）
- set ✅（仅 runtime）
- watch ✅（仅 setup 注册；运行时回调；自动清理）
- subscribe ❌

#### public（prototype-side 句柄）

- get ✅
- watch ✅（仅 setup 注册；运行时回调；自动清理）
- set ❌
- subscribe ❌

#### public（app-side 句柄）

- get ✅
- subscribe ✅（允许运行时；不去重；手动清理；断开时自动取消订阅）
- set ❌
- watch ❌

> 规则：`watch` 是原型生命周期作用域；`subscribe` 是外部/app 作用域。它们是不同的句柄形状。

---

## 4. 阶段规则（setup vs runtime）

### 4.1 仅 Setup 阶段 API

- `watch(...)`
- `setDefault(...)`

### 4.2 仅 Runtime 阶段 API

- `set(...)`

### 4.3 强制执行

- 在 runtime 中调用仅 setup 阶段 API**必须**抛出。
- 在 setup 中调用仅 runtime 阶段 API**必须**抛出。

---

## 5. 可见性规则和提升

### 5.1 默认可见性

- 在普通组件 setup 中定义的状态默认是**private**。

### 5.2 Hook 提升

- 如果状态在 hook 安装上下文下定义，它**必须**被视为对 hook 调用者的**protected**。

### 5.3 公共状态

- 状态**不得**仅通过定义变为 public。
- 只有 `expose(state)`（或等效方法）可以产生公共状态。

### 5.4 写保护

- App-side 消费者**不得**通过任何合法路径获得可写句柄。

---

## 6. semantic 格式和冲突规则

### 6.1 semantic 格式

- `semantic` 是必需的。
- `semantic` 是段的点分隔路径：`seg1.seg2.seg3`。
- 每个段**必须**是 `kebab-case`（`[a-z0-9]+(-[a-z0-9]+)*`）。
- `.` 是唯一的段分隔符。

### 6.2 冲突域

冲突检查适用于单个组件实例的状态注册表，包括：

- 本地状态
- hook 注入的状态（传递地）

### 6.3 冲突策略

- 具有相同 `semantic` 的两个不同状态槽**必须**在 setup 期间快速失败（抛出）。
- Hook**不得**自动前缀语义以避免冲突。
- 解决语义冲突是**组件作者的责任**（例如，选择不同的 hook、重命名语义，或以其他方式避免冲突）。

### 6.4 诊断要求

抛出的错误**必须**包括：

- 冲突的 `semantic`
- 来源/提供者信息（哪个 hook/原型引入了它）
- 最小提供者链（谁引入了它）

---

## 7. 规范语义和值域

### 7.1 值域

- 状态值**不得**为 `null` 或 `undefined`。
- 值**必须**满足其声明的规范；无效值**必须**抛出。

### 7.2 bool

- 值必须是布尔值。

### 7.3 enum（字符串）

- `options: readonly string[]` 是必需的。
- `options` 之外的值必须抛出。

### 7.4 string（严格回退）

- `options: readonly string[]` 是必需的。
- `options` 之外的值必须抛出。

> 非规范性：`string` 是不鼓励的回退；严格性是有意的摩擦。

### 7.5 number.range

- 字段：`min`、`max`、`clamp?: boolean`
- 如果 clamp=true：限制超出范围的值。
- 否则：超出范围必须抛出。

### 7.6 number.discrete

- 字段：`options?`、`min?`、`max?`、`step?`
- 优先级：

  - 如果 `options` 存在，它是权威的；`options` 中的值即使超出 `min/max/step` 也有效。
  - 如果没有 `options`，`min/max/step` 定义有效性；无效值必须抛出。

---

## 8. 事件和回调

### 8.1 Set reason

- `set(v, reason?)` 可以携带 reason。
- Reason 对 state 核心是不透明的；它们按原样传递给观察者/订阅者。

`StateSetReason` 有意宽松：

- `type StateSetReason = unknown`

### 8.2 事件联合 (v0)

`StateEvent<V> = StateNextEvent<V> | StateDisconnectEvent`

- `StateNextEvent<V>`：

  - `type: 'next'`
  - `next: V`
  - `prev: V`
  - `reason?: StateSetReason`

- `StateDisconnectEvent`：

  - `type: 'disconnect'`
  - `reason: DisconnectReason`

### 8.3 Prototype-side watch 回调签名

原型运行时回调**必须**将 `run` 作为第一个参数。

- `watch(cb)` 注册：

  - `cb: (run, e: StateEvent<V>) => void`

### 8.4 App-side subscribe 回调签名

外部回调没有 `run` 句柄：

- `subscribe(cb)` 注册：

  - `cb: (e: StateEvent<V>) => void`

---

## 9. 通知语义

### 9.1 何时触发通知

- `watch/subscribe` 回调**仅在值更改时**触发。
- 更改检测**必须**使用 `Object.is(prev, next)`。

  - 如果 `Object.is(prev, next)` 为 true，则不发出 `next` 事件。

### 9.2 无合并/无合并

- 对于一系列值更改，每次成功的更改恰好发出一个 `next` 事件。
- 实现**不得**将多个更改合并为一个事件。

### 9.3 重入

如果回调在通知传递期间触发额外的 `set(...)`：

- 值更改立即应用（`get()` 反映最新值）。
- 实现**不得**同步传递嵌套通知。
- 其他通知**必须**排队，并在当前传递完成后传递（FIFO）。

---

## 10. 生命周期和资源管理

### 10.1 Prototype-side watch 清理

- Prototype-side 观察者**必须**在组件卸载时自动清理。

### 10.2 App-side subscribe 规则

- `subscribe`**不得**去重回调。

  - 每次调用创建一个不同的订阅记录。

- `unsubscribe()`**必须**是幂等的。

### 10.3 断开行为

订阅在 v0 中是实例绑定的。

当源组件实例断开连接/卸载时，实现**必须**：

1. 自动取消订阅该实例的所有 app-side 订阅
2. 向每个订阅者传递最终的 `{ type:'disconnect', reason }` 事件
3. 释放回调引用（不保留）

`DisconnectReason` (v0)：

- `unmount`

无订阅继承：

- 重新挂载组件**不得**重新附加先前的订阅。

---

## 11. Expose 集成

### 11.1 所有权

- 映射配置属于 `expose`，而非 `state`。
- State 契约不定义映射目标或序列化格式。

### 11.2 映射时序

如果公共状态由 expose 映射：

- 映射副作用**必须**在 `set(...)` 内同步应用（在返回之前）。
- 这不会调度组件更新。

---

## 12. 错误模型

实现**必须**为以下情况抛出：

- 阶段违反
- 规范违反
- 语义冲突
- 非法能力访问（例如，设置公共状态）

### 12.1 错误类型（最低要求）

错误**必须**可通过类型或代码区分。
至少，实现必须提供以下之一：

- `error.code` 字符串，或
- 每个类别的稳定错误类/类型。

推荐代码（v0）：

- `STATE_PHASE_VIOLATION`
- `STATE_SPEC_VIOLATION`
- `STATE_SEMANTIC_COLLISION`
- `STATE_CAPABILITY_VIOLATION`

---

## 13. 契约测试（最低覆盖清单）

实现必须验证：

1. 所有类别的规范验证（有效/无效）。
2. setup/runtime API 的阶段强制执行。
3. Hook 提升：在 hook 安装上下文中 private → protected。
4. 语义冲突检测 + 提供者诊断。
5. 通知语义：

   - 仅在更改时（Object.is）
   - 无合并
   - prev/next + reason 暴露
   - 重入排队

6. Prototype-side watch 在卸载时自动清理。
7. App-side subscribe：

   - 不去重
   - unsubscribe 幂等
   - 断开发出最终事件 + 释放回调

8. Expose 映射时序：在 `set(...)` 内同步。
