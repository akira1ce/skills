# Skills

个人 Agent Skills 仓库，收录可复用的开发规范与示例。

## 技能

| 技能 | 适用场景 |
| --- | --- |
| [fe-react-conventions](./fe-react-conventions/SKILL.md) | React 页面分层、API 数据流、组件接口、状态和副作用。 |
| [fe-uncontrolled-modal](./fe-uncontrolled-modal/SKILL.md) | 非受控弹窗：`open` 和本轮 context 留在组件内，调用方用 `xxxModalRef.current?.handleOpen(context)` 打开。 |
| [fe-zustand](./fe-zustand/SKILL.md) | Zustand v5 的外置 action、Immer 更新、selector 和 `useShallow`。 |
| [fe-tailwindcss](./fe-tailwindcss/SKILL.md) | Tailwind CSS v4 的全局样式入口、语义主题变量、明暗主题和工具类。 |

## 在 Codex 中使用

在目标项目目录运行下面的命令，安装指定技能。

```sh
npx skills add akira1ce/skills --agent codex --skill fe-tailwindcss
```

`--skill '*'` 可安装全部技能。`--global` 可将技能安装到当前用户范围，供各个项目使用。

安装后，可以在 Codex 中明确指定技能。例如输入「`$fe-tailwindcss` 帮我梳理当前项目的样式入口和明暗主题」。

## 新增技能

每个技能放在 `<skill-name>/SKILL.md`。YAML frontmatter 中的 `name` 与目录名一致，`description` 写清适用场景。
