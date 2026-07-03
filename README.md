# 🗓️ Leave Manager MCP Server

A tiny **Model Context Protocol (MCP)** server that lets Claude (or any MCP-compatible host) check leave balances, apply for leave, and pull leave history — all through plain-English chat instead of clicking through an HR portal.

This was built as a hands-on first project to learn how MCP servers are structured: **tools**, **resources**, and how a host application like Claude Desktop discovers and calls them.

> Ask Claude: *"How many leave days does E001 have left?"* and it calls `get_leave_balance("E001")` behind the scenes, no manual lookup needed.

---

## ✨ What it does

| Tool | What it's for |
|---|---|
| `get_leave_balance(employee_id)` | Returns how many leave days an employee has left |
| `apply_leave(employee_id, leave_dates)` | Deducts leave days for the given dates, validates balance first |
| `get_leave_history(employee_id)` | Returns the list of dates an employee has already taken off |
| `greeting://{name}` *(resource)* | A friendly personalized greeting, fetched on demand |

Data is currently an **in-memory dictionary** (resets every time the server restarts) — intentional for this first version, to keep the MCP concepts front and center before adding a real database.

---

## 🖼️ How it fits together

![Architecture diagram](./architecture.svg)

Claude Desktop acts as the **MCP host**. It talks to this server over stdio using JSON-RPC, decides which tool your message needs, calls it locally on your machine, and reads back the result — nothing goes over the network.

---

## 🎥 See it in action

Full working chat with Claude Desktop using this server: **[View the conversation](https://claude.ai/share/0b6ba4ff-2607-4204-b182-82bdfa5b4161)**

---

## 🚀 Getting started

### 1. Clone and set up

```bash
git clone https://github.com/Abhi-debug123/leave-manager-mcp-server.git
cd leave-manager-mcp-server
```

### 2. Install dependencies

Using [`uv`](https://docs.astral.sh/uv/) (recommended):

```bash
uv venv
uv pip install -r requirements.txt
```

Or with plain pip:

```bash
pip install -r requirements.txt
```

### 3. Test it locally with MCP Inspector

```bash
uv run mcp dev main.py
```

This opens a browser-based inspector where you can call each tool directly, no Claude Desktop required.

### 4. Connect it to Claude Desktop

Open your `claude_desktop_config.json` (find it via **Claude Desktop → Settings → Developer → Edit Config**) and add:

```json
{
  "mcpServers": {
    "leave-manager": {
      "command": "uv",
      "args": [
        "--directory",
        "/absolute/path/to/leave-manager-mcp-server",
        "run",
        "main.py"
      ]
    }
  }
}
```

Fully quit and reopen Claude Desktop. You should see `leave-manager` listed under **Settings → Developer → Local MCP servers** with a `running` badge.

### 5. Try it

Start a new chat in Claude Desktop and ask:
- "What's E001's leave balance?"
- "Apply leave for E002 on 2025-08-15 and 2025-08-16"
- "Show me E001's leave history"

---

## 🧱 Tech stack

- Python
- [`mcp`](https://pypi.org/project/mcp/) — the official Model Context Protocol SDK (FastMCP)
- [`uv`](https://docs.astral.sh/uv/) for dependency/environment management

---

## 🛣️ Possible next steps

- Swap the in-memory dict for SQLite so data persists across restarts
- Add `cancel_leave()` and `list_all_employees()` tools
- Add basic date validation (no past dates, no duplicates)

---

## 📄 License

MIT — feel free to fork and build on this.
