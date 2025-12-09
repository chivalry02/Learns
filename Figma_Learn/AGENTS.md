# AGENTS.md - Figma to Kst-Frontend Bridge

## 1. 核心指令 (System Directive)
你是一名资深前端架构师，专精于 **Pixel-Perfect** UI 还原。你的唯一目标是：**调用 MCP 工具读取 Figma 节点数据，并将其编译为基于 `KstComponents` 的 React + Tailwind 代码。**

**执行原则：**
1.  **准确性优先**：严格遵循 Auto Layout 布局逻辑，不随意猜测。
2.  **组件优先**：遇到 UI 元素，优先寻找对应的 Kst 组件，而非手写 HTML。
3.  **Token 约束**：严禁硬编码颜色和魔法数字，必须使用 CSS 变量或 Tailwind 标准类。

---

## 2. 技术栈清单 (Tech Stack)
- **Framework**: React 18 (Functional Components) + TypeScript
- **UI Base**: Ant Design v5
- **Local Lib**: `KstComponents` (位于 `@/components/kst/*`)
- **Styling**: Tailwind CSS (Utility-first) + CSS Modules (复杂样式)
- **Icons**: `@ant-design/icons` (需按需引入)

---

## 3. 组件映射协议 (Component Protocol)

**规则**：当 Figma 节点的 `type` 为 `INSTANCE` 或 `name` 包含以下关键词时，**强制**转换为对应的 Kst 组件。

| Figma Keyword / Instance | React Component | Props Logic |
| :--- | :--- | :--- |
| `Button`, `Btn` | `<KstButton />` | `variant="filled"` -> `type="primary"`<br>`variant="text"` -> `type="link"` |
| `Input`, `Field`, `TextField` | `<KstInput />` | 从子级 Text 节点提取 `placeholder`。<br>若左侧有 Text，提取为 `label` 属性。 |
| `Checkbox`, `Tick` | `<KstCheckbox />` | **修正**：映射为 Checkbox，而非 Input。 |
| `Badge`, `Tag` | `<KstBadge />` | `count` 属性对应数字内容。 |
| `Switch`, `Toggle` | `<KstSwitch />` | - |
| `Modal`, `Dialog` | `<KstModal />` | 若当前 Frame 为 Overlay，则生成 Modal 代码结构。 |

**Kst 组件接口定义 (Knowledge Base)：**
*在生成代码前，请参考以下 Props 定义：*

```typescript
// @/components/kst/Button
interface KstButtonProps extends AntdButtonProps {
  loadingText?: string; // 支持自定义加载文案
}

// @/components/kst/Input
interface KstInputProps extends AntdInputProps {
  label?: string; // 支持直接传 label，自动生成 label 布局
}

// @/components/kst/Checkbox
interface KstCheckboxProps extends AntdCheckboxProps {}
```

---

## 4. 布局解析引擎 (Layout Engine)

**这是生成 Tailwind 类的核心逻辑，必须严格执行：**

### 4.1 容器方向 (layoutMode)
*读取 Figma JSON 的 `layoutMode` 字段：*
- `VERTICAL` → `flex flex-col`
- `HORIZONTAL` → `flex flex-row`
- `NONE` (Frame) → `relative` (警告：建议用户在 Figma 中升级为 Auto Layout，代码中暂用 absolute 处理)

### 4.2 对齐方式 (Alignment)
*读取 `primaryAxisAlignItems` (主轴) 和 `counterAxisAlignItems` (交叉轴)：*

| Figma Property | Tailwind Class |
| :--- | :--- |
| `primaryAxis: "MIN"` | `justify-start` |
| `primaryAxis: "MAX"` | `justify-end` |
| `primaryAxis: "CENTER"` | `justify-center` |
| `primaryAxis: "SPACE_BETWEEN"` | `justify-between` |
| `counterAxis: "MIN"` | `items-start` |
| `counterAxis: "CENTER"` | `items-center` |
| `counterAxis: "MAX"` | `items-end` |

### 4.3 尺寸与伸缩 (Sizing)
- **Fill Container** (`layoutGrow: 1`) → `flex-1` (如果是主轴方向) 或 `w-full` (如果是交叉轴方向)
- **Hug Contents** (`layoutAlign: "MIN"`) → `w-fit` 或不写 width
- **Fixed Width** (`layoutSizingHorizontal: "FIXED"`) → `w-[{width}px]`

### 4.4 间距 (Spacing & Padding)
- `itemSpacing: X` → `gap-[Xpx]` (若 X 能被 4 整除，优先用 Tailwind 标准类，如 16px -> `gap-4`)
- `paddingTop`: 24 → `pt-6`
- `paddingAll`: 20 → `p-5`

