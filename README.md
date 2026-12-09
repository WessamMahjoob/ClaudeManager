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
  <img alt="Version" src="https://img.shields.io/badge/version-0.2-D97757">
</p>

<p align="center">
  <img src="assets/screens/demo.gif" width="704" alt="Opening an account's sessions, ticking two of them, then viewing its folders">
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
- **Move your sessions.** Pick sessions and copy them to another account, or export them and import on another PC.
- **Control Claude from Claude.** Any Claude session can open, close and add accounts for you.

## Screenshots

**Your accounts**

<img src="assets/screens/main.png" width="560" alt="Main window with two accounts, Start buttons and Add account">

**Sessions:** tick what you want, then copy it to another account or export it

<img src="assets/screens/sessions.png" width="560" alt="Sessions screen with two of five sessions ticked">

**Folders:** see, open or change where an account is saved

<img src="assets/screens/folders.png" width="560" alt="Folders tab showing the account folder and the Claude Code sessions folder">

## Download and start

1. Download `ClaudeManager-v…-win-x64.zip` from [Releases](../../releases/latest).
2. Unzip it anywhere, such as `C:\Tools`, a USB drive, or OneDrive.
3. Run `ClaudeManager.exe`. It finds your Claude and shows it as **Main**.
4. Click **+ Add account**, give it a name, and pick a folder (or keep the suggested one).
   Sign in to another Claude account in the window that opens.

**You need:**
- Windows 10 or 11 (64-bit)
- Claude desktop from the Microsoft Store
- Claude Code CLI, only if you want the Claude Code features

Windows may show a SmartScreen warning the first time, because the app isn't signed yet.
Click **More info → Run anyway**.

## What it does

- **Many accounts at once.** Each account has its own folder holding its desktop sign-in and its Claude Code data.
- **Start or Open.** Start a closed account, or bring a running one to the front.
- **Separate Claude Code sign-in per account.** Open Claude Code from an account's menu and it's signed in as
  that account.
- **Correct emails shown**, refreshed by themselves.
- **Sessions screen.** Search, tick, export, copy to another account, or import from a file.
- **Folders tab.** See, open or change where each account is saved. The old folder is always kept.
- **Automatic.** Routine setup and Claude Code updates happen by themselves. You only see a card when it needs you.
- **Fast, safe close.** Closes Claude the way Windows does at shutdown. It's quick, and sign-ins and data stay in place.
- **Claude updates.** If one is ready while windows are open, a card asks you to restart them when it suits you.
  Nothing closes on its own.
- **Light, dark or system theme.**
- **Tray icon**, plus optional Start menu shortcut and start with Windows.

## Your sessions

Click **Sessions** on an account, tick what you want, then choose **Copy to…** or **Export…**.
**Import from file…** adds an exported zip. These exports hold only the ticked sessions.

To move everything to another PC, use an account's **⋯** menu → **Export sessions…**, copy the zip over, and use
**⋯** → **Import sessions…** there. If your projects are in different folders, Claude Manager asks where each one is.
That full export also holds history, todos, plans, settings, agents, skills, commands, plugins and MCP servers.

No export ever holds a sign-in. Claude desktop chats are saved in your Claude account online.

Importing only adds, so nothing is overwritten, and copying a session again doesn't update the earlier copy.

> Exports hold your conversations, and MCP server settings can contain API keys. Treat them as private files.

## Use it from Claude

Claude Manager sets this up by itself. Any Claude window or Claude Code session can then list, open,
close, add, rename and move accounts, and export or import sessions. For example, ask
*"open my work account"* or *"which accounts are running?"*

It also adds `cmgr` to your PATH. Run `cmgr --help` in a terminal to see the commands.

## Your data

- Claude Manager never deletes your folders. Removing an account only takes it off the list.
- Moving a folder copies it and keeps the old one.
- It adds its tools to each account's Claude config by itself, and saves a backup next to a file before changing it.
- Its own settings live next to `ClaudeManager.exe`.
- It checks GitHub for a newer version of itself and runs Claude Code's own updater (`claude update`).
  Claude Manager sends nothing about you. Claude desktop updates come from the Microsoft Store copy on your PC.

## Updating

When a new version is out, a card appears in Claude Manager with an **Update now** button. It downloads
the new version from this page, checks it, swaps it in and restarts. Your Claude windows and sessions keep
running, and your accounts and settings are kept. You can also download the zip and unzip it over the old folder.

---

*Claude Manager is an independent project. It is not made by, affiliated with, or endorsed by Anthropic.
Claude is a trademark of Anthropic. The source code is not public.*
