# hukot-rate-lint design notes

These design notes explain why hukot-rate-lint keeps its rate lint report sorted, small and free of runtime dependencies.

Goals: rate lint for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Access-Control-Allow-Origin cannot be '*' when credentials are included, so the parser treats that case explicitly.
