---
name: fe-tailwindcss
description: Use when setting up or reviewing Tailwind CSS v4 styles, especially CSS entry points, semantic theme variables, light and dark mode, shared utilities, or dynamically selected class names.
---

# Tailwind CSS v4 最佳实践

主题变量表达跨组件共享的视觉角色，功能样式放在使用它的模块里。

## 样式归属

- `global.css` 作为入口，放 Tailwind 导入、全站插件、主题和必要的基础样式。主题规模增长时可拆到 `theme.css` 并从入口导入。
- 文章排版和 Shiki 高亮归正文模块，使用 `.prose` 等选择器限定范围。按需启用 `@tailwindcss/typography`。滚动条样式放到目标容器，主题切换的转场放在主题功能模块并尊重 `prefers-reduced-motion`。
- 单独编译的 CSS 模块要用 `@apply` 或项目自定义变体时，用 `@reference` 指向样式入口。读取已有的 CSS 变量可以直接用 `var()`。

## 主题和工具类

- 从页面背景、正文、表面、边框和主强调色起步。次要文字、悬停表面或状态色有多处一致需求时再增加。分类颜色的映射留在使用它的功能模块。
- `:root` 提供浅色默认值，`<html>` 上的 `.dark` 覆盖同一组变量。用顶层 `@theme inline` 将变量映射为 `bg-main`、`text-fore` 等语义工具类。需要单独调整插图等局部样式时用 `dark:`。
- 布局、间距和尺寸直接使用 Tailwind 工具类。跨组件共享且有明确语义的样式用 `@utility`。例如 `surface-border` 管颜色和线型，边的方向与宽度用 `border`、`border-t` 等工具类设置。
- 有限的状态或分类用完整类名做映射，让 Tailwind 扫描到每个候选项。颜色由运行时数据提供时，可把值写入 `--tag-color`，使用固定类名 `bg-[var(--tag-color)]`。

## 最小示例

```css
@import "tailwindcss";

@custom-variant dark (&:where(.dark, .dark *));

@theme inline {
  --color-main: var(--page-bg);
  --color-fore: var(--page-fg);
  --color-surface: var(--surface);
  --color-border: var(--border);
  --color-accent: var(--accent);
}

@layer base {
  :root {
    color-scheme: light;
    --page-bg: #ffffff;
    --page-fg: #171717;
    --surface: #fafafa;
    --border: #737373;
    --accent: #0369a1;
  }

  :root.dark {
    color-scheme: dark;
    --page-bg: #0c0c14;
    --page-fg: #e8e4dd;
    --surface: #161625;
    --border: #64748b;
    --accent: #38bdf8;
  }

  body {
    background-color: var(--page-bg);
    color: var(--page-fg);
  }
}

@utility surface-border {
  @apply border-border border-dashed;
}
```

```html
<article class="surface-border rounded-lg border bg-surface p-4">
  <h2 class="text-fore">文章标题</h2>
  <a class="text-accent underline" href="/articles">查看文章</a>
</article>
```
