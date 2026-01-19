# Watch Resolved 契约 (v0)

本文档定义了通过以下方式注册的**resolved 级别观察者**的 v0 行为契约：

- `def.props.watch(keys, cb)`
- `def.props.watchAll(cb)`

Resolved 观察者观察**resolved props 快照**（仅声明的 key）。

---

## PROP-V0-3000 范围

本契约涵盖：

- 观察者注册约束（setup-only 在其他地方处理）
- resolved 观察者何时触发
- 如何计算更改的 key
- 回调参数和 `WatchInfo` 语义
- hydration 规则（首次应用不触发）

本契约不涵盖：

- raw 观察者（`watchRaw`、`watchRawAll`）— 参见 watch-raw.v0.md
- 调度（同步/异步）保证， beyond 在 `applyRaw()` 期间被调用

---

## PROP-V0-3100 定义

### Resolved 快照

- 通过 `props.get()` 获取
- 仅包含**声明的 key**
- 永远不包含 `undefined`
- 浅不可变

### 更改检测

- 更改检测使用 `Object.is(prev[key], next[key])`
- 如果 `Object.is` 返回 false，则认为 key 已更改

---

## PROP-V0-3200 Hydration 规则

Resolved 观察者**不得**在运行时/适配器执行的**首次** raw 应用上触发以填充 props。

正式地：

- 在管理器创建后的首次 `applyRaw(...)` 期间：
  - resolved 观察者不触发
  - raw 观察者不触发

后续的 `applyRaw(...)` 调用可能触发观察者。

> 此规则确保初始挂载 / 首次提交不会被 watch 回调污染。

---

## PROP-V0-3300 watchAll(cb)

### 触发条件

`watchAll` **仅在 resolved 快照中至少一个声明的 key 更改时**触发。

- 如果 `changedKeysAll.length === 0`，`watchAll` 不运行。

### 回调参数

`cb(run, next, prev, info)` 其中：

- `run` 是传递给 `applyRaw(nextRaw, run)` 的运行时 RunHandle
- `next` 是应用新 raw props 后的 resolved 快照
- `prev` 是应用新 raw props 前的 resolved 快照
- `info.changedKeysAll` 是所有更改的声明 key 列表
- `info.changedKeysMatched` 等于 `info.changedKeysAll`

---

## PROP-V0-3400 watch(keys, cb)

### Key 约束

- `keys` 必须是非空数组
- 每个 key 必须在注册时在管理器中声明
- （setup-only 限制由运行时 def handle 强制执行）

### 触发条件

`watch(keys)` **仅在 resolved 快照中 `keys` 中至少一个 key 更改时**触发。

- 它不会为未声明 key 的更改触发（这些永远不会存在于 resolved 快照中）。
- 如果只有其他声明的 key 更改但 `keys` 中没有更改，它不会触发。

### 回调参数

`cb(run, next, prev, info)` 其中：

- `info.changedKeysAll` 是所有更改的声明 key 列表
- `info.changedKeysMatched` 是更改的 `keys` 子集

---

## PROP-V0-3500 调用顺序

在触发观察者的 `applyRaw(...)` 调用上：

1. 所有 `watchAll` 回调被评估并可能触发
2. 所有键控 `watch(keys)` 回调被评估并可能触发

在每个组内：

- 回调按注册顺序触发

> v0 不保证两个组之间的稳定交错顺序， beyond 上述序列。

---

## PROP-V0-3600 与解析语义的交互

Resolved 观察者观察应用 v0 解析规则后的 resolved 快照：

- 仅声明的 key 存在
- 规范空值是 `null`
- 值可能来自回退链（prevValid/defaults/decl.default/null）
- 如果回退保持稳定，无效或空的 raw 输入可能不会更改 resolved 值

因此：

- Raw 更改不一定意味着 resolved 更改。
- 观察者基于**resolved 差异**触发，而非 raw 差异。

---

## PROP-V0-3700 无观察者优化（非规范性）

如果没有注册观察者（没有 resolved 观察者且没有 raw 观察者），
管理器可以跳过差异计算和回调调用。

这是实现优化，不影响可观察行为。
