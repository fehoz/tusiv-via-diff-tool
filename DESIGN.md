# tusiv-via-diff-tool design notes

These design notes explain why tusiv-via-diff-tool keeps its via diff report sorted, small and free of runtime dependencies.

Goals: via diff for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- A CORS preflight is only sent for non-simple methods or headers, so the parser treats that case explicitly.
