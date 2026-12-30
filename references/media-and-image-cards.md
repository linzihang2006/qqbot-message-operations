# Image materials and image cards

## Platform Image Materials (`qqbot-media://`)

Endpoint page: `https://bot.q.qq.com/wiki/develop/api-v2/server-inter/message/material-management.html` (reviewed 2026-10-21, full chain runtime-verified on the originally tested bot 2026-11-28).

This removes the requirement that a Markdown image be reachable from the public internet.

1. `POST /v2/media-images/prepare` with `file_name`, `file_size`, `content_type`, `md5` (32 hex), `sha1` (40 hex). Returns `upload_id` (valid 4 h) and `presigned_url`.
2. `PUT <presigned_url>` with the raw bytes and a `Content-Type` that exactly matches the declared value. The COS `ETag` header (quotes stripped) is the MD5 for step 3.
3. `POST /v2/media-images/complete` with `upload_id` and `md5`. Returns `image_id`, the `qqbot-media://image/v1/<token>` reference, `ttl` (7776000 s sliding), and a short-lived `preview_url`.
4. Reference it in Markdown exactly like a web image: `![alt #600px #600px](qqbot-media://image/v1/<token>)`.
5. `GET /v2/media-images` lists valid images with `total`; `DELETE /v2/media-images/{image_id}/delete` frees quota and returns an empty JSON object.

Verified constraints and pitfalls:

- Extension, `content_type`, and the real file format must agree, otherwise COS rejects the PUT (403) or the send fails later. The server does not inspect file content at `complete` time.
- Limit 100 images per Bot, 10 MB each; `40035007` means quota is full. Expired or removed references return `40035009`.
- The reference is bound to the uploading Bot; another Bot reusing it gets `40035010`.
- A reference stays alive only while it keeps being used: each successful send extends expiry by 90 days.
- `preview_url` must not be persisted; it expires quickly.

## Image Card Messages (`msg_type: 8`)

No dedicated guide page exists yet; the shape comes from the send-message endpoint pages (`v2_groups_group_openid_messages.post.html`, `v2_users_user_openid_messages.post.html`), where `card` is required when `msg_type` is 8. Runtime-verified in the original test group on 2026-11-28.

```json
{
  "msg_type": 8,
  "msg_id": "ROBOT1.0_RECENT_USER_MESSAGE",
  "msg_seq": 2,
  "card": {
    "type": "tuwen",
    "content": {
      "title": "标题",
      "description": "一两行摘要",
      "url": "https://跳转地址",
      "pic_url": "https://封面图或 qqbot-media://image/v1/<token>"
    }
  }
}
```

Observed behaviour:

- It is a distinct message type, not a link preview: title, description, cover, and target are all author-supplied and independent of the destination page's metadata.
- `card.content.pic_url` accepts a `qqbot-media://` reference as well as a public URL. This is not documented and was confirmed by a successful send.
- The platform transfers the image at send time. An unreachable or blocked cover produced HTTP 400 with `err_code 40034141` (image transfer failed); retrying with a different working URL succeeded, so treat it as a transient transfer failure and re-host rather than assuming the feature is unavailable.
- The URL lives only in `card.content.url`, so card delivery is not blocked by the plain-text URL restriction (`40054010`). Whether the tap opens QQ's webview or an external browser was not established.
- Cards do not carry the daily quota that group mentions do, so they are cheap to test.
