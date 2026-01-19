# 模板契约：无原型级组合 (v0)

## 状态

- 版本：v0
- 范围：**Template**（渲染输出语言）
- 适用于：Proto UI 的官方适配器/编译器

## 摘要

在 v0 中，Proto UI**不定义**模板内的原型级组合。
TemplateNode **不得**使用 `PrototypeRef` 作为其 `type`。

组合预期发生在宿主层（React/Vue/WC/Vanilla 等）。

## 必需的适配器行为（规范性）

### 规则

如果适配器遇到 `type` 为 `PrototypeRef` 的 TemplateNode，它**必须**抛出错误。

### 必需的错误签名 (v0)

- 错误消息**必须**恰好为：

`[Template] PrototypeRef is not allowed in Template v0.`

这是必需的，以便契约可以在适配器之间进行机械验证。

### 说明

- 本契约指定**拒绝语义**，而非编写便利性。
  即使高级用户可以通过 `as any` 构造无效的 Template 对象，
  官方适配器**必须**确定性地拒绝它们。
- 适配器**不得**尝试间接"支持" PrototypeRef 组合。

## 理由

Proto UI 是以下之间的分割平面协议：

- **Prototype 生态系统**（组件编写：交互语义），
- 和**适配器/编译器生态系统**（宿主集成）。

原型级组合被有意排除，因为它：

1. 增加了跨宿主的适配器/编译器复杂性，
2. 将 Proto UI 推向类似框架的编写模型，
3. 当 `slot` + `context` + 宿主组合已经覆盖大多数需求时，添加的语义价值很少，
4. 模糊了心智模型：Prototype 是"发明新的宿主元素"。

Proto UI 优先考虑**稳定、严格的语义**而非编写便利性。

## 定义（信息性）

### 允许的 TemplateNode.type (v0)

- `string`（宿主元素标签）
- `ReservedType`（例如 `{ kind: "slot" }`）

### 不允许的 TemplateNode.type (v0)

- `PrototypeRef`
