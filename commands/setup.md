---
description: Connect Claude Code to the Rosply on this computer, or repair the connection
---

Connect the `rosply-agent` MCP server to the Rosply installed on this computer. Do not use the Rosply tools during setup.

1. Run `claude mcp get rosply-agent` to see whether it is registered and which `mcp_server.py` it points to.
2. Find the Rosply program folder (the one that holds `agent/mcp_server.py`; in newer downloads it is called `RSIA Engine`).
   - First read the file where Rosply notes its own folder (`path`, the Rosply started last): `%APPDATA%\Rosply\agent.json` on Windows, `~/.config/Rosply/agent.json` on Linux.
   - If that file does not exist or its folder is gone: look for `Rosply/RSIA Engine/agent/mcp_server.py` (or `Rosply-<version>/...`, take the newest) in the user's home folder, where `npx` installs it.
   - If neither works: ask the user where Rosply is. Do not search the whole disk.
3. Check that both files exist: `<folder>/agent/mcp_server.py` and the Python of its environment (`<folder>\.venv\Scripts\python.exe` on Windows, `<folder>/.venv/bin/python3` on Linux). If the environment is missing, tell the user to run the Rosply setup first and stop.
4. If the registration already points to that folder, say it is connected and stop.
5. Otherwise show the user the old and the new path, ask for confirmation, then run:

```
claude mcp remove rosply-agent -s user
claude mcp add rosply-agent -s user "<python>" "<folder>/agent/mcp_server.py"
```

(Skip the first command if nothing is registered.)

6. Tell the user to restart Claude Code.
