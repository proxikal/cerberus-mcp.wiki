# MCP Tools Reference

Cerberus provides **51+ specialized tools** organized into functional categories.

## 🔍 Code Exploration

Tools for finding and reading code efficiently.

| Tool | Description |
| :--- | :--- |
| `search(query, limit)` | **Smart Search.** Finds symbols, imports, or code patterns using AST + Fuzzy matching. |
| `get_symbol(name)` | **Precise Lookup.** Retrieves a specific function or class by name. |
| `read_file(path)` | **Standard Read.** Reads a file content (with optional line ranges). |
| `read_range(file, start, end)` | **Surgical Read.** Reads specific lines from a file. |
| `search_file_content(pattern)` | **Grep.** Fast regex search within file contents. |
| `glob(pattern)` | **File Finder.** Finds files matching a pattern (e.g., `**/*.py`). |

## 🏗️ Structure & Context

Tools for understanding the "shape" of the code without reading it all.

| Tool | Description |
| :--- | :--- |
| `blueprint(path)` | **Tree View.** Generates a directory tree or symbol hierarchy. |
| `skeletonize(path)` | **Header View.** Returns code *signatures* only (removes bodies) to save tokens. |
| `context(symbol)` | **Deep Context.** One-shot retrieval of a symbol + base classes + dependencies. |
| `deps(symbol)` | **Dependencies.** Lists callers and callees of a function. |

## 📊 Analysis & Insights

Tools for deep technical analysis and planning.

| Tool | Description |
| :--- | :--- |
| `call_graph(symbol)` | **Trace.** Builds a recursive call graph to understand execution flow. |
| `project_summary()` | **Onboarding.** Generates a high-level technical summary of the project. |
| `analyze_impact(symbol)` | **Risk Check.** Predicts what breaks if you change a symbol. |
| `test_coverage(symbol)` | **Quality Check.** Maps tests covering a specific symbol. |
| `diff_branches(base, head)` | **Semantic Diff.** Compares branches at the *symbol* level (not just lines). |

## 🧠 Memory Management

Tools for the persistent memory system.

| Tool | Description |
| :--- | :--- |
| `memory_learn(fact)` | **Teach.** Saves a preference, rule, or project decision. |
| `memory_context(query)` | **Recall.** Retrieves relevant memories for the current task. |
| `memory_search(query)` | **Query.** Full-text search across all stored memories. |
| `memory_forget(id)` | **Delete.** Removes a specific memory. |
| `memory_show(category)` | **Inspect.** Lists memories by category (Decision, Preference, etc.). |

## 🛡️ Quality & Patterns

Tools for enforcing standards.

| Tool | Description |
| :--- | :--- |
| `check_pattern(pattern)` | **Linter.** Checks if code follows specific project patterns. |
| `validate_architecture()` | **Guardrails.** Checks for architectural violations (e.g., circular deps). |
| `style_check(path)` | **Style.** Checks code against style guides. |
| `style_fix(path)` | **Auto-Fix.** Automatically fixes style violations. |

## ⚙️ System & Indexing

Tools for maintaining the Cerberus engine.

| Tool | Description |
| :--- | :--- |
| `index_build(path)` | **Index.** Forces a rebuild of the code index. |
| `index_status()` | **Status.** Checks the health of the index. |
| `health_check()` | **Doctor.** comprehensive system diagnostic. |
| `metrics_report()` | **Stats.** Reports token usage and efficiency metrics. |