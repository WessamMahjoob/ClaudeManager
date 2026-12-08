<p align="center">
  <img src="assets/app.png" width="96" alt="Claude Manager icon">
</p>

<h1 align="center">Claude Manager</h1>

<p align="center">
  Run several Claude desktop accounts side by side on Windows, each signed in on its own and
  saved in its own folder. Portable, nothing to install.
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇ Download the latest version</b></a>
</p>

<p align="center">
  <img alt="Windows" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4">
  <img alt="Portable" src="https://img.shields.io/badge/install-none%2C%20portable-6E6E6E">
  <img alt="Version" src="https://img.shields.io/badge/version-0.1-D97757">
</p>

---

## Why

Claude desktop is built for one account at a time. If you have more than one Claude account,
such as work and personal, or accounts you keep for different personalities or projects,
you have to sign out and back in every time you switch. When you do that, your Claude Code
sessions and settings get mixed up.

Claude Manager lets you:

- **Run many Claude accounts at the same time.** Each one is open in its own window and stays signed in.
- **Keep each account in its own place.** Desktop sign-in, Claude Code sign-in, sessions and settings live
  in that account's folder, apart from the others. You choose the folder.
- **Take it anywhere.** It's one portable folder you can run from any drive or PC.
- **Move your sessions.** Export an account's sessions to one zip and import it on another PC.
- **Control Claude from Claude.** Any Claude session can open, close and add accounts for you.

## Download and start

1. Download `ClaudeManager-v…-win-x64.zip` from [Releases](../../releases/latest).
2. Unzip it anywhere, such as `C:\Tools`, a USB drive, or OneDrive.
3. Run `ClaudeManager.exe`. It finds your Claude and shows it as **Main**.
4. Click **+ New instance**, give it a name, and pick a folder (or keep the suggested one).
   Sign in to another Claude account in the window that opens.

Optional: click **Connect Claude sessions** once to let Claude itself use Claude Manager (see below).

**You need:**
- Windows 10 or 11 (64-bit)
- Claude desktop from the Microsoft Store
- Claude Code CLI, only if you want the Claude Code features

Windows may show a SmartScreen warning the first time, because the app isn't signed yet.
Click **More info → Run anyway**.

## What it does

- **Many instances at once.** Each instance has its own root folder holding its desktop sign-in and its
  Claude Code data.
- **Separate Claude Code sign-in per instance.** Open Claude Code from an instance's menu and it's signed in as
  that account.
- **Correct emails shown.** Each card shows which email the desktop app and Claude Code are signed in with.
- **Choose where data lives.** Set a default folder for new instances, or move any instance's folder or its
  Claude Code sessions folder. The old folder is always kept.
- **Export and import sessions.** Save sessions to one zip, then import into any instance on any PC.
- **Fast, safe close.** Closes Claude the way Windows does at shutdown. It's quick, and sign-ins and data stay in place.
- **Update notices.** A badge shows whether Claude is up to date. If an update is ready while windows are open,
  a banner asks you to restart them when it suits you. Nothing closes on its own.
- **Light, dark or system theme**, and a window that fits any size and display scaling.
- **Tray icon**, plus optional Start menu shortcut and start with Windows.

## Moving sessions to another PC

1. On the old PC: an instance's **⋯** menu → **Export sessions…** It saves one zip. The instance can stay open.
2. Copy the zip to the new PC.
3. On the new PC: the **⋯** menu of the instance you want them in → **Import sessions…** and pick the zip.
4. If your projects are in different folders on the new PC, Claude Manager asks where each one is now.

The zip holds your Claude Code sessions, history, todos, plans, settings, agents, skills, commands, plugins,
MCP servers, and the desktop app's Code session list.

It never holds a sign-in. You sign in once on the new PC. Claude desktop chats are saved in your Claude account
online and show up as soon as you sign in.

Importing only adds. Nothing already there is overwritten or deleted.

> MCP server settings can contain API keys. Treat an export like a private file.

## Use it from Claude

Click **Connect Claude sessions** once. After that, any Claude window or Claude Code session can list, open,
close, add, rename and move instances, and export or import sessions. For example, ask
*"open my work instance"* or *"which accounts are running?"*

It also adds `cmgr` to your PATH. Run `cmgr --help` in a terminal to see the commands.

## Your data

- Claude Manager never deletes your folders. Removing an instance only takes it off the list.
- Moving a folder copies it and keeps the old one.
- Before it changes a Claude config file, it saves a backup next to it.
- Its own settings live next to `ClaudeManager.exe`.
- The only internet connection Claude Manager makes is to GitHub, to check for a newer version of itself.
  Nothing about you is sent. It gets Claude updates from the Microsoft Store copy already on your PC.

## Updating

When a new version is out, a banner appears in Claude Manager with an **Update now** button. It downloads
the new version from this page, checks it, swaps it in and restarts. Your Claude windows and sessions keep
running, and your instances and settings are kept. You can also download the zip and unzip it over the old folder.

---

*Claude Manager is an independent project. It is not made by, affiliated with, or endorsed by Anthropic.
Claude is a trademark of Anthropic. The source code is not public.*
