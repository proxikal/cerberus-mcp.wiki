# Architecture

Cerberus is designed as a **context-aware memory system** that sits between your AI agent (Claude, etc.) and your codebase.

## 📐 System Overview

```mermaid
graph TD
    User[User / AI Agent] -->|MCP Protocol| API[Cerberus API]
    
    subgraph "Core Engine"
        API --> Search[AST Search]
        API --> Structure[Blueprint / Skeleton]
        API --> Analysis[Static Analysis]
    end
    
    subgraph "Memory System"
        API --> Injector[Context Injector]
        Injector -->|Read| DB[(SQLite DB)]
        API --> Learner[Learning Engine]
        Learner -->|Write| DB
    end
    
    subgraph "File System"
        Search -->|Parse| Files[Source Code]
        Structure -->|Read| Files
    end
```

## 🧠 Memory System Architecture

The memory system uses a **Dual-Layer** approach stored in a single SQLite database (`~/.cerberus/memory.db`).

### 1. The Global Database
Instead of scattered JSON files, Cerberus uses a unified SQLite database for:
*   **Memories:** Universal preferences, language-specific rules, and project-specific decisions.
*   **Sessions:** History of all interactions, allowing for "Session Continuity".
*   **Full Text Search (FTS5):** enabling instant retrieval of relevant memories.

### 2. Context Injection Pipeline
When a session starts, Cerberus automatically injects the most relevant context:
1.  **Global Preferences:** (e.g., "I prefer concise answers")
2.  **Project Decisions:** (e.g., "This project uses Poetry")
3.  **Recent Session Activity:** (e.g., "We were debugging `auth.py` last time")

### 3. Key Algorithms

#### Recency Scoring
Memories decay over time to prioritize fresh context.
*   **< 7 days:** 100% Relevance
*   **< 30 days:** 80% Relevance
*   **> 180 days:** 20% Relevance

#### Mode Detection (Phase 15)
Cerberus detects your intent to filter noise.
*   **Exploration Mode:** ("Show me X") -> Injects structure/overview context.
*   **Audit Mode:** ("Explain X") -> Injects deep architectural context.
*   **Refactor Mode:** ("Change X") -> Injects safety/testing context.

#### Conflict Resolution (Phase 19)
If two memories conflict (e.g., "Use v1" vs "Use v2"):
*   **Contradiction:** Flagged for user resolution.
*   **Obsolescence:** Newer rule automatically supersedes older rule.

## 🔍 Code Exploration Engine

Cerberus does NOT just "read files". It indexes them using **Tree-sitter** (AST).

*   **Symbol Indexing:** Maps every function, class, and method to its location.
*   **Dependency Graph:** Tracks imports and usage (call graph).
*   **Skeletonization:** Generates "headers-only" views of code to save tokens.

## 📦 Data Storage

| Data Type | Location | Persistence | Description |
| :--- | :--- | :--- | :--- |
| **Memories** | `~/.cerberus/memory.db` | Permanent | User rules, project decisions. |
| **Code Index** | `.cerberus/index/` | Cache | AST index of the current project. |
| **Session State** | `.cerberus-session.json` | Ephemeral | Active session tracking (deleted on exit). |
