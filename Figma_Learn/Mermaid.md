

```mermaid
graph LR
    A[Figma Tokens] -->|导出/手动录入| B[代码 Tokens 定义]
    B -->|注入| C[Tailwind Config / CSS Variables]
    A[Figma 组件] -->|视觉/交互规范| D[React 原子组件]
    C -->|样式引用| D
    D -->|展示与测试| E[Storybook 文档]
```