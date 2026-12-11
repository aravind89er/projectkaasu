---
description: Run the full idea-to-release pipeline
argument-hint: <your idea>
---
Idea: $ARGUMENTS

1. Use the product-manager subagent to produce requirements. Show me the doc and STOP for my approval.
2. After approval, use the developer subagent to implement.
3. Use the tester subagent. If any FAIL, send the report to the developer subagent and retest (max 3 loops, then stop and ask me).
4. Use the release subagent to prepare the release. Show me the summary and STOP for my approval before production.
