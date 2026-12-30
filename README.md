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

## Call mode

Only when you ask for it; otherwise everything stays text. Say or write `start a Rosply call`.

- In Claude Desktop or claude.ai/code, press **Talk to Claude** first: Claude speaks, Rosply does the work.
- In a terminal, Rosply listens and speaks. Say `let's stop this call` to end it.

Call mode needs a Rosply version that has it. With an older one the plugin keeps working in text.

## Good to know

- The model is the one you are using in Claude Code. No OpenRouter key is needed.
- Screen pictures are sent to Claude, under your Claude account.
- While Rosply works, terminal windows are minimised so they do not cover the screen.
- To stop, press `Esc` in Claude Code.

---

Made by Harkixsha
