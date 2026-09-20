# Termgram guide

[简体中文](zh-CN-Home) · [Language selection](Home)

Termgram uses Telegram's MTProto user API to access your direct messages and
groups. It supports up to eight account slots, with one account connected at a
time. Cached messages are available while it reconnects.

| I want to… | Read |
| --- | --- |
| Install, sign in, or build from source | [Get started](en-Getting-Started) |
| Learn the keys or migrate older bindings | [Keybindings](en-Keybindings) |
| Remap keys, jump to a saved chat, change ghost text | [Lua configuration](en-Configuration) |
| Read, reply, send files, and switch accounts | [Daily workflows](en-UX) |
| Navigate Telegram folders | [Folders](en-Folders) |
| Pin chats or messages, browse pins | [Pins](en-Pins) |
| Find text in cached messages | [Local regex search](en-Search) |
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

Broadcast channels, secret chats, calls, stories, reactions, sticker/GIF pickers,
server-wide message search, contact management, chat creation, group
administration, polls, notifications, and outgoing edits/deletes/forwarding are
outside the current scope. Incoming edits and deletions are synchronized.
Folders are created and edited in an official client. Supported messages, links
and bot buttons are described in [daily workflows](en-UX).

---
[Documentation source / 文档来源](https://github.com/iebb/termgram/tree/ba2a22bcdcdcecb5c7c3a6a1924d747ae7166e1c/docs/wiki)
