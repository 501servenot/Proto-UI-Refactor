# state.v0.impl-notes.md（实现说明）

> 实现者的非正式说明。非规范性；契约是 `state.v0.md`。

---

## 1) 心智模型

将 state 视为具有以下内容的**已验证槽**：

- 稳定的 `StateId`（内部）
- 必需的 `semantic` 点分隔标签（用于人类 + 冲突 + 下游模块）
- 取决于可见性/访问路径的**能力形状句柄**

State 不是"响应性"；它是"其他系统可以观察的状态机槽"。

---

## 2) 建议的内部数据结构

### 状态记录

在每个组件实例上维护注册表：

- `StateRecord<V>`：

  - `id: StateId`
  - `semantic: string`
  - `spec: StateSpec`
  - `value: V`
  - `provider: { kind: 'prototype'|'hook', name?: string, chain?: string[] }`
  - `visibility: 'private'|'protected'|'public'`（public 通过 expose 派生）
  - `watchers: Set<PrototypeWatcher<V>>`（prototype-side）
  - `subscribers: Set<AppSubscriber<V>>`（app-side）
  - `isNotifying: boolean`
  - `queue: Array<StateNextEvent<V>>`（每个记录或共享队列）

### Watcher vs Subscriber

保持它们分离，因为：

- watcher 回调是 `(run, event)` 并在卸载时自动清理
- subscriber 回调是 `(event)` 且外部拥有，但在断开时自动取消订阅

---

## 3) 阶段守卫集成

你已经有了 `GuardInfo { prototypeName, phase }`。

- `watch(...)` 和 `setDefault(...)` 应该检查：`phase === 'setup'`
- `set(...)` 应该检查：`phase === 'callback'`（你当前的"仅运行时回调"阶段）

这符合你的约定：仅运行时回调第一个参数是 `run`。

---

## 4) Hook 提升（动态上下文）

提升不应依赖于代码结构。使用执行上下文标志：

- 在通过官方 API 安装 hook 期间，运行时为该 setup 执行设置 `ctx.isHookInstall = true`。
- 在 `ctx.isHookInstall === true` 时执行的任何 `def.state.*` 为 hook 调用者产生**protected** 状态。

在 hook setup 内调用的辅助函数仍然看到相同的标志（动态上下文），因此它们自动包含在内。

---

## 5) 语义冲突强制执行

定义状态时：

- 验证语义格式（段 kebab-case，'.' 分隔）
- 检查注册表：如果任何现有记录具有相同的 semantic，抛出 `STATE_SEMANTIC_COLLISION`
- 在错误负载/消息中包含提供者来源 + 链

不要自动前缀 hook 语义；冲突解决属于组件作者。

---

## 6) set / get / 通知管道

### 更改检测

- 如果 `Object.is(prev, next)` 为 true：不执行任何操作（无事件，无映射）。

### 成功更改时

构造 `StateNextEvent`：

- `{ type:'next', prev, next, reason }`

然后：

1. 同步应用 expose 映射（如果已映射；调用 expose 模块 hook）
2. 将通知入队
3. 在重入保护下排空通知

### 重入保护（排队）

一个简单、健壮的模式：

- 如果当前正在传递通知（`isNotifying` 为 true）：

  - 推入 `queue`
  - 返回

- 否则：

  - 设置 `isNotifying = true`
  - 传递当前事件
  - 当队列不为空时：FIFO 弹出并传递
  - 最后设置 `isNotifying = false`

这防止同步嵌套传递，同时仍允许 cb 合法调用 `set()`。

---

## 7) 事件传递

### Prototype-side watchers

- 每个 watcher 在 setup 期间注册，但在回调时调用。
- 签名：`(run, event)`
- 实现需要在传递时访问组件的 `run` 句柄。

### App-side subscribers

- 签名：`(event)`
- 无 run 句柄。
- 不去重：每次 subscribe 调用注册一个记录并返回幂等的 unsubscriber。

---

## 8) 断开 / 卸载清理

组件实例卸载时：

1. 移除所有原型 watchers（它们无论如何都是实例作用域的）。
2. 对于每个 app subscriber：

   - 传递 `{ type:'disconnect', reason:'unmount' }`
   - 移除 subscriber

3. 确保不保留对回调的引用。

跨重新挂载无订阅继承。新实例 => 新句柄/订阅。

---

## 9) State 不定义的内容

- 映射键、序列化格式和宿主表示：这些属于 `expose`。
- 宿主如何响应更改：宿主决定（state 核心不进行更新调度）。

但是，State 确实保证 expose 映射 hook 在 `set()` 内同步调用。

---

## 10) 错误类型

即使你还没有统一的 Error 基类，契约测试需要稳定的类型：

推荐方法：

- 创建设置 `error.code` 的轻量级错误辅助函数
- 使用代码抛出：

  - STATE_PHASE_VIOLATION
  - STATE_SPEC_VIOLATION
  - STATE_SEMANTIC_COLLISION
  - STATE_CAPABILITY_VIOLATION
