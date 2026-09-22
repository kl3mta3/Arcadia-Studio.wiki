# AI assistants (MCP)

WYSICRAFT can let an AI assistant such as **Claude**, **ChatGPT** or another app that supports **MCP** look at your open project and change it: add controls, write scripts, run Preview, export, and more. You can watch every change appear on the canvas, and **Undo** works on them like your own edits.

MCP (Model Context Protocol) is a standard way for AI apps to use tools. WYSICRAFT includes an MCP server, so there's nothing else to install.

## Before you start

You need an AI app that:

- runs **on this same computer** (a desktop app or command-line tool, not a website only), and
- supports **MCP servers over HTTP** with an **Authorization header**.

Examples include Claude Desktop, Claude Code and other MCP-capable desktop tools. Web-only chat pages can't reach it.

## Step by step

1. In WYSICRAFT, click the blue **Start MCP server** button in the toolbar.
2. A window opens with the connection details. Click **Copy connection config**.
3. Open your AI app's MCP or connector settings and paste the configuration as a new server. The exact place differs between apps; look for "MCP servers", "Connectors" or "Tools". The pasted text looks like this, with your own port and token:

   ```json
   {
     "mcpServers": {
       "wysicraft": {
         "type": "http",
         "url": "http://127.0.0.1:PORT/mcp",
         "headers": { "Authorization": "Bearer YOUR_TOKEN" }
       }
     }
   }
   ```

4. Back in WYSICRAFT, click **Check connection** to confirm the server responds. Once your AI app connects, its name appears in the window under recently connected clients.
5. Ask your assistant for something, for example:
   - "Look at my WYSICRAFT project and add a Close button in the top-right corner that closes the screen."
   - "Make a shop screen with an item list and a Buy button that runs a server script."
   - "Validate the project and fix any errors."

When it's running, the toolbar button turns green and says **MCP running – connect**. Click it any time to see the connection details again.

## Things to know

- **A new token every time.** Each start uses a new port and access token. After restarting WYSICRAFT or the MCP server, copy the new configuration into your AI app again.
- **Closing the connection window keeps the server running.** Use **Stop MCP server** in that window to disconnect. Closing WYSICRAFT also stops it.
- **Keep the token private.** Anyone with it can read and edit your open project, including server scripts. It only works on your computer, and web pages can't use it.
- **Your project, your call.** The assistant edits the project that's open in WYSICRAFT. It saves only when asked (or when you press Save). Every change can be undone.
- **Finish what you're doing first.** If you're mid-drag or typing in a field when the assistant makes a change, it asks the assistant to wait.

## What the assistant can do (reference)

| Tool | Purpose |
| --- | --- |
| `get_project` | Read screens, controls, scripts, images, the current selection and a revision number |
| `get_schema` | Controls, properties, actions, starters and edit formats it can use |
| `apply_edits` | Make up to 128 changes at once, applied only if the whole batch is valid (one Undo step) |
| `undo`, `redo` | Undo or redo |
| `validate_project` | List validation errors |
| `save_project`, `save_project_as` | Save the project file |
| `export_project` | Export a JAR, installation ZIP, portable pack or KubeJS files (to `%LOCALAPPDATA%\WYSICRAFT\McpExports`) |
| `import_asset` | Import a PNG from your computer |
| `preview_control` | Open Preview, fire an event, capture a screenshot, close |
| `minecraft_test_control`, `get_test_status` | Start, apply, open/close, run commands in, and stop the Minecraft test, and read its logs |
| `get_templates`, `apply_template` | Use the script templates |
| `project_control` | Create or open a project (after saving the current one) |

Edits include adding and changing screens, controls, scripts and events, the Main screen, project settings, components, starters and align/distribute. Every edit request includes the revision number the assistant last read. If you changed something in the meantime, the edit is refused and the assistant rereads the project, so it never overwrites your work blindly.

Server actions in Preview stay simulated even when an assistant triggers them. Project text and scripts are treated as data, not instructions to the assistant.
