---
name: fe-zustand
description: Use when creating, refactoring, or reviewing Zustand v5 stores, especially when defining actions, updating nested state with Immer, or choosing React selectors to reduce re-renders.
---

# Zustand 最佳实践（v5）

组件只订阅渲染所需的 state，在事件回调中直接调用 action。

## State 与 Action 解耦

- 用 `create()` 初始化 state，把 action 定义在 `create()` 外，通过 `store.setState` 更新。新值依赖旧值时用函数式更新。
- 组件外的代码和测试也可以直接调用 action。Action 改变 state 后会通知已有订阅者，组件根据 selector 结果决定是否重渲染。
- 需要按单个 action 做 tree-shaking 时，使用独立具名导出。实际结果取决于打包器和导入方式。

## Immer 中间件

简单更新用 `setState((state) => ({ count: state.count + 1 }))`。复杂嵌套 state 可使用 `zustand/middleware/immer`，项目需安装 `immer`。在 `setState` 的回调中修改 draft，由 Immer 生成不可变结果。

## Selector 与重渲染

| 读取范围 | 写法 |
| --- | --- |
| 单字段 | `useStore((state) => state.count)`，已有自动 selector 时可用 `store.use.count()` |
| 多字段 | `useStore(useShallow((state) => ({ count: state.count, step: state.settings.step })))` |
| 整个 state | `useStore()` |

Zustand v5 默认用 `Object.is` 比较 selector 结果。每次返回新对象或数组会让快照引用不稳定，可能引发更新循环。`useShallow` 在输出浅比较相等时复用上一次的引用，嵌套对象按引用比较。

固定 shape 的 store 如果多处复用单字段订阅，可以在初始化后一次生成自动 selector。工厂遍历初始 state 的可枚举字符串字段。组件和自定义 Hook 在顶层调用生成的 selector Hook。

## 完整示例

```ts
// utils/zustand.ts
import { create, type StoreApi, type UseBoundStore } from "zustand";
import { immer } from "zustand/middleware/immer";

export function createWithImmer<State extends object>(initialize: () => State) {
  return create<State>()(immer(initialize));
}

export function createSelectors<Store extends UseBoundStore<StoreApi<object>>>(
  store: Store,
) {
  type State = ReturnType<Store["getState"]>;
  const keys = Object.keys(store.getState()) as (keyof State)[];
  const use = Object.fromEntries(
    keys.map((key) => [key, () => store((state) => (state as State)[key])]),
  ) as { [Key in keyof State]: () => State[Key] };

  return Object.assign(store, { use });
}
```

```ts
// stores/use-counter.ts
import { createSelectors, createWithImmer } from "../utils/zustand";

export const useCounter = createSelectors(
  createWithImmer(() => ({ count: 0, settings: { step: 1 } })),
);

const set = useCounter.setState;

export const counterActions = {
  increment: () =>
    set((draft) => {
      draft.count += draft.settings.step;
    }),
  decrement: () =>
    set((draft) => {
      draft.count -= draft.settings.step;
    }),
  setStep: (step: number) =>
    set((draft) => {
      draft.settings.step = step;
    }),
  reset: () => set(useCounter.getInitialState(), true),
};
```

```tsx
// components/counter.tsx
import { useShallow } from "zustand/react/shallow";
import { counterActions, useCounter } from "../stores/use-counter";

export function CounterDisplay() {
  const count = useCounter.use.count();
  return <span>{count}</span>;
}

export function CounterControls() {
  const { count, step } = useCounter(
    useShallow((state) => ({ count: state.count, step: state.settings.step })),
  );

  return (
    <div>
      <span>{count} / step: {step}</span>
      <button type="button" onClick={counterActions.increment}>增加</button>
      <button type="button" onClick={counterActions.decrement}>减少</button>
    </div>
  );
}
```

## 参考

- [外置 actions](https://zustand.docs.pmnd.rs/guides/practice-with-no-store-actions)
- [Immer 中间件](https://zustand.docs.pmnd.rs/integrations/immer-middleware)
- [自动生成 selectors](https://zustand.docs.pmnd.rs/guides/auto-generating-selectors)
- [Zustand v5 的 selector 稳定性](https://zustand.docs.pmnd.rs/migrations/migrating-to-v5#requiring-stable-selector-outputs)
