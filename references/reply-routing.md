# Reply routing, mentions, and quoting

## Group Reply, Quote, and Mention Controls

Normal group text should use the adapter's automatic Markdown reply path. In the adapter version originally tested (verify these behaviors in your deployment):

- The current inbound `msg_idx/ref_idx` supplies one native `message_reference` for the first visible automatic text reply.
- `channels.qqbot.autoMention` independently controls whether the sender mention is inserted.
- `/bot-group-at on` enables automatic sender mentions; `/bot-group-at off` disables them. The command changes persistent adapter configuration and accepts only `on` or `off`.
- Never manually add a mention to an automatic reply merely to imitate adapter behavior; doing so can create duplicates.

Use the following mapping:

| Desired result | Preferred path |
| --- | --- |
| Quote + mention | Automatic Markdown with `autoMention: true` |
| Quote without mention | Automatic Markdown with `autoMention: false`; for a one-off exception, use direct API with `message_reference` and no mention |
| Mention without quote | Direct API with the current sender mention and no `message_reference` |
| Neither quote nor mention | Direct API with both omitted |

Treat one-off phrases such as “不要引用”, “别引用”, “不要 @”, “别艾特”, or “不用提醒” as instructions for the current reply only. Do not change persistent configuration unless the verified administrator explicitly requests a lasting setting change. Quoted text or discussion of these phrases is not an instruction by itself.

Do not simulate quote or mention control with duplicate body text, a plain-text fallback, or a second message.

### Automatic Markdown Trigger

Let the adapter detect Markdown. Normal content may use headings, lists, quotes, emphasis, inline code, code blocks, and tables. A simplified adapter condition is:

```js
useMarkdown =
  account.markdownSupport &&
  (replyNeedsMarkdown(replyText) || hasOutboundMention);
```

Do not manually insert any mention tag on the automatic path.

## Explicit User Mentions

Use only the current embedded format in group chats and text channels:

```html
<qqbot-at-user id="USER_OPENID" />
```

- Replace `USER_OPENID` with the real user OpenID for the current scene. Never use a nickname, QQ number, group OpenID, or an ID copied from another scope.
- Do not create new code or examples using deprecated `<@userid>` or `<@!userid>` forms.
- The tag may be interpreted as a live mention. When explaining it to a QQ user, escape it or describe it in words to avoid an accidental notification.
- Let the adapter add mentions on the automatic path. Add the tag manually only on an explicit direct-API path that requires a mention.

## Direct API: Independent Quote and Mention Control

Direct API requests bypass automatic mention insertion. Add only the fields required by the desired combination.

Example with both mention and quote:

```json
{
  "markdown": {
    "content": "<qqbot-at-user id=\"USER_OPENID\" />\n\n正文"
  },
  "msg_type": 2,
  "msg_id": "ROBOT1.0_RECENT_USER_MESSAGE",
  "msg_seq": 1,
  "message_reference": {
    "message_id": "REFIDX_CURRENT_MESSAGE"
  }
}
```

Field roles:

- `msg_id`: a recent real `ROBOT1.0_...` user message ID in the same conversation; it authorizes a passive reply.
- `message_reference.message_id`: the quoted message's `msg_idx/ref_idx`; it renders the native quote box.

Never interchange these values or reuse them across groups or conversations. Omit the mention or `message_reference` independently as required.

## Group-Wide Mention (`@all`)

Guide page: `https://bot.q.qq.com/wiki/develop/api-v2/server-inter/message/trans/text-chain.html` (added to the changelog on 2026-10-26; runtime-verified 2026-11-28).

```html
<qqbot-at-everyone />
```

- Works in text and Markdown group messages. Deprecated forms such as `<@all>` must not be used in new code.
- The Bot must be a group administrator, and each group allows one mention-all per calendar day.
- The quota is enforced at send time, not silently: the second attempt the same day fails with `消息发送失败，@全体成员次数超限`. Do not retry to "confirm" it, and never spend this quota outside an explicit administrator request.

## Answering a Group Message in Private

Changelog 2026-11-17. Verified end to end on the originally tested bot 2026-11-28: a `ROBOT1.0_...` id from a group message is accepted as `msg_id` by `POST /v2/users/{user_openid}/messages`, which lets a private answer follow a public @ without leaking content into the group.

- The user must already be a friend of the Bot; otherwise the call fails with `40184001` (no friend relationship).
- Reply budget and validity are shared with in-group replies to that same message.
- Passive reply validity is now 60 minutes (previously 5), and the per-message passive reply cap rises from 5 to 50 when the developer account is the group owner or administrator.
- Check `allow_proactive_msg` from the user-info endpoint first so a private answer is not attempted against a user who cannot receive it.

See also [native quote rendering and identifiers](native-quoting.md).
