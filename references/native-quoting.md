# Native QQBot quoting reference

## Field roles

`msg_id` is the passive-reply authorization anchor. It must be a recent real user message from the same group or C2C conversation.

`message_reference.message_id` is the visible quote target. In the verified OpenClaw QQBot flow, use the original message response's `ext_info.ref_idx`.

Typical plain-text body:

```json
{
  "content": "引用回复内容",
  "msg_type": 0,
  "msg_id": "ROBOT1.0_recent_user_message",
  "message_reference": {
    "message_id": "REFIDX_original_message"
  }
}
```

The normal message `id` and `ext_info.ref_idx` are not interchangeable.

## Quote a bot's own message

```js
const original = await sendText(target, "机器人原消息", credentials, {
  msgId: currentUserMessageId,
  forcePlainText: true
});

const refIdx = original?.ext_info?.ref_idx;
if (!refIdx) throw new Error("QQ response has no ext_info.ref_idx");

await sendText(target, "引用机器人原消息", credentials, {
  msgId: currentUserMessageId,
  messageReference: refIdx,
  forcePlainText: true
});
```

## Markdown plus native quote

QQ supports `markdown` and `message_reference` together. The current adapter omits the reference in Markdown mode, so send the complete body directly to QQ when both are required. Include:

- `markdown.content`
- `msg_type: 2`
- a recent same-chat `msg_id`
- `message_reference.message_id` set to the quoted message's `ref_idx`

A Markdown user tag may be included in `markdown.content`, and a keyboard may be included in the same body.

## Failure guide

- No quote card: confirm the final QQ body contains `message_reference` and uses `ref_idx`.
- Markdown works but quote is absent: the adapter dropped `message_reference`; use the direct request.
- Active-message permission failure: obtain a fresh user `msg_id` from the same conversation.
- Wrong quoted message: do not reuse `ref_idx` across users or groups.
- No `ext_info.ref_idx`: retry with ordinary non-streaming text; otherwise stop.
- Literal Markdown @ tag: the message went through a plain-text path.

Never log App ID secrets, client secrets, or access tokens.