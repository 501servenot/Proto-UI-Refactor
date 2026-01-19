# WC 适配器契约：提交语义（v0）

## 状态

- 版本：v0
- 目标：`@proto-ui/adapter-web-component`
- 适用于：轻量 DOM + 影子 DOM 模式

## 术语表

- **模板（Template）**：由原型渲染函数生成的平台无关渲染蓝图。
- **提交（Commit）**：将模板物化为宿主 DOM 的适配器操作。
- **宿主根节点（Host root）**：
  - 影子模式：`el.shadowRoot`
  - 轻量模式：自定义元素本身（`el`）
- **自有节点（Owned nodes）**：适配器在上次提交中从模板创建的节点。
- **投影节点（Projected nodes）**（轻量 DOM 插槽）：外部提供的节点（用户子节点）移动到插槽范围内。

## 核心保证（规范性）

### G1. 完全重建（replaceChildren）

适配器必须将提交实现为**完全重建**：

- 每次提交都会替换宿主根节点的所有子节点。
- 适配器在 v0 中不执行增量补丁/差异比较。

理由：v0 优先考虑确定性语义和简洁性。

#### 可观察的影响

- 除非适配器明确重新插入它们（例如轻量 DOM 插槽投影），否则宿主根节点内的任何外部节点都会被移除。
- 直接附加到适配器创建的 DOM 节点的事件处理器在重建后会丢失（除非在下次挂载/更新时由原型逻辑重新附加）。

### G2. DOM 节点生成规则

对于每个模板子节点（TemplateChild）：

- `string | number` 必须成为带有 `String(value)` 的 `Text` 节点。
- `null` 必须不产生任何 DOM 输出。
- 带有 `type: string` 的 `TemplateNode` 必须通过 `document.createElement(type)` 创建相应的元素。

### G3. 保留类型：插槽（影子模式）

在影子模式中，`slot` 必须成为具有原生插槽语义的真实 `<slot>` 元素。

在 v0 中，仅支持**默认插槽**：

- 在模板级别禁止命名插槽（核心契约）。
- 禁止多个插槽（适配器契约）。

### G4. 保留类型：插槽（轻量 DOM）

在轻量 DOM 模式中，`slot` 不得渲染 `<slot>` 元素。
相反，适配器必须将外部节点投影到插槽位置。

#### 投影规则

- 投影源：自定义元素的直接子节点，这些节点不是由适配器拥有的。
- 投影目标：已提交 DOM 树内的插槽位置。
- 投影必须保留节点身份（移动节点，不克隆）。
- 投影必须保留顺序。

#### 插槽限制（v0 不可协商）

- 每次提交最多一个插槽。
- 无命名插槽。
- 无插槽参数。

### G5. 连接后的外部子节点投影（轻量 DOM；MO）

在元素连接后，如果用户代码追加/移除自定义元素的直接子节点：

- 新追加的外部节点必须自动投影到插槽范围内。
- 此行为通过变更观察器（MutationObserver，MO）或等效机制实现。
- 调度由宿主定义；观察器可能在宏任务上交付。

此保证仅适用于当前已提交的模板包含插槽时。

### G6. 样式载体（仅反馈）

模板样式作为**仅反馈**载体支持：

- 如果 TemplateNode 具有 `style.kind === "css"`，适配器必须将内联 `style` 属性设置为 `style.cssText`。
- 如果 TemplateNode 具有 `style.kind === "tw"`，适配器可以忽略，除非配置了解析器。

这不是 CSS 系统；它是 v0 的中间表示（IR）载体。

## 明确的非目标（v0）

- 无增量补丁/差异比较。
- 无模板级别的原型引用组合（参见 `template/no-prototype-composition.v0.md`）。
- 无片段（如果核心类型中存在，适配器可以忽略或拒绝；官方 WC 适配器在 v0 中将其视为不支持）。
- 除样式载体外，无来自 TemplateProps 的属性/属性映射。
- 无来自模板的事件绑定（事件属于原型角色/能力系统，不属于模板）。

## 契约测试映射

以下测试必须存在并保持通过：

### 插槽（轻量 DOM）

- `packages/adapter-web-component/test/contracts/slot-light-dom.v0.contract.test.ts`

### 插槽（影子 DOM）

- `packages/adapter-web-component/test/contracts/slot-shadow-dom.v0.contract.test.ts`（推荐；可能稍后添加）

### 完全重建语义

- `packages/adapter-web-component/test/contracts/commit.full-rebuild.v0.contract.test.ts`

### 样式载体

- `packages/adapter-web-component/test/contracts/template-style.carrier.v0.contract.test.ts`

## 理由（参考性）

Proto UI 优先考虑严格的跨宿主语义。v0 提交选择“重建 + 投影”，因为它：

- 是确定性的，
- 易于推理和调试，
- 保持适配器最小化，
- 避免了一个半生不熟的差异算法，该算法将成为永久的兼容性负担。
