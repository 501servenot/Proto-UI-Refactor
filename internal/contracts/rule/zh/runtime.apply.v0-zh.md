# rule.runtime.apply — 评估和 Plan 契约 (v0)

## 目的

本契约定义了 rule 运行时如何针对可观察输入评估 RuleIR 并产生**Plan**。

Rule 运行时不应用样式或改变宿主。

---

## 评估模型 (v0)

给定：

- 一组 RuleIR 声明
- 其依赖的当前可观察值

Rule 运行时执行：

1. 评估每个规则的 `when` 表达式
2. 选择激活的规则
3. 确定性排序激活的规则
4. 按该顺序收集意图操作
5. 连接样式 token
6. 运行语义合并

---

## Plan 输出 (v0)

rule 运行时的输出是 Plan：

```ts
type RulePlanV0 = {
  kind: "style.tokens";
  tokens: string[];
};
```

- `tokens`**必须**是语义合并的
- 空 token 列表表示没有激活的样式意图

---

## 适配器消费

适配器：

- 消费 Plan
- 决定调度和实现策略
- 确保宿主反映最新的 token

Rule 运行时**不得**：

- 调用 feedback 记录器
- 接触宿主
- 调度渲染

---

## 依赖连接 (v0 最小)

- `deps.kind === 'prop'`**必须**连接到 resolved prop 观察
- 依赖更改时，规则**必须**重新评估

State、context 和 event 依赖可能在 v0 测试中被存根，
但依赖**必须**存在于 RuleIR 中。

---

## 不变量

- 评估**必须**是确定性的
- 给定相同的输入，Plan**必须**相同
- 运行时**必须**无副作用
