# Token Efficiency

Cerberus is built on one core metric: **Context Window ROI.**

Every token you send to an LLM costs money and reduces the model's "attention span". Sending entire files just to check a function signature is wasteful.

## 📉 The 90% Savings Calculation

**Scenario:** You need to understand how the `authenticate_user` function works.

### Traditional Approach (The "Cat" method)
1.  `grep "def authenticate_user" .` -> Finds file `auth.py`.
2.  `read_file auth.py` -> Reads 500 lines (3,000 tokens).
3.  "Oh, it calls `verify_token` in `utils.py`."
4.  `read_file utils.py` -> Reads 300 lines (2,000 tokens).
5.  **Total:** ~5,000 Tokens. High noise.

### The Cerberus Approach
1.  `context(symbol="authenticate_user")`
    *   Finds `authenticate_user` in AST.
    *   Extracts *only* the function code (50 lines).
    *   Finds `verify_token` definition (20 lines).
    *   Includes essential imports.
2.  **Total:** ~300 Tokens. 100% Signal.

**Result:** 94% Reduction in tokens.

---

## 🛠️ Efficiency Tools

### 1. Skeletonization (`skeletonize`)
Returns the file structure *without* the code bodies.
*   **Input:** A 1,000 line Python file.
*   **Output:** Class names, method signatures, docstrings. (approx 50-100 lines).
*   **Use Case:** Understanding a file's purpose without reading implementation details.

### 2. Context Assembly (`context`)
Intelligently "packs" a symbol for the LLM.
*   **Base Classes:** If `Dog` inherits from `Animal`, you need `Animal` to understand `Dog`. Cerberus includes it automatically.
*   **Dependencies:** Includes the signatures of functions called by your target.

### 3. Incremental Indexing
Cerberus doesn't re-read the whole project every time. It watches file changes and updates the AST index incrementally, saving local CPU and IO.