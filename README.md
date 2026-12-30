# QQBot Message Operations

一个面向 OpenClaw 的 QQBot 技能，整理私聊和群聊的消息操作流程：原生引用、@ 提及、Markdown / KaTeX、按钮卡片、图文卡片、菜单和撤回。

## 安装

将本仓库克隆或下载到本地，然后在当前 OpenClaw 工作区运行（将路径替换成解压或克隆后的仓库目录）：

```bash
openclaw skills install /path/to/qqbot-message-operations
openclaw skills info qqbot-message-operations
```

技能不能代替 QQBot 的接入配置。实际发送消息或操作菜单前，先在 OpenClaw 中接入你自己的 QQBot，并确认该账号、客户端和会话类型支持对应功能。不要把令牌、App Secret 或真实 OpenID 写进仓库。

## 文档

根目录只放 README 和技能入口；具体操作手册集中放在 `references/`。

- [SKILL.md](SKILL.md)：按任务选文档、确认权限和变更、核对操作结果。
- [引用、提及与回复路由](references/reply-routing.md) · [原生引用细节](references/native-quoting.md)
- [回复排版](references/presentation.md) · [Markdown 和 KaTeX 示例](references/markdown-katex.md)
- [按钮卡片与回调](references/button-cards.md) · [图片素材与图文卡片](references/media-and-image-cards.md)
- [全局菜单](references/menus.md) · [元数据与消息撤回](references/metadata-and-recall.md)

## 使用限制

仓库只有文档，不包含可执行脚本或 Bot 配置。安装不会发消息、改菜单或撤回消息。文档中的历史实测只代表当时的 Bot、QQ 客户端和适配器版本，不是对你当前环境的保证；写操作前请核对 QQ 官方端点及权限，展示变更并取得授权，再分别确认服务端结果和 QQ 客户端表现。
