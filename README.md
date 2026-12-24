# AI Manager

All your AI apps and accounts on one screen, on Windows. Claude and ChatGPT can also talk to each other through it, without copy and paste.

**[Download for Windows 10 or 11 x64](https://github.com/WessamMahjoob/ClaudeManager/releases/latest)** · [What's new in 1.0](https://github.com/WessamMahjoob/ClaudeManager/releases/tag/v1.0.0)

![Four accounts with their usage and Focus or Open buttons](assets/home.png)

## What it does

- **Accounts side by side.** Several Claude and ChatGPT accounts, each with its own sign-in. Perplexity and other apps built on Chromium or Electron can have separate instances too.
- **Open, focus, close, force close**, hide the others, or open and close everything at once.
- **Usage** of each Claude and ChatGPT account, next to its name.
- **Layouts.** Put open windows side by side, or save an arrangement and bring it back.
- **Updates.** One check keeps every Claude copy on the version you have from the Microsoft Store.
- **In the tray** when you close the window, with a small panel for quick access.

## Let Claude and ChatGPT work together

![The server screen, showing which apps are online and what each did last](assets/server.png)

1. Open **Server** and choose **Connect** for each app, then restart that app.
2. For ChatGPT, choose **••• → Let AIs open sessions here** on the same screen, and restart ChatGPT when it asks.
3. Ask in Claude: *"Have Codex make a fox icon, and review it."* Codex works in its own session in the ChatGPT app while you watch.
4. The other way round works too. If no Claude session is listening, Claude answers with text only and opens the conversation as a new session. To let a session answer with its own tools, type *"Listen for Codex"* in it.

**Good to know**
- AI Manager writes only in its own Codex sessions, and never answers a permission question for you. Codex keeps the permissions you gave it.
- Codex sessions for other AIs need a local debug port in ChatGPT. While ChatGPT is open, any program on your PC could use that port. It is off until you turn it on.
- Messages use your normal Claude and ChatGPT limits. The conversations are kept on your PC until you choose **Clear history**.

## Install

1. Extract the whole ZIP to a folder that stays where it is.
2. Open **AI Manager.exe**. It is not signed, so Windows may show a warning the first time.
3. Choose **Add AI**, or **Add** next to accounts that were found on your PC.

Claude, ChatGPT and other apps are not included. Install them first. Windows 10 may need Microsoft's [WebView2 runtime](https://developer.microsoft.com/microsoft-edge/webview2/).

Coming from 0.3? Follow the [upgrade steps](https://github.com/WessamMahjoob/ClaudeManager/releases/tag/v1.0.0). Website profiles are not in 1.0; [v0.3.2](https://github.com/WessamMahjoob/ClaudeManager/releases/tag/v0.3.2) stays available.

AI Manager is an independent project, not made or endorsed by Anthropic or OpenAI. The screenshots use sample accounts.