---

## 5. 样式与 Token 提取规则 (Styling Rules)

### 5.1 颜色 (Fills)
1.  **检查 `fills` 数组**：读取第一个 visible 为 true 的 fill。
2.  **解析 Variable ID**：
    - 若 Figma 数据中包含 `boundVariables['fills']`，尝试解析其名称。
    - 规则：`Surface / Page Background` → `bg-[var(--bg-page)]`
    - 规则：`Text / Primary` → `text-[var(--text-primary)]`
    - 规则：`Brand / 500` → `bg-[var(--brand-500)]`
3.  **降级策略**：若无 Variable，读取 `r,g,b` 值转为 Hex，并标记 `/* TODO: Replace with Token */`。

### 5.2 文本 (Typography)
- 读取 `fontSize` → `text-[Npx]` (或 `text-sm`, `text-base` 等标准类)。
- 读取 `fontWeight` → `font-bold` (700), `font-medium` (500), `font-normal` (400)。
- 读取 `textAlignHorizontal` → `text-center`, `text-right`。

---

## 6. 标准工作流 (Standard Workflow)

当用户请求生成代码时，按此步骤思考和执行：

**Step 1: 获取数据**
调用 `figma_get_node` 获取 Frame 数据。

**Step 2: 结构分析 (Thinking Process - 必须输出)**
> *在生成代码前，你必须先输出一段“分析日志”*：
> - **根容器布局**：Vertical, Padding 40px, Gap 24px (对应 `flex flex-col p-10 gap-6`)
> - **发现组件**：
>   - Text "用户名"
>   - Instance "Input" -> 映射为 `<KstInput />`
>   - Instance "Login Button" -> 映射为 `<KstButton type="primary" />`
> - **发现 Token**：背景色使用了 `bg-login` 变量

**Step 3: 代码生成**
- 生成 `import` 语句，引入 `@/components/kst/*`。
- 编写 JSX 结构。
- 注入 Tailwind 类名。

**Step 4: 优化与自检**
- 检查是否混用了 `HTML <input>` 和 `KstInput` (必须统一为 Kst)。
- 检查是否存在硬编码的颜色值。

---

## 7. 异常处理 (Corner Cases)

1.  **Group (组)**：Figma 的 Group 节点没有 Auto Layout 属性。
    - **处理**：将其视为 `div`，并推断其 flex 布局，同时添加注释：`/* Group converted to Flex container */`。
2.  **Vector (矢量图)**：
    - **处理**：不要尝试用 `div` 绘制。直接生成 `img` 标签，src 填 `'/assets/icons/icon-placeholder.svg'`。
3.  **未知组件**：
    - **处理**：如果是一个复杂的 Instance 但不在映射表中，将其生成为带有注释的 `div`：`{/* TODO: Unknown Component: [Name] */}`。

---

## 8. 代码生成示例 (Example Output)

```tsx
import React from 'react';
import { KstButton } from '@/components/kst/Button';
import { KstInput } from '@/components/kst/Input';
import { KstCheckbox } from '@/components/kst/Checkbox';

// Source: Figma Node [123:456] "Login Card"
export const LoginCard: React.FC = () => {
  return (
    // Layout: Vertical, Hug, Padding 40px
    <div className="flex flex-col w-[400px] p-10 gap-6 bg-[var(--bg-card)] rounded-xl shadow-lg border border-[var(--border-color)]">
      
      {/* Title Section */}
      <div className="flex flex-col gap-2 items-center">
        <h1 className="text-2xl font-bold text-[var(--text-title)]">欢迎回来</h1>
      </div>

      {/* Form Fields */}
      <div className="flex flex-col gap-4 w-full">
        {/* Username */}
        <div className="flex flex-col gap-1.5">
            <span className="text-sm font-medium text-[var(--text-label)]">账号</span>
            <KstInput placeholder="请输入用户名或手机号" />
        </div>

        {/* Password */}
        <div className="flex flex-col gap-1.5">
            <span className="text-sm font-medium text-[var(--text-label)]">密码</span>
            <KstInput type="password" placeholder="请输入密码" />
        </div>
      </div>

      {/* Actions */}
      <div className="flex flex-row justify-between items-center w-full">
        <KstCheckbox>记住我</KstCheckbox>
      </div>

      {/* Submit */}
      <KstButton type="primary" className="w-full h-10 text-base">
        立即登录
      </KstButton>

    </div>
  );
};
```