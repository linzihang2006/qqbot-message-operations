# Global menu operations

## Prepared Guide: Global Custom Menu

This contract was checked against QQ official documentation on 2026-08-15 but has not been tested on the current Bot and client:

- `GET /v2/menu`: read the global menu, 30 QPM.
- `PUT /v2/menu`: fully replace the global menu, 5 QPM.

The menu appears only in C2C direct chats and affects every user of the Bot. It is not per-user. `PUT` is a complete replacement, not a partial merge.

Required procedure:

1. GET the current menu and retain the complete `version` and `menu` as a rollback snapshot.
2. Build and validate the new JSON, then show a structured old/new diff.
3. State clearly: global scope, all C2C users, complete replacement. Obtain second confirmation.
4. Send one PUT. If the result is unclear, GET before considering any retry.
5. GET and compare the resulting version and complete structure; ask the authorized maintainer to verify display and click behavior in QQ.
6. If verification fails, show the discrepancy and obtain confirmation before restoring the saved snapshot with PUT.

Current documented constraints: at most 10 top-level items; types are `switch`, `send_message`, `link`, or `menu`; links must use HTTPS; a submenu has at most 5 children, cannot nest again, and supports only `send_message` and `link`. Recheck all field lengths on the live endpoint page before submission.

Draft example with Chinese UI labels:

```json
{
  "menu": {
    "items": [
      {
        "type": "send_message",
        "name": "帮助",
        "send_message": "/help"
      },
      {
        "type": "link",
        "name": "文档",
        "link": "https://example.com"
      }
    ]
  }
}
```

This is a draft shape, not authorization to submit it.
