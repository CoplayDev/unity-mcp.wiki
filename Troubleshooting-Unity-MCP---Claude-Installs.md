# UnityMCP + Claude Code Troubleshooting Guide

## Quick Fix (TL;DR)

**Problem**: UnityMCP shows "Claude CLI not found. Set a path in this window or install the CLI, then try again."

### Install/Repair Claude Code

**macOS/Linux/WSL:**
```bash
curl -fsSL https://claude.ai/install.sh | bash
claude doctor
```

**Windows PowerShell:**
```powershell
irm https://claude.ai/install.ps1 | iex
claude doctor
```

This installs Claude Code and symlinks it at `~/.local/bin/claude` (ensure that directory is on PATH).

## Register UnityMCP

### Project-Scoped (Recommended - Team-Friendly)

Create `<your Unity project>/.mcp.json`:

```json
{
  "mcpServers": {
    "UnityMCP": {
      "command": "uv",
      "args": ["run", "--directory", "/ABSOLUTE/PATH/UnityMcpServer/src", "server.py"],
      "env": {}
    }
  }
}
```

Save this file in your Unity project root, then run `claude` _**in that project**_ and approve the server.

### User-Scoped via CLI

**macOS/Linux/WSL:**
```bash
claude mcp add UnityMCP -- uv --directory /ABSOLUTE/PATH/UnityMcpServer/src run server.py
```

**Windows:**
```powershell
$uv = (where.exe uv)[0]
claude mcp add UnityMCP -- "$uv" --directory "C:\ABSOLUTE\PATH\UnityMcpServer\src" run server.py
```

**Verify/Manage:**
```bash
claude mcp list
claude mcp remove UnityMCP  # if needed
```

## Step-by-Step Checklist

### 1. Verify CLI Installation

**macOS/Linux/WSL:**
```bash
which claude && claude doctor
```

**Windows:**
```powershell
where claude
claude doctor
```

**If not found, install with:**
```bash
npm install -g @anthropic-ai/claude-code
```

> **Note**: The native installer is recommended for PATH issues; it places a symlink at `~/.local/bin/claude`. Ensure `~/.local/bin` is on PATH.

### 2. Install uv (Required by UnityMCP Server)

**macOS/Linux:**
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
which uv
```

**Windows PowerShell:**
```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
where uv
```

**Alternative package managers:**
- Homebrew: `brew install uv`
- WinGet: `winget install --id=astral-sh.uv -e`

### 3. Register UnityMCP

#### Option A: Project Scope via .mcp.json (Best Team UX)

Create `<UnityProjectRoot>/.mcp.json`:

```json
{
  "mcpServers": {
    "UnityMCP": {
      "command": "uv",
      "args": ["run", "--directory", "/ABSOLUTE/PATH/UnityMcpServer/src", "server.py"],
      "env": {}
    }
  }
}
```

Run `claude` in that project directory and approve the server.

**If approvals get stuck:**
```bash
claude mcp reset-project-choices
```

#### Option B: User Scope via CLI

**macOS/Linux/WSL:**
```bash
claude mcp add UnityMCP -- uv --directory /ABSOLUTE/PATH/UnityMcpServer/src run server.py
```

**Windows:**
```powershell
$uv = (where.exe uv)[0]
claude mcp add UnityMCP -- "$uv" --directory "C:\ABSOLUTE\PATH\UnityMcpServer\src" run server.py
```

**List/Remove/Check:**
```bash
claude mcp list
claude mcp get UnityMCP
claude mcp remove UnityMCP
```

> **Windows Note**: If you ever add npx-based servers, wrap with `cmd /c`:
> ```powershell
> claude mcp add my-server -- cmd /c npx -y some-mcp
> ```

### 4. Unity + PATH Gotchas (Especially macOS)

**Different PATH in GUI apps**: On macOS, Unity Hub/Editor launched from Finder won't inherit your shell PATH. Two fixes:

**Launch Hub from terminal so PATH propagates:**
```bash
open "/Applications/Unity Hub.app"
```
Then start the Editor from Hub.

**Use Unity's wrapper-script approach** to set env vars for Hub/Editor, then restart both.

**WSL vs native Windows**: If Claude Code is installed only inside WSL, Windows-native Unity won't see it. Install Claude Code on native Windows or use the `.mcp.json` project scope method (no CLI required).

### 5. Deep Diagnostics (Optional)

Print the PATH inside Unity to confirm what the Editor sees:

```csharp
// Editor > Window > Developer Console will show this
UnityEngine.Debug.Log(Environment.GetEnvironmentVariable("PATH"));
```

If `~/.local/bin` (mac/Linux) or your Claude install dir is missing, use the macOS wrapper script or adjust PATH globally and restart Hub+Editor.

### 6. Clean Up Bad State

```bash
claude mcp list
claude mcp remove UnityMCP
claude mcp add UnityMCP -- uv --directory /ABSOLUTE/PATH/UnityMcpServer/src run server.py
```

**If approvals are stuck for project-scoped servers:**
```bash
claude mcp reset-project-choices
```

**For install issues:**
```bash
claude migrate-installer
claude doctor
```