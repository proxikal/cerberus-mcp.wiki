# Welcome to Cerberus

**Cerberus** is the Model Context Protocol (MCP) server designed exclusively for AI agents (like Claude, Cursor, and Windsurf). It solves the "amnesiac agent" problem by providing intelligent code exploration and persistent session memory.

> **Mission:** To enable AI agents to work on large codebases without "context window anxiety" or needing to be re-taught the project rules every session.

---

## ⚡ Why Cerberus?

### 1. 📉 90% Token Reduction
Traditional agents "read" files to understand them. Cerberus "explores" them.
*   **Search** via AST (Abstract Syntax Tree) to find *exact* function definitions.
*   **Skeletonize** code to see the structure without the implementation details.
*   **Synthesize** context by pulling only the necessary dependencies and imports.

### 2. 🧠 Persistent Memory
Cerberus remembers.
*   **Global Preferences:** "Always use 2 spaces indentation." (Applies everywhere)
*   **Project Decisions:** "This project uses `pydantic` v2." (Applies to this repo)
*   **Correction Learning:** "Don't use `print()`, use `logger.info()`." (Learned from git history)

### 3. 🔍 Precision Navigation
Stop "grepping" and start "navigating".
*   `search(query="auth")`: Finds symbols, not just text matches.
*   `call_graph(symbol="login")`: Maps who calls what.
*   `diff_branches(branch="feature")`: Understands *semantic* changes, not just line diffs.

---

## 🚀 Quick Links

| | |
| :--- | :--- |
| **🏁 [Quick Start](Quick-Start)** | Get up and running in 5 minutes. |
| **🛠️ [MCP Tools](MCP-Tools-Reference)** | The complete list of 51+ tools. |
| **📐 [Architecture](Architecture)** | How the system is built. |
| **🤝 [Contributing](Contributing)** | Help us build the future of AI coding. |

---

## 🏗️ Status

*   **Version:** 2.0.0
*   **Stability:** Stable / Production Ready
*   **Supported Languages:** Python, JavaScript, TypeScript, Go.