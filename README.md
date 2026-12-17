<div align="center">
  <a href="https://youtu.be/oC4HEHpa6O8">
    <img src="https://img.youtube.com/vi/oC4HEHpa6O8/0.jpg" alt="openSkydive GitHub: OpenAI Skydive Just Got a $0 Windows Rival That Reads 10x Smarter!">
  </a>
  <h3>📺 <a href="https://youtu.be/oC4HEHpa6O8">Watch the full tutorial on YouTube</a></h3>
</div>

# openSkydive — Local Windows AI Desktop Agent (MCP + Accessibility Tree)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://github.com/ThinkFlowLab/openSkydive)
[![Platforms](https://img.shields.io/badge/OS-Windows%20%7C%20macOS%20%7C%20Linux%20X11-0ea5e9.svg)](#installation--setup)
[![MCP Ready](https://img.shields.io/badge/MCP-Antigravity%20%7C%20Claude%20Code-10b981.svg)](#installation--setup)

> **openSkydive** (`ThinkFlowLab/openSkydive`) is an open-source desktop AI agent that pairs live screenshots with native Windows button trees through the `openJiuwen` harness—letting coding agents like Google Antigravity and local models control real Windows applications via MCP.

---

## 📊 Production Test Workflows

| Workflow | Capability Tested | Input Artifact | Expected Deliverable |
| :--- | :--- | :--- | :--- |
| **Code Editor Button Finder** | Compares real button boxes against pixel guesses | Live code editor window layout | Interactive visual overlay showing click accuracy |
| **Locked App Safety Check** | Blocks reading outside one chosen app window | Calculator lock plus hidden secret notes | Security pass-fail table with masked tokens |
| **Three-Mode Speed Check** | Compares preview, guided, and active file sorting | Everyday folder cleanup instruction | Step table and speed comparison chart |

---

## 🛠️ Installation & Setup (Google Antigravity)

### Step 1: Install openSkydive & Local Vision Model
*(Gives openSkydive `qwen2.5vl:3b` (`2.4 GB`) so it can read screens offline without cloud API keys.)*

```text
Install openSkydive from https://github.com/ThinkFlowLab/openSkydive on my Windows PC. Check if Git, Python 3.11+, Node.js, Rust, uv, .NET 4.8, and Visual Studio C++ Build Tools are installed, run scripts\build-exe.ps1 -Install in PowerShell, pull qwen2.5vl:3b in Ollama, set OPENSKYDIVE_PROVIDER="ollama" and OPENSKYDIVE_MODEL="qwen2.5vl:3b", and run openskydive.exe --doctor --ping.
```

### Step 2: Connect openSkydive MCP to Google Antigravity
```text
Add the openSkydive MCP server to my Google Antigravity MCP configuration using "%LOCALAPPDATA%\openSkydive\openskydive.exe" with the "--mcp" argument, verify the config is valid, and tell me when it is ready.
```

**One Manual Click Required:** Launch **openSkydive** (`Ctrl + Shift + Space` or tray icon) and turn on:  
**Settings → Privacy and safety → Let other agents use openSkydive (MCP)**

---

## 🤖 Agent Review Prompts (Copy-Paste into Google Antigravity)

### 1. VS Code Control Drift Auditor
*Input: `inputs/1_vscode_control_drift.json` · Output: `outputs/1_vscode_control_drift.html`*
```text
Use openSkydive to inspect my open VS Code window. Compare where the real buttons sit against screenshot-only guesses, and save an interactive visual report showing the difference.
```

### 2. Private-Mode Sandbox & Secret Redaction Audit
*Input: `inputs/2_private_sandbox_audit.txt` · Output: `outputs/2_private_sandbox_audit.md`*
```text
Lock openSkydive Private Mode to Windows Calculator, try reading Notepad and clicking outside Calculator, test the fake API keys from the audit file, and save a pass/fail table with masked log results.
```

### 3. Three-Mode Execution Diff Lab
*Input: `inputs/3_execution_mode_diff.txt` · Output: `outputs/3_execution_mode_diff.csv` & `outputs/3_execution_mode_diff.svg`*
```text
Run the folder-cleanup task one by one in Dry Run, Guide, and Act modes using openSkydive, then save the step counts, approval prompts, and speeds into a table and comparison chart.
```

---

## 🔧 Optional: Manual Setup (PowerShell & JSON)

If you prefer running setup commands manually instead of using Google Antigravity (or downloading the pre-built installer from [ThinkFlowLab/openSkydive Releases](https://github.com/ThinkFlowLab/openSkydive/releases)):

```powershell
git clone https://github.com/ThinkFlowLab/openSkydive
cd openSkydive
Set-ExecutionPolicy -Scope Process Bypass -Force
scripts\build-exe.ps1 -Install

ollama pull qwen2.5vl:3b
$env:OPENSKYDIVE_PROVIDER="ollama"
$env:OPENSKYDIVE_MODEL="qwen2.5vl:3b"

& "$env:LOCALAPPDATA\openSkydive\openskydive.exe" --doctor --ping
```

Manual MCP config entry (`mcpServers`):

```json
{
  "mcpServers": {
    "openskydive": {
      "command": "%LOCALAPPDATA%\\openSkydive\\openskydive.exe",
      "args": ["--mcp"]
    }
  }
}
```

---

## 💡 Practical Use Cases

- 🎯 **Accessibility-Aware Clicking**: Locate real IDE Run buttons and panels without raw pixel guessing.
- 🔗 **MCP Agent Bridge**: Let Google Antigravity, Claude Code, Codex, or Cursor drive Windows apps directly.
- 🛡️ **Single-App Private Mode**: Lock the agent to one window while keeping email, browsers, and notes invisible.
- 🚦 **Dry Run & Guide Modes**: Preview every step safely or follow on-screen highlights before clicking.
- 🛑 **Instant Kill Switch**: Press `Esc` twice or nudge your mouse to freeze execution immediately.

---

## 🗺️ Future Feature Roadmap

- 🎙️ **Full-Duplex Voice Interruption**: Redirect tasks mid-flight by speaking over the agent.
- 🧠 **Offline Speech Dictation**: Local Whisper voice input without cloud speech routing.
- 🪟 **Signed Windows Installer**: Official code-signed releases without SmartScreen prompts.
- ⚡ **Sub-9B Tool-Call Tuning**: Better multi-step dialog handling for compact local models.

---

**Keywords:** openai skydive, chatgpt skydive, skydive chatgpt, freefall github, skydive windows, skydive ai, open skydive, openai skydive demo, skydive local ai, claude skydive, openai computer use, openskydive, openskydive github, openskydive mcp, free skydive alternative, skydive open source, openai skydive alternative, opendive, openai skydive github, what is openai skydive, openai skydive pricing, open source skydive, gpt skydive, freefall setup, skydive price, freefall agent
