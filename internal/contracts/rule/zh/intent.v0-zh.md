# rule.intent — 受控意图契约 (v0)

## 目的

本契约定义了规则内**唯一允许的意图声明**。

意图描述_应该激活什么_，而不是_如何实现_。

---

## IntentBuilder (v0)

```ts
interface IntentBuilder {
  feedback: {
    style: {
      use(...handles: StyleHandle[]): void;
    };
  };
}
```

规则：

- IntentBuilder 仅用于 setup 阶段
- 它仅用于**记录意图操作**，不用于应用 feedback

---

## RuleIntent (v0)

```ts
type RuleIntent = {
  kind: "ops";
  ops: RuleOp[];
};

type RuleOp = { kind: "feedback.style.use"; handles: StyleHandle[] };
```

- 每个规则**可以**记录多个操作
- 操作顺序**必须**保留

---

## 支持的句柄 (v0)

- 仅允许 Tailwind 风格的 `tw` 句柄
- Token 语法规则遵循 feedback v0 约束

不支持的句柄类型**必须**在编译时抛出。

---

## 无运行时 Feedback 写入

Rule 运行时**不得**调用 `def.feedback.style.use`。

Feedback 仅在 setup 阶段可用，setup 后冻结。
Rule 操作导出的 Plan，而非 feedback 记录器。

---

## 非目标 (v0)

- 任意副作用
- 作者提供的回调
- 宿主特定的实现逻辑

这些关注点属于适配器或未来的 effect 模块。
