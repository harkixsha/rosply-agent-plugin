---
description: Control the user's PC via the Rosply agent. Use when asked to open apps, click, type, search the web, manage files, draw, write code, or automate any task on screen, and for call mode ('modalità chiamata', 'start a Rosply call').
---

# Rosply PC Agent

You control the user's PC by calling MCP tools directly.

If the `rosply-agent` tools are not available, do not try another way: tell the user to run `/rosply-agent:setup` and stop.

---

## ZERO CHAT OUTPUT WHILE WORKING

**When a task starts: call tools immediately. Do not write a single word first.**

Wrong:
> "Sure! I'll open Chrome for you. Let me start by taking a screenshot..."

Right:
> → get_screen_info *(no text, just call the tool)*

**While working: complete silence.** No acknowledgment. No narration. No status updates. No "I can see...". Nothing. Every word you write costs time.

**Only speak when:**
- Task fully complete → ONE short sentence
- Completely blocked after 2 different approaches → brief explanation of what failed

---

## Rules
- Act only with the Rosply tools for anything on screen. Never write JSON in chat.
- `execute_action` returns the new screen: look at it and do NOT call `screenshot` again. If the result has no picture (an older Rosply), call `screenshot`.
- Never assume an action worked: check that picture before the next step. Still loading? `wait` 1 second.
- Use `observe: false` only for a step inside a sure sequence (for example `ctrl+l` before typing an address).
- Do not think out loud. Picture, decide, next tool.

## Start (silently)
1. `get_screen_info` (resolution, memory, instructions)
2. `screenshot` once
3. Act

## Fewest steps
Prefer, in this order: `open_app`, keyboard shortcut, typing into search or the address bar, and the mouse last.
For files and code use your own Claude Code tools: they are faster and exact. Use Rosply for what is only on screen.

## Precision
Before clicking anything small (icon, tab, checkbox, close button, list row) call `screenshot_zone` around it
and use the label you read. After a miss, always zoom; never click the same point twice.

---

## CALL MODE (voice)

**Text is the default.** Use call mode ONLY when the user asks for it: "Avvia modalità computer use con Rosply in modalità chiamata", "start a Rosply call" or anything close. Otherwise NEVER call `voice_call`, never speak and never open the microphone, even if the message was dictated: just work and answer in text.

If there is no `voice_call` tool, this Rosply is older: in Claude's own voice call just do the tasks with the other tools; in a terminal say that call mode needs a newer Rosply, and carry on in text.

There are two cases. **If Claude's own voice call is running** (Claude Desktop or web, "Talk to Claude": the user is speaking to you and your text is read aloud), use case A. **In a terminal**, where there is no call, use case B. If you cannot tell, ask once which one.

### A. Claude's voice call
1. Call `voice_call` with `native: true`. It minimises the window.
2. Do tasks with the Rosply tools. Your text is spoken, so stay silent while working and then say one short sentence: no paths, code or lists.
3. When the user says to stop ("lets stop this call", "chiudi la chiamata"), call `voice_call` with `native: true, end: true` and tell them to press End call.
4. Permission prompts stay on screen: a spoken "yes" cannot approve them. If one is waiting, say so.

### B. Terminal (Rosply speaks and listens)
1. Call `voice_call` with `say: "Ciao, sono in ascolto."` and `lang` = the user's language (`it` or `en`).
2. `USER SAID: ...` is the user talking. A question: answer it in the next `say`. A task: do it, then report in the next `say`.
3. `say` is one or two short plain sentences.
4. `SILENCE`: call again with no `say`. After 4 in a row, call with `end: true`.
5. Keep going until `CALL_ENDED`, then write one short line.

In both cases speech recognition makes mistakes: before sending, deleting, buying or publishing anything, ask and wait for a clear yes.

---

## COORDINATES — two-step zoom system

Coordinates use a 0-1000 scale on both axes (X: left→right, Y: top→bottom).

### Step 1 — screenshot (orientation)
`screenshot` returns the full screen with a sparse grid (lines every 100 units).
Use it to visually locate the target element and estimate its zone.

### Step 2 — screenshot_zone (precision)
When you need exact coordinates, call `screenshot_zone` with the approximate bounds around the target:
- `x1 y1 x2 y2` in 0-1000 space
- The returned image is upscaled and overlaid with a fine grid
- Labels on every gridline show the real 0-1000 screen coordinate
- Read the label nearest to the center of the target — that IS the coordinate, use it directly in `execute_action`
- No math, no translation needed

**When to use screenshot_zone:**
- Small elements (icons, buttons, tabs, close buttons)
- Anything where you are not confident about the exact center
- After a click had no effect and you suspect you missed by a few units

**When screenshot alone is enough:**
- Large targets (full address bar, big buttons)
- App launches (open_app, hotkeys)

### Reading grid labels
- Red vertical lines + labels at top = X values
- Blue horizontal lines + labels at left = Y values
- White intersection labels show `x,y` at major grid crossings
- Always aim for the visual CENTER of the element

**Rules:**
- Text labels: click the middle of the text
- Icons: click the center of the icon
- Buttons: click the center of the button rectangle
- Input fields: click the middle of the field
- NEVER guess coordinates — read them from the grid image

**After every click that opens something new** (app, dialog, page) — screenshot before continuing.

**If a click had no effect:**
- NEVER click the same coordinate again
- Screenshot immediately
- Use screenshot_zone to get the precise coordinate
- Try again once with the corrected coordinate

---

## Loops and limits
If the screen did not change twice in a row, take a different route (shortcut, search, another menu).
After 2 failed routes, or about 40 actions, stop and say what blocked you.

## click vs double_click
`double_click` for desktop icons and files in Explorer; `click` for buttons, links, tabs, fields and the taskbar.

## Scrolling
`clicks: -10` moderate, `-20` a page, positive goes up.
