# Markdown, KaTeX, and reply presentation

## LaTeX/KaTeX Inside QQ Markdown

When the user asks for colored text or backgrounds, size changes, titles, NPC dialogue, crossed-out prices, formulas, or decorative symbols, read [references/markdown-katex.md](markdown-katex.md).

Use `$...$` for inline formula mode. Wrap Chinese display text in `\text{}` where appropriate. Keep special formatting short. Direct Markdown uses single backslashes; JSON strings require doubled backslashes.

Developer-verified on 2026-11-19 in a QQ C2C chat: `\textcolor`, `\Large`, `\Huge`, `\colorbox`, `\overset`, `\underset`, `\xcancel`, `\overline`, `\underline` and symbol commands such as `\heartsuit` all render, including on a card that carries a keyboard. `\rule` does not render — build progress bars from repeated `\colorbox` blocks or emoji instead. Templates such as grades, ratings and framed badges remain untested.

Escaping pitfall — rule this out before blaming the client:

- Never assemble the payload inside a `String.raw` template that is then evaluated as JavaScript string literals. `\t` inside `\textcolor` becomes a TAB, the formula silently degrades to `extcolor{...}`, and nothing renders.
- Build the content as ordinary strings, embed it with `JSON.stringify(...)` when generating a helper script, and verify the first bytes before sending: they must be `$`, backslash, `t`.
- A missing color almost always means a broken payload, not a missing client feature.

## Tables, Images, and Attachments

- Keep a table, its brief introduction, and its conclusion in one Markdown card unless size limits require otherwise.
- Prefer a structured messaging tool's byte buffer for local images. Use only stable public HTTPS URLs for Markdown images; fall back to attachments when loading fails.
- A group target must use `qqbot:group:{group_openid}`. Never pass a bare group OpenID to a command that may interpret it as a user target.

## Reply Presentation

Presentation guidance: use these rendering capabilities where they genuinely improve a reply.

- Reach for them on structured content: a comparison, a result with a figure, a step list, a title or badge, an image, a clickable card. Headings, lists, inline code, KaTeX colour/size, `qqbot-media://` images, and `msg_type: 8` cards all belong here.
- Keep short conversational replies plain. Banter, acknowledgements, one-line answers, and corrections do not need headings, cards, or colour; decoration there reads as noise and costs an extra payload path.
- Never spend a daily mention-all quota for styling, and never use `<qqbot-at-everyone />` as a decorative element.
- Prefer one coherent message containing the card, a short intro, and the conclusion over several fragments.
- Follow the current runtime's group formatting guidance when it restricts a construct (for example, tables may be discouraged in ordinary chat text). Choose a list or a card instead rather than arguing with the channel.
