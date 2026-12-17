# jepat design notes

These design notes explain why jepat keeps its code audit report sorted, small and free of runtime dependencies.

Goals: code audit for Markdown files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases, so the parser treats that case explicitly.
