# Termgram guide

[简体中文](zh-CN-Home) · [Language selection](Home)

Termgram uses Telegram's MTProto user API to access your direct messages and
groups. It supports up to eight account slots, with one account connected at a
time. Cached messages are available while it reconnects.

| I want to… | Read |
| --- | --- |
| Install, sign in, or build from source | [Get started](en-Getting-Started) |
| Learn the keys or migrate older bindings | [Keybindings](en-Keybindings) |
| Browse commands and complete chat or folder names | [Commands](en-Commands) |
| Remap keys, jump to a saved chat, change ghost text | [Lua configuration](en-Configuration) |
| Read, reply, send files, and switch accounts | [Daily workflows](en-UX) |
| Open a username, join an invitation, or inspect chat permissions | [Chat discovery and details](en-Chats) |
| Navigate Telegram folders | [Folders](en-Folders) |
| Pin chats or messages, browse pins | [Pins](en-Pins) |
| Read polls and quizzes, vote or retract a vote | [Polls](en-Polls) |
| Add, remove and read message reactions | [Reactions](en-Reactions) |
| Send stickers from Recent, Favorites or installed sets | [Stickers](en-Stickers) |
| Search local or cloud history with filters | [Message search](en-Search) |
| Desktop alerts, chat mute and unread mentions | [Notification settings](en-Notifications) |
| Color a chat or folder | [Appearance](en-Appearance) |
| Preview or reveal a file | [Attachments](en-Attachments) |
| Understand offline behavior or clear the cache | [Cache and synchronization](en-Synchronization) |
| Troubleshoot graphics, keys, or tmux | [Terminal integration](en-Terminal) |
| Update the app or understand releases | [Updates](en-Updates) |
| Contribute and maintain the implementation | [Development](en-Development) |

These pages describe their source revision; check the release you installed
with `tg --version`. The app's `?` help reflects your actual Lua bindings.
Documentation is available in English and Simplified Chinese; the interface
currently uses English text, with configurable composer ghost text.

Broadcast channels, secret chats, calls, stories, GIF pickers,
server-wide message search, contact management, creating groups and group
administration are outside this revision’s scope. Forum-topic navigation, cloud
drafts, simultaneous account connections, durable send queues, albums, scheduled
or silent sending and typing indicators are also not implemented.
Message editing, deletion, copying, forwarding, [stickers](en-Stickers) and
Saved Messages are supported; see [daily workflows](en-UX).
Folders are created and edited in an official client. Supported messages, links
and bot buttons are described in [daily workflows](en-UX).

---
[Documentation source / 文档来源](https://github.com/iebb/termgram/tree/1fa14e968cce7a06ff5e739905315112f618860a/docs/wiki)
