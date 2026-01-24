# Session Memory System

Cerberus solves the "Amnesiac Agent" problem using a **Dual-Layer Memory System**.

## 🧠 How It Works

Most agents forget everything when you close the window. Cerberus persists important information in a local SQLite database (`~/.cerberus/memory.db`), making it available across all your sessions.

### The Two Layers

| Layer | Scope | Example | Persists? |
| :--- | :--- | :--- | :--- |
| **1. Global Preferences** | Universal | "Always use 2 spaces indentation." | ✅ Yes |
| **2. Project Decisions** | Per-Repo | "This project uses Poetry for deps." | ✅ Yes |

---

## 🔄 The Memory Lifecycle

### 1. Learning (Input)
You don't need to "manage" the database manually. Just talk to your agent.
*   **Explicit:** "Remember that I hate `print()` statements."
*   **Implicit:** The agent observes you correcting its code and suggests: *"Should I remember to use `logger` instead of `print`?"*
*   **Command:** `memory_learn(fact="...", category="decision")`

### 2. Retrieval (Output)
When you start a session or ask a question, Cerberus finds relevant memories.
*   **Context Injection:** At session start, the most critical memories (Project Decisions) are automatically loaded.
*   **Semantic Search:** If you ask about "testing", it finds memories related to "pytest", "mocks", etc., even if you didn't use the exact keywords.

---

## 🤖 Automated Features

### Conflict Resolution
What happens if you change your mind?
*   **Scenario:** You said "Use v1" last month, but "Use v2" today.
*   **Resolution:** Cerberus detects the conflict. If the new rule is explicit, it marks the old one as **Obsolete**.

### Agent Self-Learning
Cerberus watches your `git` history.
*   If you constantly fix indentation errors in the agent's code, Cerberus notices the pattern and creates a memory: *"User corrects indentation to 4 spaces."*

## 🛠️ Management Tools

*   `memory_show()`: List all stored memories.
*   `memory_forget(id)`: Delete a memory.
*   `memory_search(query)`: Find specific rules.
