# bogaj design notes

These design notes explain why bogaj keeps its step watch report sorted, small and free of runtime dependencies.

Goals: step watch for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Quiet hours spanning midnight need wrap-around logic, so the parser treats that case explicitly.
