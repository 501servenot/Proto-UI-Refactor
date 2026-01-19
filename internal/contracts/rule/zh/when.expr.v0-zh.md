# rule.when — 条件表达式契约 (v0)

## 目的

本契约定义了规则声明使用的条件语言。

条件是声明式的、可分析的，并且依赖跟踪。

---

## WhenExpr AST (v0)

```ts
type WhenExpr<Props> =
  | { type: "true" }
  | { type: "false" }
  | { type: "eq"; left: WhenValue<Props>; right: WhenLiteral }
  | { type: "not"; expr: WhenExpr<Props> }
  | { type: "all"; exprs: WhenExpr<Props>[] }
  | { type: "any"; exprs: WhenExpr<Props>[] }
  | { type: "happens"; eventType: string };
```

```ts
type WhenValue<Props> =
  | { type: "prop"; key: keyof Props }
  | { type: "state"; id: StateId }
  | { type: "context"; key: ContextKey<any> };

type WhenLiteral = string | number | boolean | null;
```

---

## WhenBuilder 规则

`WhenBuilder` 仅在 setup 阶段可用，且**必须**记录依赖。

```ts
w.prop(key)   -> { kind: "prop", key }
w.state(s)    -> { kind: "state", id: s.id }
w.ctx(key)    -> { kind: "context", key }
w.event(type) -> { kind: "event", type }
```

依赖记录**必须**：

- 完整
- 去重
- 确定性（建议使用首次出现顺序）

---

## eq 语义

- 使用 JS 严格相等（`===`）
- v0 中不进行深度比较

---

## 逻辑操作符

- `all([])` => true
- `any([])` => false
- 评估**必须**遵循逻辑真值表

---

## happens(eventType) — 触发门控

- `happens` 不是稳定的布尔值
- 它在事件发生后的恰好一个评估周期内变为 true
- 之后重置为 false

在 v0 中：

- AST**必须**被接受
- 依赖**必须**被记录
- 运行时**可以**选择暂不执行瞬态意图

---

## 不变量

- 表达式评估**必须**是纯的
- 评估期间无副作用
- 相同的输入**必须**产生相同的结果
