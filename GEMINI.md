# Semantic Navigator: Project Guidelines

This project is an Elixir-based tool designed to provide semantic and structural understanding of codebases to AI agents.

## Architectural Vision
- **Surgical Parsing:** We don't just "read" code; we analyze the Abstract Syntax Tree (AST).
- **Relational Integrity:** We map how modules and functions interact (Dependency Graphs).
- **Agent-First Interface:** The tool should be optimized for CLI-based agent calls.

## Development Workflow
- **User-Led Implementation:** The user will write the Elixir code.
- **Agent-Led Strategy:** Gemini will provide architectural advice, research library documentation, and help debug AST patterns.
- **Verification:** Use `ExUnit` for all core logic.

## Gemini's Role
- When asked to "Research AST for X," I will look up how Elixir's `Code` module or `Sourceror` represents specific patterns (like function calls or module attributes).
- I will help draft the "Schema" for the relationship graph.
- I will NOT write the code unless explicitly asked for a snippet or a fix.
