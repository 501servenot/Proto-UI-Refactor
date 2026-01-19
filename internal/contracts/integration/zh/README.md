# 集成契约索引

本目录索引**组合级别的契约测试**，例如：

- props -> style
- state -> style
- context -> style
- event -> effect
- 等等

这些测试验证多个模块是否正确组合。
它们不旨在定义超出引用契约的新语义。

## 命名约定

集成契约测试文件命名：

- `packages/<adapter>/test/contract/<source>-to-<target>.v0.contract.test.ts`

示例：

- `rule.props-to-style.v0.contract.test.ts`
- `rule.state-to-style.v0.contract.test.ts`

## 引用的契约

每个集成契约测试**必须**在文件顶部（作为注释）列出其依赖的契约，
并且**必须**至少可追溯到：

- 一个源契约（例如 props）
- 一个编排契约（例如 rule）
- 一个接收/实现契约（例如 adapter apply-to-host、feedback export）

集成测试**不得**引入引用契约中不存在的新语义规则。

## 当前矩阵 (v0)

- props -> style
  - 依赖于：
    - props: resolve/watch 契约
    - rule: when/then + runtime apply 契约
    - feedback: style merge + export 契约
    - adapter-web-component: feedback.style.apply-to-host 契约
