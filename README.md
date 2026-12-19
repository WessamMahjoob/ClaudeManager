# AI Manager v0.3.2

Keep ChatGPT, Claude and other AI apps open side by side on Windows. Give each web profile its own sign-in, then save your favorite window arrangements across displays.

**[Download for Windows 10 or 11 x64](https://github.com/WessamMahjoob/ClaudeManager/releases/download/v0.3.2/AI-Manager-v0.3.2-win-x64.zip)** · [Release notes](https://github.com/WessamMahjoob/ClaudeManager/releases/tag/v0.3.2)

AI Manager now shows saved profiles while it checks for open windows in the background.

![Switching between saved layouts, tiling four windows and undoing the change](assets/layouts.gif)

[Window layouts · MP4](https://github.com/WessamMahjoob/ClaudeManager/releases/download/v0.3.2/Window-layouts.mp4) · [Add a profile · MP4](https://github.com/WessamMahjoob/ClaudeManager/releases/download/v0.3.2/Add-profile.mp4)

<details>
<summary>Watch how to add a separate Gemini sign-in</summary>

Choose **Add AI**, select **Gemini**, give the profile a name and click **Add profile**. Choose **Sign in** when you're ready to connect the account.

![Adding a Gemini profile named Studio](assets/add-profile.gif)

</details>

### Screenshots

| Side by side | Focus | Add a profile |
| --- | --- | --- |
| [![Two windows on each display](assets/ai-manager.png)](assets/ai-manager.png) | [![One main window and three on the second display](assets/focus.png)](assets/focus.png) | [![Website and Windows app options](assets/add-profile.png)](assets/add-profile.png) |

The demos use sample profiles and simulated displays.

## Get started

1. Extract the full ZIP into a writable folder. Keep the files together and open **AI Manager.exe**.
2. Use **Add AI** for a website or installed program. For another Claude desktop sign-in, install Claude from the Microsoft Store and choose **••• → Add Claude account**.
3. Select windows and choose **Tile** or **Equal size + link**. Minimize to the tray to keep automatic checks active.

## Updating from v0.3 or v0.3.1

Exit AI Manager from the tray and close clients using its MCP bridge. Extract the full ZIP over the old app folder and reopen AI Manager. Your accounts and layouts stay in your Windows profile.

## Moving from Claude Manager v0.2

Quit the old manager and extract v0.3.2 into a new folder. This is a manual upgrade. AI Manager imports account references from the default old data locations on first use. Keep your old profile folders. If you used a custom location, copy accounts.json and settings.json to %LOCALAPPDATA%\AI Workspace\Accounts before first launch. Remove the old shortcuts and claude-manager MCP entry once you have checked your accounts. The standalone session and folder management screens from v0.2 are not included.

## Updates

While running, AI Manager checks every six hours. Open **••• → Update status** for results or **Check for updates** to run now. WinGet upgrades matching installed ChatGPT, Microsoft Store Claude and Store Perplexity packages when idle. Unmatched installations rely on their own updaters. Claude Code uses its native updater. Portable Claude copies sync from installed Store Claude when idle and before launch. Keep Store updates enabled. Custom executables and AI Manager itself require their own updates.

## Connect assistants

Choose **Connect AI** to copy the local MCP settings. Set AIM_PEER in the server environment to claude or gpt for the shared inbox. Restart your clients. Use send_message and check_inbox for asynchronous exchanges. Each side shares its inbox across local accounts. Messages are stored locally and purged after seven days on the next inbox operation.

For a direct reply, ask_claude and ask_gpt send your supplied text to the corresponding signed-in CLI. Provider limits or charges may apply. Review what you share. See AI-Manager-API.txt in the ZIP for setup and examples.
