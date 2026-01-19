# Watch Raw 契约 (v0)

本文档定义了通过以下方式注册的**raw 级别观察者**的 v0 行为契约：

- `def.props.watchRaw(keys, cb [, options])`
- `def.props.watchRawAll(cb [, options])`

Raw 观察者观察**raw props 对象**（直接的外部输入），
在解析/过滤之前。

Raw watching 是一个**逃生舱口**，在官方原型中不鼓励使用。

---

## PROP-V0-4000 范围

本契约涵盖：

- raw 观察者观察什么
- raw 观察者何时触发
- 如何计算更改的 key
- 回调参数和 `WatchInfo` 语义
- hydration 规则（首次应用不触发）
- raw 观察者发出的警告

本契约不涵盖：

- 适配器如何产生 raw props（attr/property 映射等）
- resolved 观察者（`watch`、`watchAll`）— 参见 watch-resolved.v0.md

---

## PROP-V0-4100 定义

### Raw 快照

- 通过 `props.getRaw()` 获取
- 表示提供给 `applyRaw(nextRaw)` 的确切输入对象
- 浅冻结（对消费者不可变）
- 可能包含：
  - 未声明的 key
  - `undefined` 值
  - 任何 JS 值（包括函数/对象）

### 更改检测

- 更改检测使用 `Object.is(prev[key], next[key])`

---

## PROP-V0-4200 Hydration 规则

Raw 观察者**不得**在管理器创建后的**首次** `applyRaw(...)` 上触发。

正式地：

- 在首次 `applyRaw(...)` 期间：
  - raw 观察者不触发
  - resolved 观察者不触发

后续的 `applyRaw(...)` 调用可能触发 raw 观察者。

---

## PROP-V0-4300 watchRawAll(cb)

### 触发条件

`watchRawAll` **仅在至少一个 raw key 更改时**触发。

- Key 从以下**并集**计算：
  - `Object.keys(prevRaw)`
  - `Object.keys(nextRaw)`

设：

```ts
unionKeys = unique(keys(prevRaw) ∪ keys(nextRaw))
changedKeysAll = { k in unionKeys | Object.is(prevRaw[k], nextRaw[k]) is false }
```

则：

- 如果 `changedKeysAll.length === 0`，`watchRawAll` 不运行。

### 回调参数

`cb(run, nextRaw, prevRaw, info)` 其中：

- `run` 是传递给 `applyRaw(nextRaw, run)` 的运行时 RunHandle
- `nextRaw` 是应用新 raw props 后的 raw 快照
- `prevRaw` 是应用新 raw props 前的 raw 快照
- `info.changedKeysAll` 是 `changedKeysAll`
- `info.changedKeysMatched` 等于 `info.changedKeysAll`

---

## PROP-V0-4400 watchRaw(keys, cb)

### Key 约束

- `keys` 必须是非空数组
- 与 resolved 观察者不同，key **不需要**声明
- （setup-only 限制由运行时 def handle 强制执行）

### 触发条件

`watchRaw(keys)` **仅在 `keys` 中至少一个 key 更改时**触发。

设：

```ts
changedKeysMatched = { k in keys | Object.is(prevRaw[k], nextRaw[k]) is false }
changedKeysAll = 从 unionKeys 计算，如 watchRawAll
```

则：

- 如果 `changedKeysMatched.length === 0`，回调不运行。
- 否则，回调运行，同时提供 `changedKeysAll` 和 `changedKeysMatched`。

### 回调参数

`cb(run, nextRaw, prevRaw, info)` 其中：

- `info.changedKeysAll` 从 unionKeys 计算
- `info.changedKeysMatched` 从提供的 `keys` 计算

---

## PROP-V0-4500 警告和不鼓励

Raw watching 是一个逃生舱口，应在官方原型中避免。

### 警告发出 (v0)

当在触发观察者的 `applyRaw(...)` 调用中评估 raw 观察者时：

- `watchRawAll` 可能记录警告诊断：
  - `[Props] watchRawAll() is an escape hatch; avoid in official prototypes.`
- `watchRaw(keys)` 可能记录警告诊断：
  - `[Props] watchRaw() is an escape hatch; avoid in official prototypes.`

此警告发出由内部 `devWarn` 标志控制。

v0 中的默认行为：

- 对于通过 DefHandle API 注册的 raw 观察者，`devWarn` 默认为 `true`。

> 警告在 apply 调用访问观察者组时记录。
> v0 中不需要去重。

---

## PROP-V0-4600 调用顺序

在触发观察者的 `applyRaw(...)` 调用上：

1. Raw 观察者被评估并可能触发
2. Resolved 观察者被评估并可能触发

在 raw 观察者内：

1. `watchRawAll` 回调首先被评估（可能触发）
2. `watchRaw(keys)` 回调接下来被评估（可能触发）

在每个组内：

- 回调按注册顺序触发

---

## PROP-V0-4700 Raw vs Resolved 语义

Raw 观察者基于**raw 差异**触发，而非 resolved 差异。

因此：

- 不影响 resolved 输出的更改仍可能触发 raw 观察者。
- Resolved 更改总是意味着某些 raw 更改，但 raw 观察者不限于声明的 key。

此逃生舱口存在是为了支持与提供复杂或不透明 props 负载的生态系统集成。

---

## PROP-V0-4800 无观察者优化（非规范性）

如果没有注册观察者，管理器可以跳过差异计算。

这是实现优化，不影响可观察行为。
