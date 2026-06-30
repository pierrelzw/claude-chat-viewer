# Claude Chat Viewer · Claude 对话查看器

A tiny, single-file viewer for your **Claude.ai data export**. Open it, drop in your
`conversations.json`, and read your chats in a clean transcript-style layout.

一个查看 **Claude.ai 数据导出**的单文件小工具。打开网页，把 `conversations.json` 拖进去，
就能以清爽的「对话记录」排版阅读你的聊天。

👉 **Live / 在线使用：** https://pierrelzw.github.io/claude-chat-viewer/

## 🔒 Privacy — your data never leaves your browser

This is a **100% client-side** tool. There is no server and no upload. Everything —
parsing and rendering — happens locally in your browser. The page itself is a single
static HTML file with **no external scripts and no network calls**. You can verify this
by reading [`index.html`](index.html), or use it fully offline (save the file and open
it without internet).

**隐私 — 数据完全不离开你的浏览器**：这是一个 **纯前端** 工具，没有服务器、不上传。
解析和显示都在你本地浏览器里完成。页面是单个静态 HTML，**不加载任何外部脚本、不发任何网络请求**。
你可以读 [`index.html`](index.html) 自行验证，或断网离线使用。

## How to use · 用法

1. Get your Claude data export — it always arrives as an **emailed `.zip`**. Unzip it and
   find `conversations.json`.
   - **If your account still works:** **claude.ai → Settings → Privacy → Export data**, then
     wait for the email.
   - **If your account was suspended/banned:** Claude emails the export to you automatically —
     just open that email. You don't need to log in.

   拿到 Claude 的数据导出 —— 它**总是以邮件附带的 `.zip`** 形式发来。解压后找到 `conversations.json`。
   - **账号还能登：** **claude.ai → Settings → Privacy → Export data**，然后等邮件。
   - **账号被封/被停用：** Claude 会主动把导出邮件寄给你，直接打开那封邮件即可，无需登录。
2. Open the [viewer](https://pierrelzw.github.io/claude-chat-viewer/).
3. Drag `conversations.json` onto the page (optionally also `memories.json` and `users.json`).
   把 `conversations.json` 拖到页面上（可一起拖 `memories.json`、`users.json`）。

### Features · 功能
- Sidebar list of all conversations with search · 侧栏对话列表 + 搜索
- Markdown rendering · Markdown 渲染
- Collapsible **thinking** / **tool calls** / **attachments** · 可折叠的思考 / 工具调用 / 附件
- Account **memories** and **profile** tabs · 账号记忆与账号信息标签页
- Works offline, no install · 离线可用，免安装

### Note on uploaded files · 关于上传的文件
Claude's export includes the **text** of your chats and pasted text attachments, but
**not** the original image/PDF files you uploaded — only their filenames. The viewer
shows those as placeholders. This is a limitation of Claude's export, not the viewer.

Claude 的导出包含对话**文字**和粘贴的文本附件，但**不含**你上传的图片/PDF 原件，只有文件名。
查看器会用占位符标出这些缺失文件。这是 Claude 导出本身的限制，不是查看器的问题。

## Run locally · 本地运行
Just download `index.html` and double-click it. 下载 `index.html` 双击即可。

## License
[MIT](LICENSE)
