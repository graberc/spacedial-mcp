# SpaceDial MCP: let your AI assistant see what fills your drive

SpaceDial is a free Windows app that shows what fills your C: drive and helps you free space safely. Its built-in local MCP server lets an AI assistant look at your drives, programs, caches and big files and **propose** a cleanup plan. The assistant can never delete anything: you approve every step yourself in the SpaceDial window.

[![Get it from Microsoft](https://get.microsoft.com/images/en-us%20dark.svg)](https://apps.microsoft.com/detail/9NTSVR8FJBN0?cid=github)

```
winget install 9NTSVR8FJBN0
```

Store ID `9NTSVR8FJBN0`. The same Store page: https://apps.microsoft.com/detail/9NTSVR8FJBN0?cid=github

![SpaceDial shelf of boxes](images/home.png)

> This repository holds documentation only. SpaceDial is free, closed-source freeware; its source code is not published here.

## What SpaceDial does

- Shows every drive as a shelf of boxes (games, apps, caches, files left behind), sized by the space they use.
- A short, ordered cleanup plan. Each step asks before it does anything, and most go to the Recycle Bin with an undo in History.
- Finds duplicate files, old build folders, crash dumps, huge logs and what uninstalled programs left behind.
- Browse files by size and type from a file index made when you scan.
- Diagnostics: odd files, unsigned programs and start-up items, explained in plain words.
- No account, no ads, no tracking.

![A cleanup step waiting for your approval](images/cleanup-step.png)

## Connect your AI assistant

SpaceDial is its own MCP server: the assistant starts `spacedial.exe --mcp` and talks to it over stdio. The Microsoft Store version adds a `spacedial.exe` command to Windows (an "app execution alias", declared in its package manifest), so you do not need to know where the app is installed.

**Before you start:** install SpaceDial from the Store, start it once and press SCAN on a drive, so there is something to look at. No setting has to be switched on first: the AI access level defaults to **Look and suggest plans**. You can change it on the **Connect** page (the **AI** button, top right).

The easiest way is inside SpaceDial: the **Connect** page has one row each for Claude Desktop, Cursor, VS Code, ChatGPT app and Codex, and Claude Code, a **Connect** button for each, and a **Test** button that starts the server the way an AI app would.

### Claude Code

```
claude mcp add --scope user spacedial -- spacedial.exe --mcp
```

### Claude Desktop

Open **Settings > Developer > Edit Config** in Claude Desktop (this opens `claude_desktop_config.json`) and add the server. Restart Claude Desktop afterwards.

```json
{
  "mcpServers": {
    "spacedial": {
      "command": "spacedial.exe",
      "args": ["--mcp"]
    }
  }
}
```

### Cursor, VS Code and other clients

Most MCP clients accept the same `mcpServers` block (Cursor: `~/.cursor/mcp.json` or Settings > MCP). In VS Code the top-level key is `servers` and the entry needs `"type": "stdio"`:

```json
{
  "servers": {
    "spacedial": {
      "type": "stdio",
      "command": "spacedial.exe",
      "args": ["--mcp"]
    }
  }
}
```

The ChatGPT desktop app and Codex read `~/.codex/config.toml`:

```toml
[mcp_servers.spacedial]
command = "spacedial.exe"
args = ["--mcp"]
```

If a client cannot find `spacedial.exe` (some clients do not use your normal PATH), use SpaceDial's Connect page, which writes the right command for your copy. If you run SpaceDial from a plain `.exe` instead of the Store, use that file's full path as `command`.

Then ask your assistant: "Why is my C: drive full?"

## Tools

21 tools. Nothing here deletes, uninstalls or clears anything. SpaceDial also offers three ready-made prompts: Why is my drive full, Find things that waste space, Plan a cleanup.

| Tool | Kind | What it does |
|---|---|---|
| `get_capabilities` | look only | SpaceDial version, your access level, when the last scan was saved and what is not available yet. |
| `list_drives` | look only | Fixed drives: size, free and used GB, scanned folder boxes, the Recycle Bin limit, and encryption (BitLocker): on, off, encrypting, suspended or unknown. |
| `get_overview` | look only | Start here. |
| `list_items` | look only | Boxes with filters and paging, as compact rows. |
| `get_item` | look only | Everything about one box: its safety rating and why, where it lives, the action SpaceDial would run and its undo, or how_to: what the person can do when SpaceDial cannot. |
| `refresh_scan` | look only | Reads what is installed and measures caches again (about a minute), then saves SpaceDial's own scan. |
| `get_history` | look only | What was cleaned through SpaceDial (by the person, including steps from an AI plan), newest first. |
| `get_activity_log` | look only | This connector's own log of tool calls (time, client, tool, ok, error code), newest first. |
| `list_plans` | look only | Cleanup plans proposed so far, newest first, with how far each step has got. |
| `get_plan` | look only | A plan with every step and its state (proposed, approved, declined, done, failed). |
| `propose_plan` | saves a plan or note | Saves 1 to 50 cleanup steps. |
| `add_note` | saves a plan or note | Saves a short plain-words note for a box or a space bug (600 characters). |
| `show_in_app` | saves a plan or note | Points the person at a box: the SpaceDial window offers a SHOW button on its status line. |
| `list_folder` | look only | What is inside a folder, from the file index: its subfolders with size, % of the folder, file count and last change. |
| `largest_files` | look only | The biggest files from the file index, biggest first, with filters. |
| `file_types` | look only | Space per file type (extension) from the file index: count, GB, % and what the type is. |
| `find_files` | look only | Finds files and folders by name, type, size or age. |
| `find_duplicates` | look only | Groups of identical files (1 MB+) from the last duplicate search in SpaceDial: where each copy is, which one it would keep, what the others free. |
| `what_changed` | look only | What grew and shrank on a drive since the drive scan before the last one: the folders that grew and shrank most, new big files and files that grew. |
| `find_space_bugs` | look only | Things that quietly waste space, from the file index: old build folders, crash dumps, huge logs, forgotten virtual disks, installers, downloads saved twice, old disk images, Windows' hidden space. |
| `get_last_diagnostics` | look only | The report of the last Diagnostics run the person did in SpaceDial (read-only; you cannot start one): which level, when, the findings worth a look and the space ones with a short explanation, and how... |

## What the AI can and cannot do

- **It can** see your boxes (programs, games, caches, folders) with size, last use and a safety rating with the reason; see your drives, how full they are and whether they are encrypted; read the file index (names and sizes only, never what is inside a file); and save a cleanup plan and short notes for you to read.
- **It cannot, ever:** delete, uninstall, clear a cache, run a command or start a program. A plan is only a list. You approve or decline each step in the SpaceDial window, and nothing is removed until you do. Anything removed through SpaceDial is logged, and most can be undone from History.
- Three access levels you pick: **Off**, **Look only**, **Look and suggest plans** (default). The choice is saved at once.
- **Keep private:** folders you add are hidden from the AI entirely. Files named like private papers (tax forms, IDs, bank statements, password lists, keys) are always left out of every answer.
- A small note in the corner of your screen tells you, in plain words, whenever an AI app is using SpaceDial.

## Privacy

- Scans, file index, plans and logs stay on your PC. No account, no ads, no analytics. The AI sees names, sizes and dates, never file contents.
- Data leaves your PC only when you start it: a feature suggestion you send, or an optional AI engine you connect yourself. Coffee purchases are handled by Microsoft.
- Full policy: https://denverboardgamers.com/spacedial/privacy

## Requirements

Windows 10 (version 2004 or later) or Windows 11, 64-bit. Some "last used" dates need Windows 11.

## Support

- Bug reports and questions: [GitHub Issues](https://github.com/graberc/spacedial-mcp/issues) on this repository.
- Email: help@dtcwebai.com

## About this repository

SpaceDial is free and closed-source, made by DTC Web AI. This repository contains documentation and configuration examples only, under the MIT License (see [LICENSE](LICENSE)). The app itself is separate proprietary freeware.
