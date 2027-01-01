# Rosply Agent: Claude Code plugin

<a href="media/rosply-claude-code.mp4"><img src="media/preview.webp" alt="Claude Code asks, Rosply does it on the screen: a 3D flight to the Matterhorn, a note, then a form fixed and tested" width="100%"></a>

<p align="center"><a href="media/rosply-claude-code.mp4"><b>▶ Watch the whole video, with sound</b></a></p>

**Give Claude Code a mouse.** Claude Code lives in the terminal; with Rosply it can also see your screen, move the pointer, type, click and open apps. Claude does the thinking, Rosply does the doing. It uses the Claude account you already have, so no other model key is needed.

[Rosply on GitHub](https://github.com/harkixsha/rosply) · [Documentation](https://rosply.com/docs#claude-code) · [rosply.com](https://rosply.com)

## What you need

| | |
|---|---|
| **Rosply** | The program this plugin talks to. Free: see [harkixsha/rosply](https://github.com/harkixsha/rosply) |
| **Claude Code** | Installed and signed in |
| **Computer** | Windows 10 or 11, or Linux with an X11 session |

## Install

**1. Install Rosply** (needs [Node.js 18 to 24](https://nodejs.org)):

```
npx github:harkixsha/rosply
```

The setup starts by itself. When it finishes, press **Start Rosply**.

**2. Connect it.** Either of these:

* **From Rosply:** **Settings** → **Claude Code** → **Set up automatically**.
* **From Claude Code**, one command at a time:

  ```
  /plugin marketplace add harkixsha/rosply-agent-plugin
  /plugin install rosply-agent@harkixsha-plugins
  /rosply-agent:setup
  ```

**3. Restart Claude Code.**

`/rosply-agent:setup` finds your Rosply by itself: it reads the folder Rosply noted when it last started, then looks in your home folder. It asks you before changing anything.

## Use it

Write what you want, the way you would say it:

```
Show me the Matterhorn in 3D on Google Earth, then write a note about it
The contact form on my site is broken: fix it, then try it in the browser
Open the Downloads folder and tell me what is there
Make a chart of the sales in this spreadsheet
```

| Command | What it does |
|---|---|
| `/rosply-agent:do <task>` | Does a task on your computer |
| `/rosply-agent:screen` | Looks at the screen and tells you what is on it, without touching anything |
| `/rosply-agent:setup` | Connects Claude Code to Rosply, or repairs the link after you move it |
| `/rosply-agent:stop` | Stops Rosply and brings back the minimised terminal windows |

## Talk to it (recommended)

1. Open Claude Code from the **Claude app for Windows**, in the **Code** area of the app.
2. Press the **live mode** button (**Talk to Claude**) in the box at the bottom right, circled in red below.

   ![The live mode button in the Claude app](images/live-mode-button.png)

3. Say: **"Start a session with Claude Code and tell him to start Rosply."**
4. When it asks for access or confirmation, say **"Yes"**. If a permission request shows on screen, approve it there: a spoken yes cannot.
5. Now just talk. Say **"stop"** to end, or press `Esc` twice.

The live mode button is a Claude feature, in beta on some Claude plans. In a terminal you can use `/voice call`, then say **"Start Rosply"**. Voice starts only when you ask for it.

| | Live mode (Claude app) | Terminal `/voice call` |
|---|---|---|
| Speed of the work | same | same |
| Starts talking right away | yes | no |
| Stops when you talk over it | yes | no |
| Voice | soft | standard |

## The tools Claude gets

You do not call these yourself: you ask for something, and Claude picks them.

| Tool | What it does |
|---|---|
| `get_screen_info` | Screen size, memory and working instructions |
| `screenshot` | A picture of the screen with a coordinate grid |
| `screenshot_zone` | An enlarged piece of the screen, for small things |
| `execute_action` | Click, drag, scroll, type, press keys, open apps, clipboard, save files; returns the screen afterwards |
| `learn` | Runs a short script (held keys, games, repeated input) and can save it as a routine |
| `voice_call` | Speaks to you and listens to your answer, in call mode |
| `show_status` | Writes a few words on the Rosply bar |
| `emergency_stop` | Stops at once and restores the terminal windows |

Call mode, clicking controls by name, typing with Enter, working in small pieces, learned routines and the status text need a recent Rosply. With an older one the plugin keeps working with the basic actions.

## While it works

* A bar at the top of the screen shows the current step, and terminal windows are minimised to stay out of the way.
* **Press `Esc` twice** to stop it.
* The first 20 to 30 seconds after starting Rosply are a bit slower. After that it speeds up.
* Feels slow? Try the **Sonnet** model: type `/model` and choose Sonnet.
* The screen pictures are sent to Claude, under your Claude account. Watch it while it works and keep backups.

## If something does not work

| Problem | Try this |
|---|---|
| The Rosply tools are not there | Run `/rosply-agent:setup`, then restart Claude Code |
| You moved or updated Rosply | Run `/rosply-agent:setup` again, or in Rosply: **Settings** → **Claude Code** → **Repair the connection** |
| Setup says the environment is missing | Run the Rosply setup first |
| A spoken "yes" is not accepted | Approve the permission request on the screen |

## Update or remove

```
/plugin marketplace update harkixsha-plugins
/plugin uninstall rosply-agent@harkixsha-plugins
claude mcp remove rosply-agent -s user
```

The first updates the plugin, the other two remove it and its connection (the last one goes in a terminal).

---

Made by Harkixsha. Questions: **support@rosply.com**

Claude Code is a trademark of Anthropic. Rosply is not affiliated with or endorsed by Anthropic.
