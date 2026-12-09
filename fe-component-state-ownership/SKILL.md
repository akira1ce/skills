---
name: fe-component-state-ownership
description: Use when deciding where React interaction state belongs, especially when assigning ownership of visibility, the active record, or drafts and choosing how a caller starts the interaction.
---

# 组件状态归属

谁负责一段交互的生命周期，谁持有这段交互的状态。由组件自己初始化、使用和清理的 `open`、当前 `record`、草稿等状态留在组件内。

## 调用边界

- 调用方维护列表、查询等源数据。需要多个组件共同读写的状态放在最近的共同所有者，由路由驱动的状态交给路由。
- 调用方通过事件发起一次独立交互时，挂载组件，用 `useImperativeHandle` 暴露 `handleOpen({ record })`。每次打开传入本次所需的参数，由组件初始化交互状态。
- 参与渲染的值用内部 state，仅供事件回调读取的上下文存入 `ref`。每次打开完整替换上下文。显隐能从已有状态推导时，直接计算。
- 各关闭入口统一清理本次状态和上下文，再通过 `onClose` 通知调用方。调用方根据结果执行刷新等后续动作。

## 示例

列表把选中的记录交给行内确认面板。面板用名称渲染提示，由名称是否存在决定显隐。ID 保存在 ref 中，关闭时随结果返回。

```tsx
import { forwardRef, useImperativeHandle, useRef, useState } from "react";

type RecordRow = { id: string; name: string };
type PanelHandle = { handleOpen(args: { record: RecordRow }): void };
type CloseResult = { id: string; confirmed: boolean };

export const ArchivePanel = forwardRef<PanelHandle, { onClose?: (result: CloseResult) => void }>(
  function ArchivePanel({ onClose }, ref) {
    const [recordName, setRecordName] = useState<string | null>(null);
    const recordIdRef = useRef<string | null>(null);

    useImperativeHandle(ref, () => ({
      handleOpen({ record }) {
        recordIdRef.current = record.id;
        setRecordName(record.name);
      },
    }), []);

    function handleClose(confirmed: boolean) {
      const id = recordIdRef.current;
      if (id === null) return;

      recordIdRef.current = null;
      setRecordName(null);
      onClose?.({ id, confirmed });
    }

    if (recordName === null) return null;

    return (
      <section aria-label="归档确认">
        <p>归档 {recordName}？</p>
        <button type="button" onClick={() => handleClose(true)}>确认归档</button>
        <button type="button" onClick={() => handleClose(false)}>取消</button>
      </section>
    );
  },
);

export function RecordList({ records, archive }: {
  records: readonly RecordRow[];
  archive: (id: string) => void;
}) {
  const panelRef = useRef<PanelHandle>(null);

  return (
    <>
      <ul>
        {records.map((item) => (
          <li key={item.id}>
            {item.name}
            <button
              type="button"
              aria-label={`归档 ${item.name}`}
              onClick={() => panelRef.current?.handleOpen({ record: item })}
            >
              归档
            </button>
          </li>
        ))}
      </ul>
      <ArchivePanel
        ref={panelRef}
        onClose={({ id, confirmed }) => {
          if (confirmed) archive(id);
        }}
      />
    </>
  );
}
```

## 自检

- 打开记录 A 后直接切换到 B，界面和关闭回调都对应 B。
- 确认或取消时回调只执行一次。关闭回调立即发起下一次打开时，新上下文仍可用。
