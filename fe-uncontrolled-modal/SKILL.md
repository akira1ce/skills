---
name: fe-uncontrolled-modal
description: Use when building or reviewing a caller-triggered modal or drawer, especially when it is opened through a ModalRef and receives per-open context data instead of props.
---

# 非受控弹窗

弹窗自己持有 `open` 和本轮上下文。调用方通过 ref 发起一次交互，只传本次需要的数据。

## 结论

- 不暴露 `visible` / `open` / `defaultOpen` / `onOpenChange`。`open` 是组件内部 state。
- 对外只有两个口：ref 上的 `handleOpen(context)`，和关闭后的 `onClose`。
- `context` 是「本次打开所需的外部数据」，不是弹窗的 Props，也不是初始值。它来自调用方已经知道的行、查询结果或选中项。
- 常驻渲染，不条件渲染。

## 调用方

```jsx
import { useRef } from "react";

const xxxModalRef = useRef(null);

<Button onClick={() => xxxModalRef.current?.handleOpen({ records: [row] })}>
  编辑
</Button>;

// 常驻渲染：不条件渲染、不传 visible
<XxxModal ref={xxxModalRef} onClose={() => refresh()} />;
```

- ref 统一命名为 `<组件名>Ref`，如 `XxxModal` 对应 `xxxModalRef`。
- 入参统一是一个对象，如 `{ records: [] }`，放完整行数据而不是只挑当前用得上的字段，方便后续扩展。
- 单个和批量走同一个方法：单个传 `{ records: [row] }`，批量传 `{ records: selectedRows }`。
- 无数据也能打开：`context` 可省略，`handleOpen()` 或 `handleOpen({})` 都合法。

## 组件骨架

以 antd 为例（v5 的 `open` 属性对应这里的 `visible`）。

```jsx
import { forwardRef, useImperativeHandle, useRef, useState } from "react";
import { Modal, notification } from "antd";
import { useIntl } from "umi";
import { archiveRecords } from "@/services/record";

const ArchiveModal = forwardRef(function ArchiveModal({ onClose }, ref) {
  const intl = useIntl();
  const [open, setOpen] = useState(false);
  const [submitting, setSubmitting] = useState(false);
  const [count, setCount] = useState(0);
  const contextRef = useRef(null);

  useImperativeHandle(ref, () => ({
    handleOpen(context) {
      const next = context ?? {};
      contextRef.current = next;
      setCount((next.records ?? []).length);
      setSubmitting(false);
      setOpen(true);
    },
  }));

  async function handleOk() {
    setSubmitting(true);
    try {
      const ids = (contextRef.current?.records ?? []).map((item) => item.id);
      await archiveRecords(ids);
      notification.success({
        message: intl.formatMessage({ id: "archive.success" }),
      });
      handleClose();
    } finally {
      setSubmitting(false);
    }
  }

  function handleClose() {
    setOpen(false);
    setSubmitting(false);
    setCount(0);
    contextRef.current = null;
    onClose?.();
  }

  return (
    <Modal
      title={intl.formatMessage({ id: "archive.title" })}
      visible={open}
      onOk={handleOk}
      onCancel={handleClose}
      confirmLoading={submitting}
      maskClosable={false}
      forceRender
    >
      <p>将归档 {count} 条记录，归档后不可撤销。</p>
    </Modal>
  );
});

export default ArchiveModal;
```

## context 放在哪

同一份 context 只存一处，按是否需要参与渲染决定位置。

| 用途 | 位置 |
| --- | --- |
| 只给提交、关闭等回调读取 | `useRef` |
| 参与渲染 | `useState` |

- 不要整份复制。上面只把渲染需要的 `count` 放进 state，`records` 本体留在 ref。
- 每次 `handleOpen` 整体替换，不与上一次合并；先写 ref 再 `setOpen(true)`。
- 不要在 `handleOpen` 里用 Effect 或外部 state 反推 context。需要打开后拉详情时，在 `handleOpen` 里发起并保留请求序号，关闭时作废旧请求。

## 关键规则

1. 容器用 `forceRender`，不用 `destroyOnClose`。需要在挂载后才能命令式初始化的内容（antd `Form.setFieldsValue`、富文本、图表）在 `destroyOnClose` 下还没渲染，写入会落空。
2. 不用 `initialValues`。每次打开在 `handleOpen` 里重置再赋值，避免上一次的数据残留。
3. 提交逻辑放 `handleOk`，由 Modal 的 `onOk` 直接调用，不用 `onFinish`：`setSubmitting(true)` → 组装参数 → `await api(params)` → 成功提示 + 关闭，`try/finally` 复位。
4. 关闭统一走 `handleClose`：清内部状态和 context → 再回调 `onClose`。这个顺序保证 `onClose` 里立刻 `handleOpen` 下一个记录时，弹窗读到的是新上下文。
5. loading 用组件内 `useState`，不依赖 model 或全局状态。
6. `useImperativeHandle` 不传 deps（或不写第二参数），让 handle 每次渲染刷新，`handleOpen` 的闭包始终是最新的 props 和回调。写成 `[]` 会锁死首帧闭包，`onClose`、`intl` 都会过期。
7. Drawer 同理：容器换成 Drawer，footer 确认按钮调 `handleOk`。

## 表单类内容

表单只是 context 的一种消费方，把下面几条当作附加约束。

- 隐藏字段用 `<Form.Item name="ids" hidden><Input /></Form.Item>`，值为数组也没问题（不展示、不会被编辑）。
- 需要表单值参与渲染时用 `Form.useWatch(name, form)`（如条件显示日期选择器），不要再存一份 state。

## 自检

- 调用方是否持有 `open`？没有就别加。
- 打开 → 关闭 → 再打开，内部状态、context、隐藏字段都无残留。
- 打开记录 A 后直接切到 B，渲染内容和关闭回调都对应 B。
- 提交失败保持打开，按钮 loading 复位；确认或取消的回调只执行一次。
- 无参 `handleOpen()` 时界面是否仍然正确。
