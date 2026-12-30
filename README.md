# Rosply Agent - Claude Code Plugin

Control your computer from Claude Code. Rosply provides the eyes (screen capture) and hands (mouse, keyboard, apps). Claude Code provides the brain.

## Requirements

- [Rosply](https://rosply.com) set up on your computer (Windows 10/11, or Linux with X11)
- Claude Code, installed natively

## Install

1. In Claude Code:

   ```
   /plugin marketplace add harkixsha/rosply-agent-plugin
   /plugin install rosply-agent@harkixsha-plugins
   ```

2. Connect it to your Rosply. Either run the script that comes with Rosply (`windows-setup\claude-setup.bat`, or `bash linux-setup/claude-setup.sh`), or run `/rosply-agent:setup` in Claude Code.

3. Restart Claude Code.

## Commands

| Command | What it does |
|---|---|
| `/rosply-agent:setup` | Connects Claude Code to your Rosply, or repairs the connection after you move it |
| `/rosply-agent:do <task>` | Does a task on your computer |
| `/rosply-agent:screen` | Looks at the screen and tells you what is on it |
| `/rosply-agent:stop` | Stops Rosply and brings back the minimised terminal windows |

You can also just describe what you want:

```
Open Chrome and search for the latest AI news
```

## Live mode (voice) - recommended

1. Open Claude Code from the **Claude app for Windows**. Make sure you are in the **Code** area of the app first.
2. Press the **live mode** button (**Talk to Claude**) in the box at the bottom right, circled in red below.

   ![The live mode button in the Claude app](images/live-mode-button.png)

3. Say: **"Start a session with Claude Code and tell him to start Rosply."**
4. When it asks for access or confirmation, say **"Yes"**. If a permission request shows on screen, approve it there: a spoken yes cannot.
5. Now just talk. Say **"stop"** to end, or press `Esc` twice.

The live mode button is a Claude feature, in beta on some Claude plans.

**Note:** the first 20-30 seconds after starting Rosply are a bit slower. After that it speeds up.

## Live mode or terminal?

The work itself takes the same time in both. Live mode only *feels* faster:

| | Live mode (Claude app) | Terminal `/voice call` |
|---|---|---|
| Speed of the work | same | same |
| Starts talking right away | yes | no |
| Stops when you talk over it | yes | no |
| Voice | soft | standard |

## Other ways

- **Terminal, voice:** use `/voice call`, then just say **"Start Rosply"**.
- **Text:** just type what you want done, in the app or in a terminal.

Voice starts only when you ask for it.

## Newer features

Call mode, exact clicks, typing with Enter, working in small pieces, learned routines and the status text on the overlay need a newer Rosply version. With an older one the plugin keeps working with the basic actions.

## Good to know

- The model is the one you are using in Claude Code. No OpenRouter key is needed.
- Screen pictures are sent to Claude, under your Claude account.
- While Rosply works, terminal windows are minimised so they do not cover the screen.
- To stop, press `Esc` in Claude Code.

---

Made by Harkixsha
