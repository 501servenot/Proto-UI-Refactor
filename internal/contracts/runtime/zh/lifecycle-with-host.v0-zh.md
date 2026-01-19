# 运行时生命周期与宿主 (v0)

本文档定义了 Proto UI 在宿主（适配器）上运行时的**运行时生命周期契约**。
它描述了原型作者可以依赖的内容，以及宿主实现（WC/React/Vue 等）可以选择的内容。

> 范围：v0，基于宿主的执行（`executeWithHost`）。
> 非目标：描述 DOM 补丁策略、性能保证或框架特定的调度细节。

---

## 术语

- **Runtime**：调用 `setup`、`render`、生命周期回调并请求宿主提交的 Proto UI 执行器。
- **Host**：实现 `RuntimeHost`（commit + schedule + props 快照）的适配器/平台层。
- **Commit**：宿主将渲染的 `TemplateChildren` 应用到平台视图的时刻。
- **Instance**：在宿主元素/组件内通过一次 `proto.setup(def)` 调用产生的一个"已创建"运行时实例。

---

## 契约：生命周期语义（跨宿主）

以下语义是原型代码可以依赖的**最小保证**。
宿主可以提供更强的保证。

### created

- `created` 回调每个实例运行**一次**。
- 它们在 `setup()` 完成后运行，并在首次 commit 之前运行。
- 原型作者可以：
  - 读取 props/context/state（由宿主提供）
  - 通过提供的 API 注册订阅/监听器
  - 准备不需要已提交视图访问的副作用

**不保证**：

- 在 `created` 时存在任何平台视图节点（即使某些宿主已经可以分配它们）。

### mounted

- `mounted` 回调每个实例运行**一次**，在**首次 commit 之后**。
- 确切时间由**宿主控制**，通过 `host.schedule`。
- `mounted` 旨在表示：_视图和宿主的数据模型在宿主认为安全的时间连接。_

宿主可以调度 mounted：

- 立即
- 在微任务中
- 在宏任务中
- 在框架"下一个 tick"中
- 或其他调度点

原型代码不得假设特定的调度原语。

### update intent

Proto UI 通过 `RunHandle.update()` 暴露 `update()` 意图。

**契约**：

- `update()` 表达_更新意图_。
- 宿主可以批处理/合并/调度提交。
- 原型代码不得依赖在调用 `update()` 后立即同步视图更改。

这反映了常见的宿主组件模型（例如，框架状态更新不一定同步提交）。

### updated

- `updated` 回调在对应于更新周期的宿主 commit **之后**运行。
- 宿主/运行时可以选择将多个更新意图合并为更少的提交。
- 如果更新意图合并为单个提交，`updated` 为该提交运行一次。

**v0 说明**：`updated` 作为生命周期钩子存在，但并非所有适配器都必须暴露频繁触发它的公共 API。
它主要用于内部正确性和未来的补丁/更新策略。

### unmounted

- `unmounted` 回调在宿主确定实例已断开连接/已释放时运行。
- `unmounted` 用于清理在实例生命周期内建立的副作用。
- v0 中没有单独的 `destroy` 回调。原型作者应该将：
  - **mounted** 视为"建立副作用"
  - **unmounted** 视为"释放副作用"

**挂载/卸载频率**：

- 契约不要求实例在所有宿主环境中严格挂载/卸载一次。
- v0 指导：编写副作用使其是幂等的，并且可以安全地重新建立/清理。

---

## 排序约束（跨宿主）

保证以下排序约束：

1. `setup` 发生在任何生命周期回调之前。
2. `created` 发生在首次 `commit` 之前。
3. 首次 `commit` 发生在 `mounted` 之前。
4. 对于更新周期：`commit(update)` 发生在 `updated` 之前。
5. `unmounted` 发生在宿主断开连接/释放实例之后。

---

## 实现说明：v0 executeWithHost 行为

本节记录 `executeWithHost` 的当前 v0 实现。
这**不是**跨宿主契约。

当前行为（v0）：

- Raw props 在 `created` **之前**应用到 props 管理器。
- `created` 在初始 commit 之前运行一次。
- 初始渲染通过 `host.commit(children)` 立即计算并提交。
- `mounted` 通过 `host.schedule(() => ...)` 调度。
- `controller.update()` 在当前运行时实现中触发同步渲染 + `host.commit(...)`，
  然后运行 `updated` 回调。

适配器仍然可以选择以不同方式解释 `RunHandle.update()`（例如，将意图转发到框架调度器），
只要排序约束成立。

---

## 宿主配置文件 (v0)

宿主配置文件是建立在此契约之上的_适配器特定决策_。

- Web Component 适配器：

  - 可以在 `update()` 上同步提交（强于契约）
  - 为 `mounted` 选择特定的调度原语（微任务或宏任务）
  - 实现 Light DOM slot 投影（参见 `adapter-web-component/slot-light-dom.v0.md`）

- React/Vue 适配器（未来）：
  - 可以将 `update()` 纯粹视为意图，并通过框架更新周期调度提交
  - 仍然必须满足排序约束（created-before-first-commit、mounted-after-first-commit 等）

---

## 附录：要测试的内容

为了保持分层清晰：

- 运行时契约测试应该使用模拟宿主来验证**排序约束**和**回调调用规则**。
- 适配器配置文件测试（WC/React/Vue）应该验证平台特定的调度和行为选择。
