# Markdown button cards and callbacks

## Colored Button Cards

`message` cannot carry `keyboard`, and if `channels.qqbot.streaming: true` is enabled, so a final-text `QQBOT_PAYLOAD:{"type":"button_card",...}` can be streamed to the user as raw JSON before `deliverReply` parses it. Use the direct API instead:

- `POST /v2/users/{openid}/messages` with `markdown.content`, `keyboard.content.rows`, `msg_type: 2`, `msg_id` = the current inbound message id, and a fresh `msg_seq`.
- Command button: `render_data.label`, `visited_label`, `style` 0 or 1, and `action: {type: 2, data: "命令文本", enter: true, permission: {type: 2}}`. Verified: a click sends `data` back as a user message.
- Limits: content ≤5000 chars, ≤5 rows, ≤5 buttons per row.
- Read credentials from protected config at runtime; never print them into logs or chat.

## C2C Markdown Button Cards

Official pages checked on 2026-08-27:

- Button guide: `https://bot.q.qq.com/wiki/develop/api-v2/server-inter/message/trans/msg-btn.html`
- C2C send endpoint: `https://bot.q.qq.com/wiki/develop/api-v2/autogen/api/v2_users_user_openid_messages.post.html`
- Markdown messages: `https://bot.q.qq.com/wiki/develop/api-v2/server-inter/message/type/markdown.html`

For a C2C button card, use the protected QQBot sender or call:

```text
POST /v2/users/{openid}/messages
```

The request needs `markdown`, `keyboard.content.rows`, `msg_type: 2`, and a recent same-conversation `msg_id` for passive reply authorization.

Do not emit `QQBOT_PAYLOAD:` through a generic model final response, Codex/OpenClaw return path, or generic messaging tool unless that exact path is proven to pass through QQBot gateway `handleStructuredPayload()`. It is an adapter control prefix, not a QQ protocol, and otherwise appears as literal user-facing text.

Command button:

- `render_data.label`, `visited_label`, and `style` control presentation.
- Use `action.type: 2`, `data`, `enter: true`, and `permission.type: 2`.
- A click sends `action.data`; do not rely on `visited_label` changing for this type.

Interaction callback button:

- Use `action.type: 1`; a click creates `INTERACTION_CREATE` instead of sending chat text.
- Put validated callback data in `action.data`; verify source, target user, and freshness before acting.
- Buttons in one exclusive set share a `group_id`; `click_limit: 1` can restrict each user to one click.
- The tested client changes the clicked button to `visited_label` and greys out the other buttons in the same group.

Constraints and observed behavior:

- `keyboard.content.rows` supports 1–5 rows and 1–5 buttons per row.
- **Label and command lengths:** Use the current exact endpoint’s limits for the target scene when validating a payload. The generated C2C endpoint page listed labels up to 10 characters and command strings of 1–128 characters on 2026-08-27. These are historical documentation values, not universal current limits. Do not submit a payload if the applicable limits cannot be confirmed.
- Styles `0`–`3` were accepted in the tested C2C client: `0` black/grey, `1` blue/blue, `2` visually close to `0`, and `3` orange-red/grey. Prefer `1` for primary, `0` for ordinary, and `3` for warning actions; do not depend on `2` for a unique state.
- Developer verification on 2026-08-27 confirmed that type-2 command buttons submit `action.data`, five-button cards work, and no `visited_label` switch was observed.
- Developer verification on 2026-08-27 confirmed that type-1 callbacks with a shared `group_id` and `click_limit: 1` switch the chosen label and grey out peer buttons.
- These findings apply only to the originally tested bot, C2C client, and structures. They do not prove arbitrary callback handlers, group buttons, or other client versions.

Use the current inbound C2C user OpenID and recent real `ROBOT1.0_...` message ID. Send a write once. On success, ask the authorized maintainer to confirm rendering and test at least one click. Group buttons require a separately verified group endpoint and real `group_openid`; never place a group target in `/v2/users/{openid}/messages`.

Troubleshooting:

- Literal `QQBOT_PAYLOAD`: the message used a generic return path. Stop resending the control text and use the protected sender or confirmed official API path.
- HTTP 200 but no card: inspect `msg_type`, `keyboard.content.rows`, button action fields, and client support.
- Passive-message permission error: use a newer real user `msg_id` from the same C2C conversation; never guess or reuse one from another conversation.
