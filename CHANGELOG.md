# Recent updates

Selected release highlights, newest first. The [website changelog](https://ponymux.com/changelog/) is the main release history and includes version downloads.

## 0.24.0

- Read a whole conversation as a page beside its Terminal: click any session in the Sessions panel for the prompts, replies, tool steps, diffs, images, and subagents. The page follows new messages, and you can find text and jump between your prompts. Claude Code, Codex, Grok, and Antigravity all look the same there. [What's new in 0.24 →](https://ponymux.com/blog/work-in-the-terminal-read-it-like-a-page?utm_source=github&utm_medium=readme&utm_campaign=0.24.0)
- Sessions lists every session PonyMux finds in your project, including ones started outside it, and keeps a copy of those Claude Code would delete after 30 days. Search them, then resume, fork, or hand off.
- Read and start sessions from the web in Remote Control too. Each has its own switch in Settings → Account, and both are off until you turn them on.
- Designs, slides, docs, sheets, and whiteboards that Claude Code makes on claude.ai open in Files and Remote Control, without signing in to claude.ai.
- Requests Codex approves by itself no longer leave a Terminal waiting, and handing off a fork keeps the conversation from before it. In Worktrees, you choose which build caches to clear.

## 0.23.0

- See what your agents changed: Changes, in the Inspector and Files, lists the files your agent edited in this session, grouped by repository or worktree. Click one to see its diff. Remote Control on the web shows them too. [What's new in 0.23 →](https://ponymux.com/blog/see-what-your-agents-changed?utm_source=github&utm_medium=readme&utm_campaign=0.23.0)
- Clean up worktrees without losing work: open Worktrees from the Files home. It ticks the ones that are safe to remove, including squash-merged work, and gives a reason for each one it keeps. Branches stay, and it can clear build caches too.
- Source files and Markdown code blocks are highlighted in 31 languages, using your terminal theme's colors.
- The Inspector shows which account your Default profile uses and how much of Claude's context window is used. Terminals show when Claude Code is waiting at the folder trust prompt.
- Pasting an image into Quick Launch no longer breaks the launch, and a failed launch gives your prompt back. Interrupting Codex or Grok no longer sends a "done" notification.

## 0.22.0

- PonyMux for Linux: a native app for x64 and ARM64, with a `.deb` for Ubuntu 24.04 or later and an `.rpm` for Fedora 43 or later. It has the same Terminals, Lists, Sessions, search, Inspector, and Remote Control as on Mac and Windows, and updates install from inside the app. [Download for Linux →](https://ponymux.com/download?linux=1&utm_source=github&utm_medium=readme&utm_campaign=0.22.0)
- PonyMux can open when you log in and wake the agents that were running when you quit, one at a time. Both are off until you turn them on in Settings → General → Startup. [What's new in 0.22 →](https://ponymux.com/blog/auto-resume-your-agents-after-a-restart?utm_source=github&utm_medium=readme&utm_campaign=0.22.0)
- PonyMux can send `continue` for you when a dropped connection stops Claude Code mid-reply. It is off by default, in Settings → General → Sessions.
- On the Mac, restarting, shutting down, or logging out no longer stops at PonyMux's quit confirmation. After a crash or a power cut, Suspended lists the agents that were running.
- Quick Launch starts agents installed outside your PATH. Antigravity shows an hourglass while it waits on background work, and its pull requests appear in the Inspector. ChatGPT's built-in pets are back on Mac and Windows.

## 0.21.0

- Antigravity CLI support: `agy` works like Claude Code, Codex, and Grok, with status, approvals, usage, Sessions, search, resume, Handoff, and Remote Control. [Antigravity CLI in PonyMux →](https://ponymux.com/blog/antigravity-cli-in-ponymux?utm_source=github&utm_medium=readme&utm_campaign=0.21.0)
- Sessions, search, Handoff, Fork, and usage work with Grok 2.0, and Grok 1.0 sessions still open.
- Search results are grouped by Terminal with their sessions underneath, and can be filtered by List, Reaction, agent, and time.
- Find text in the notes, pages, and Artifacts you open in the Files panel. Plans and images that agents keep in their own folders now appear in Outputs.
- A native build for Windows on ARM, with its own installer and updates.
- Claude Code sessions resume, fork, and hand off in their own folder, and a fork remembers the session it came from. Trackpad scrolling in the Terminal is smooth on the Mac.

## 0.20.0

- The Files panel opens Markdown notes, HTML pages, and Artifacts beside your session, with a tidier home for Pinned, Recent, Project files, and Outputs. Notes follow your terminal theme, update when the file changes, and can be zoomed. [What's new in 0.20 →](https://ponymux.com/blog/read-what-your-agent-wrote?utm_source=github&utm_medium=readme&utm_campaign=0.20.0)
- Attach files, folders, and images to the task you start from a new Terminal, and add extra launch arguments for each agent. Drag your logins into the order you want.
- Saving is faster and no longer blocks the window, and PonyMux asks before quitting if a save is stuck.
- Claude Code, Codex, and Grok all say "Waiting for input" when they ask you something, and the context and effort shown come from each agent's own session record.

## 0.19.0

- Start an agent from a new Terminal: write the task, pick a model, effort, folder, and login, then press Enter. Your own CLI decides which models and levels you see. [What's new in 0.19 →](https://ponymux.com/blog/one-agent-two-logins?utm_source=github&utm_medium=readme&utm_campaign=0.19.0)
- Claude Code, Codex, and Grok can each have several logins. The sidebar shows usage for each, and a session comes back under the login it used when you resume, fork, or wake it.
- Export a Claude Code Artifact, and the Artifacts it links to if you want, as a folder or a zip you can open from disk.
- A yellow dot tells you when an agent's login has expired, and Remote Control shows usage and the login per session.

## 0.18.0

- Show a collection's Terminals as a tab bar above the terminal. Drag tabs to reorder them, open the overflow list when there are many, and hover a tab for a quick look. [What's new in 0.18 →](https://ponymux.com/blog/see-what-your-agent-sees?utm_source=github&utm_medium=readme&utm_campaign=0.18.0)
- Agent View: when an agent takes a screenshot or reads an image, the picture appears in a small window over its Terminal and in the Inspector. Flip through the last 20. Nothing is saved to disk.
- Each usage window marks where an even pace would have you by now, and warns you when you are ahead of it.
- The Remote Control web app shows the same pictures, and a usage panel with your plans.
- On Windows, the update button opens a dialog with the release notes and how many running agents the restart will end.

## 0.17.0

- PonyMux Pro is open: share your agents from up to 10 computers at once, and unlock the Theme Pack. Free keeps the whole app and Remote Control from one computer. [PonyMux Pro is here →](https://ponymux.com/blog/ponymux-pro-is-here?utm_source=github&utm_medium=readme&utm_campaign=0.17.0)
- The Theme Pack adds eight themes and eight cursor effects.
- A Claude Code background session that reports itself idle no longer counts as busy.

## 0.16.0

- Remote Control: watch your agents from your phone or any browser at my.ponymux.com, on Mac and Windows. Take over to type, send files and images, and change a Terminal's text size. It's free from one computer. [What's new in 0.16 →](https://ponymux.com/blog/answer-your-coding-agent-from-your-phone?utm_source=github&utm_medium=readme&utm_campaign=0.16.0)
- Collapse the sidebar to a slim strip of icons and hover over it to peek it open. Agent Integrations now sit at the bottom, one line per agent.
- Resume an archived or trashed Terminal in one click, create a Terminal directly in any List, and wake every suspended agent at once with Wake All.
- Change one Terminal's text size without touching the others.
- Pasted file paths are escaped for the shell in front, and the first Esc after launch reaches the Terminal.

## 0.15.0

- Select several Terminals and they appear side by side, live. Click a pane to type in it without leaving the group, drag a pane's title bar to reorder, and wake every sleeping Terminal in the selection at once. It's off until you pick a layout from the Preview Layout button in the toolbar. [What's new in 0.15 →](https://ponymux.com/blog/watch-several-agents-at-once?utm_source=github&utm_medium=readme&utm_campaign=0.15.0)
- PonyMux now runs on Intel Macs as well as Apple silicon, on macOS 14 or later.
- Press ⌥⌘A, or use the status bar, to select every Terminal in a list. Back and Forward remember a multi-selection, and Esc leaves it.
- Mark a pull request ready for review, or turn it back into a draft, from its ⋯ menu in the Inspector.
- Each agent's usage limits fit in one ring, with the longer window on the outside. When a ring is empty it says why, and a click retries.
- Agents that handle large images stay in sync, Codex sessions and agents with a queued message no longer get stuck on running, and your own Claude Code settings are kept in new Terminals. The cursor no longer blinks by default; turn it back on in Settings → Terminal.
- PonyMux for Windows gets the same multi-select preview in its own 0.15.0. [Windows release notes →](https://ponymux.com/changelog?utm_source=github&utm_medium=readme&utm_campaign=0.15.0)

## 0.14.1

- When an agent is running but PonyMux isn't receiving its status, its Terminal shows a question mark instead of looking idle. Hover the agent in the Inspector to see how to connect it.
- Forking a conversation whose transcript is gone now says so, instead of asking you to send a message first.
- Unresolved Codex comments on an earlier commit still show on the pull request, and every pull request an agent opens in one command appears in the Inspector.
- New installs check for updates on their own, with a switch in Settings → Advanced. Checks include an anonymous install ID so we can count active installs.

## 0.14.0

- Every pull request in the Inspector shows where it stands: checks running, passed, or failing, merge conflicts, and a badge for review bots like Codex, CodeRabbit, GitHub Copilot, Gemini Code Assist, Claude, and Cursor Bugbot. Hover a row for each bot's verdict. Status is read with your GitHub CLI login and can be turned off in Settings → General. [What's new in 0.14 →](https://ponymux.com/blog/your-agent-is-done-the-pull-request-isnt?utm_source=github&utm_medium=readme&utm_campaign=0.14.0)
- Merge, close, or reopen a pull request from its row. The dialog checks GitHub again first, lets you pick a merge method the repository allows, and stays open until GitHub answers.
- Servers lists the dev servers started from the Terminal, by port. Hover one to see when, where, and how it started; stop it with one click without touching your shell or the agent.
- Pull requests and files created by subagents now appear in Pull Requests and Outputs, for Claude Code, Codex, and Grok.
- An agent you have installed but never ran shows a Connect button, with up-to-date install links.
- The working indicator stays on while a background subagent is busy, moving a Terminal to the Trash or Archive stops what's running in it, dialogs follow your light or dark theme, and the Terminal row badge no longer sits on a backing circle.

## 0.13.1

- Saving works reliably again on macOS 27: running `codex` inside PonyMux could stop your changes from being saved. If saving ever fails, PonyMux now retries on its own and lets you know in the sidebar.
- Interrupting a Claude Code turn with Ctrl+C now ends the running state, just like Esc.
- With Codex 0.163 or later, Agent integrations tells you when PonyMux's hooks need your review in Codex, so status keeps working.
- Pull requests in the Inspector are easier to scan, with the repository shown for each one and no duplicates. Long lists stay short until you expand them.

## 0.13.0

- The Inspector collects the pull requests and links the agent gave you in the running conversation, newest first, with their real titles. With GitHub CLI installed, pull requests in private repositories show their titles too. [What's new in 0.13 →](https://ponymux.com/blog/links-outputs-and-terminal-therapy?utm_source=github&utm_medium=readme&utm_campaign=0.13.0)
- Outputs keeps everything the agent made for you in one list: Claude Artifacts, pages Codex wrote, Markdown documents, files it sent, and the images, videos, and reports it pointed to. Markdown opens in the Files panel, HTML in your browser, and everything else in Quick Look.
- Terminal Therapy gives you a pistol, a hammer, a rocket launcher, the Ignite and Freeze spells, and a Bless Wand for the moments when the agent gets it wrong. Effects are drawn only on your screen; nothing is typed into the Terminal. Sounds are off by default.
- When Claude Code moves a conversation to the background with `/bg`, the Sessions panel shows it and can bring it back, even after a restart.
- Built-in ChatGPT pets are found again with the latest ChatGPT app. Selecting text in Codex copies it again. Crashes when resizing the window or switching Terminals are fixed. Animations follow your Reduce Motion setting.

## 0.12.0

- Four new cursor effects: Comet, Sparks, Afterimage, and Lightning join Warp, Tail, Sweep, and Ripple. [What's new in 0.12 →](https://ponymux.com/blog/cursor-effects-and-six-ponies?utm_source=github&utm_medium=readme&utm_campaign=0.12.0)
- Settings → Terminal → Screen Effect plays the selected effect in a live terminal with your font, cursor, and theme before you pick it.
- Ripple is bigger and lasts longer. Ripple, Comet, Sparks, and Lightning use your theme's accent color.
- Six ponies ship with the app: Mochi, Nyx, Opal, Pixel, Rex, and Mocha, so each Terminal gets its own pet without Codex or ChatGPT installed. Mochi's animations were repaired too.
- Waking a sleeping Terminal, resuming, forking, and handing off no longer pause the window, even on long Codex conversations.
- Startup work runs in the background, and a stuck lock held by another PonyMux can no longer hang launch.
- Markdown files with large images render in the background and re-render up to 20× faster when you resize or switch themes. Reopening a file picks up images that changed on disk.
- VoiceOver reads the name of every switch in Settings.

## 0.11.3

- Grok CLI support: status, approvals, search, resume, fork, handoff, the Inspector, and the usage card now work for Grok the way they do for Claude Code and Codex. [Why Grok was next →](https://ponymux.com/blog/grok-build-cli-in-ponymux?utm_source=github&utm_medium=readme&utm_campaign=0.11.3)
- The Inspector shows a Grok session's model, reasoning effort, and context used out of the total.
- Handoff is one "Handoff to…" menu, so any agent can hand off to either of the other two.
- Codex status works again with Codex 0.157 and later. PonyMux Terminals run `codex` without the shared background server, so every Terminal shows its own status.
- A subagent waiting for your approval keeps its Terminal on Waiting for you, even when the main conversation ends or starts a new turn.
- Fixed a hang when quitting or installing an update while a background Terminal is producing output, and a crash when resizing the window.

## 0.10.1

- Search now discovers all matching sessions — results load progressively so no matches are missed, even for common terms.
- Clicking a search result for an ended Terminal shows the matched transcript with highlights instead of opening a new shell.
- Resume in search mode targets the matched session. The banner shows the session name and date so you know which conversation you're resuming.
- Ended Terminals that previously auto-opened a shell now show their last conversation with Resume / Shell Only options.
- Transcript text size increased from 11pt to 12.5pt for easier reading.

## 0.10.0

- Search across your conversation history with Claude Code and Codex — find any topic you've discussed, even in sessions you closed weeks ago.
- Ended Terminals show the last conversation instead of a static screen capture. Matching messages are highlighted when navigating from search.
- Codex conversations are indexed alongside Claude Code transcripts.
- New conversations are picked up within seconds via filesystem events.
- Manage transcript index status, pause/resume, and rebuild from the new Transcript Index settings page.

## 0.9.2

- Search within the current Terminal with ⌘F, or filter Terminals by keyword with ⌘K.
- Faster switching and smoother scrolling with many Terminals open.
- Suspended agent sessions stay visible while resuming; the Clear button appears on hover.
- Drag-and-drop install with the Applications shortcut in the DMG.
- Fixed ⌘F and ⌘K search fields not receiving focus on open.
- Fixed search bar height shifting when typing.

## 0.9.0

- Terminal search view with ⌘K. Multi-token matching against Terminal names, prompts, recaps, and replies with scope pills for All, Terminals, and Archive.
- Cross-provider handoff between Claude Code and Codex. PonyMux extracts recent turns and a summary into a handoff file for the target provider.
- Quieter updates — Sparkle no longer shows a modal dialog. A sidebar button appears when a new version is ready.
- Session summary on wake — sleeping Terminals show the agent name, last activity, and a recap before you resume.
- Suspended agents survive restarts and restore on launch.
- Help menu with documentation links, feedback, and a What's New item.

## 0.8.0

- Read Markdown files beside your Terminal, including local inline images. Navigate between files, pin useful ones, and see edits update live.
- Let Claude Code or Codex open a file in your side panel with `pony open`.
- Get command-specific help with `pony help <command>` and check the app version with `pony --version`.
- Updated the terminal engine to reduce memory use and background GPU work, improve keyboard compatibility, and fix a rare freeze.

## 0.7.0

- Follow the macOS light or dark appearance automatically.
- Release GPU memory when Terminals are off screen.
- Create a Terminal while browsing Archive, Trash, or Agents.

## 0.6.0

- Find Terminals with live agents through the Agents sidebar entry.
- Choose your own reaction presets and resize the Inspector.
- Recognize sleeping sessions through the zzz badge and see the auto-resume countdown.
- Search the system symbol catalog when choosing an icon.
- Hold Back or Forward to jump through recent navigation history.

## 0.5.0

- Expanded VoiceOver support across Terminal rows, the sidebar, sessions, and Inspector.
- Added a History menu for recently visited Terminals.
- Simplified settings labels and made controls more consistent.

## 0.4.0

- Added Terminal settings for fonts, the cursor, screen effects, and shell options.
- Updated the Ghostty engine, including faster CJK text reflow.
- Added a background update checker and sidebar update button.

## 0.3.0

- Introduced a unified toolbar and browser-style Back and Forward navigation.
- Made the Inspector an independent resizable column.
- Added animated session pets.
