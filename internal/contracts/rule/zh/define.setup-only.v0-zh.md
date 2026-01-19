# rule.define — 仅 Setup 阶段声明契约 (v0)

## 目的

本契约定义了规则如何**在 setup 期间声明**并编译为 RuleIR。

规则声明是静态的，不得依赖于运行时状态。

---

## API 形状

```ts
def.rule(spec: RuleSpec<Props>): void
```

在 setup 之外调用 `def.rule`**必须抛出**。

---

## RuleSpec (v0)

```ts
type RuleSpec<Props> = {
  label?: string;
  note?: string;

  // 可选的排序键；较大的值稍后应用
  priority?: number;

  when: (w: WhenBuilder<Props>) => WhenExpr<Props>;
  intent: (i: IntentBuilder) => void;
};
```

规则：

- `when`**必须**仅使用 `WhenBuilder` 构造
- `intent`**必须**仅使用 `IntentBuilder` 构造
- RuleSpec**必须**在 setup 期间完全静态
- 运行时闭包不得逃逸到 RuleIR

---

## 编译结果：RuleIR

定义规则**必须**产生 RuleIR 对象：

```ts
type RuleIR<Props> = {
  label?: string;
  note?: string;
  priority?: number;

  deps: RuleDep<Props>[];
  when: WhenExpr<Props>;
  intent: RuleIntent;
};
```

### RuleIR 不变量

- RuleIR**必须**是纯数据
- RuleIR**必须**在原则上可序列化
- RuleIR**不得**包含函数或宿主引用

---

## 排序语义 (v0)

当多个规则激活时：

1. 规则按 `(priority ?? 0)` 排序
2. 平局通过声明顺序解决

意图按照此确定性顺序应用。

冲突解决委托给语义合并。

---

## 错误

以下**必须**同步抛出：

- 在 setup 之外调用 `def.rule`
- 在 `when` 内使用非 builder 值
- 在 `intent` 内使用不支持的操作
