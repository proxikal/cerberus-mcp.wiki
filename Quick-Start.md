# Quick Start

Get up and running with Cerberus in 5 minutes.

## 1. Start a Session

Open your AI client (e.g., Claude Desktop) where you configured Cerberus.

**First Command:**
```text
Initialize Cerberus memory for this session.
```
*The agent should run `memory_context()`.*

## 2. Explore Code

Stop asking the agent to "read file X". Ask it to **find** things.

**Try this:**
```text
Find the authentication logic in this project.
```
*The agent should run `search(query="auth")`.*

**Then drill down:**
```text
Show me the context for the login function you found.
```
*The agent should run `context(symbol="login")`.*

## 3. Save a Memory

Teach Cerberus something about your project so you don't have to repeat it.

**Tell the agent:**
```text
Remember that we strictly use Pytest for testing in this project.
```
*The agent should run `memory_learn(fact="Strictly use Pytest", category="decision")`.*

## 4. Common Workflows

### Onboarding to a new Codebase
```text
1. Run project_summary() to get an overview.
2. Run blueprint(format="tree") to see the file structure.
3. Find the entry point.
```

### Refactoring a Function
```text
1. context(symbol="my_function") -> See code + deps.
2. analyze_impact(symbol="my_function") -> See what will break.
3. test_coverage(symbol="my_function") -> See if it's safe to change.
```