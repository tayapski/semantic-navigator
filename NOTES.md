# Semantic Navigator: Project Notes

## 1. Elixir Setup (macOS)
The easiest way to manage Elixir and Erlang is via **Homebrew** or **asdf**.

### Using Homebrew:
```bash
brew install elixir
```

### Using asdf (Recommended for Professionals):
This allows you to pin versions per project.
```bash
# Install asdf if you haven't
brew install asdf

# Add plugins
asdf plugin add erlang
asdf plugin add elixir

# Install specific versions
asdf install erlang 26.2.1
asdf install elixir 1.16.0-otp-26

# Set local version for this project
asdf local erlang 26.2.1
asdf local elixir 1.16.0-otp-26
```

---

## 2. Project Initialization
Once Elixir is installed, create your project using **Mix** (Elixir's build tool).

```bash
cd semantic-navigator
mix new . --module SemanticNavigator
```

### Directory Structure
*   `lib/`: Your source code.
*   `test/`: Your tests (Elixir has an amazing built-in test runner called ExUnit).
*   `mix.exs`: Your dependency and project configuration file.

---

## 3. The Roadmap (Your Implementation Path)

### Phase 1: The Scanner (Parsing)
*   **Goal:** Read a file and convert it into an AST.
*   **Elixir Tooling:** Explore `Code.string_to_quoted/1`.
*   **External Library:** Look into [Sourceror](https://github.com/doorgan/sourceror) for advanced AST manipulation that preserves comments and line numbers.

### Phase 2: The Graph (Relationships)
*   **Goal:** Traverse the AST to find relationships.
*   **Logic:** If you find a `defmodule`, record its name. If you find a function call, record the caller and callee.
*   **Storage:** Since you want this to be fast, start with an **Agent** or **ETS** (Erlang Term Storage) for in-memory graph data.

### Phase 3: The Tool API
*   **Goal:** Create a module that I (Gemini) can call via shell.
*   **Example Interface:**
    ```bash
    mix run -e "SemanticNavigator.find_callers(:my_function)"
    ```

### Phase 4: Cross-Language Support
*   **Goal:** Support Java, Go, etc.
*   **Tooling:** Use [tree-sitter](https://tree-sitter.github.io/tree-sitter/). There are Elixir bindings or you can call a small Rust/C binary from Elixir.

---

## 4. Key Concepts to Master
1.  **Pattern Matching:** How you will "find" things in the AST.
2.  **Recursion:** How you will traverse nested code structures.
3.  **GenServer/Agent:** How you will hold the "Map" of the codebase in memory while the navigator is running.
