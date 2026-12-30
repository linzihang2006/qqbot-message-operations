# Metadata queries and message recall

## User and Group Metadata Endpoints

Changelog 2026-09-03 and 2026-11-16. Status measured on the originally tested bot 2026-11-28:

| Endpoint | Result on the tested bot | Notes |
| --- | --- | --- |
| `GET /v2/users/{user_openid}/info` | available, 10 QPS | Returns `username`, `avatar` (original-size URL), `allow_proactive_msg`, `union_openid` only when a third-party app is bound. `40184001` = no friend relationship. |
| `GET /v2/groups/{group_openid}/info` | available | Includes `group_name`, `group_member_num`, `union_group_openid`. |
| `GET /v2/groups/{group_openid}/bot_state` | available | Returns the Bot's own `member_role`, `joined_at`, `allow_proactive_msg`, `recv_msg_setting`. Use it to confirm management rights or proactive ability before attempting recall or mention-all instead of failing later. |
| `GET /v2/groups/{group_openid}/join_request_list` | available | Returns `list` plus `next_cursor`. |
| `GET /v2/groups/{group_openid}/members` | blocked, `40012010` | Whitelist-only. The docs quote error `11253`; the live response uses `40012010` for the same "no interface permission" condition. |
| `GET /v2/groups/{group_openid}/members/{member_openid}` | blocked, `40012010` | Whitelist-only. |
| `GET /v2/groups/{group_openid}/member_blacklist` | blocked, `40012010` | Whitelist-only. |

Do not build any standing feature on the member-list endpoints until platform operations grant this AppID access. A roster cannot currently be enumerated; only the count from `group info` is available. Never post a full member roster into a group chat; if the administrator asks for one, deliver it privately and redact OpenIDs.

## Recall a Group Message

Recall is destructive. Execute it only after the verified administrator identifies the exact group and message and confirms a displayed recall summary.

```text
DELETE /v2/groups/{group_openid}/messages/{message_id}
```

With sufficient Bot management permission, the endpoint can recall both Bot and member messages. This was verified with a real member `ROBOT1.0_...` message ID returning HTTP 200 and disappearing in the client.

Procedure:

1. Resolve the real target `messageId` from current inbound metadata or QQBot gateway logs and verify `senderId`, `groupOpenid`, body, and timestamp.
2. Resolve phrases such as “他的消息” or “上一条” only when nearby context uniquely identifies one message; otherwise ask the administrator to identify it.
3. Use the owning group's `group_openid` and complete message ID. Never substitute a session UUID, quote index, or unrelated message ID.
4. Obtain credentials only from protected configuration and never print them.
5. HTTP 200 with an empty body may indicate server success; verify disappearance in the client where practical. On failure, report only redacted status and error codes and do not blindly retry.
6. Respect platform recall windows. Never bulk recall, guess targets, reuse IDs across groups, or expand beyond the confirmed request.

## Recall and Deletion Status Codes

Changelog 2026-11-27: group message recall can now distinguish an already-recalled message from one recalled by another member. Read the specific `err_code` instead of concluding the target is gone, and never infer success from the mutable `message` text.
