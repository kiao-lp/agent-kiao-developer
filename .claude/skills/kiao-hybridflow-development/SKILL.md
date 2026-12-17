---
name: kiao-hybridflow-development
description: Implement or review changes to KIAO's Hybridflow board model, runner, store, conversations, harness integration or execution protocol.
---

# Hybridflow development

| Change | Read |
| --- | --- |
| Hybridflow links, graph, shared terminology, claims or change feeds | [Concepts](references/concepts.md), [interactions](references/interactions.md) |
| Chain playback, run state or task completion | [Chain runs](references/chain-runs.md), [structured task data](references/structured-task-data.md) |
| Conversation identity, folders or session continuation | [Conversation model](references/conversation-model.md), [conversation API](references/conversations.md) |
| Harness options, quota or profiles | [Harnesses](references/harnesses.md), [Pi profiles](references/pi.md) |
| Agent questions, JSON Schema forms or replies between turns | [Conversation forms](references/conversation-forms.md) |
| Turn transport, rendering or controls | [Socket frames](references/socket-frames.md), [turn replies](references/turn-replies.md), [turn control](references/turn-control.md) |

Use `hybridflow` for authoring and running boards. Its AI-task status contract in `hybridflow` defines the final reply that the runner consumes. Use `kiao-agentic-resources` for agent publication and package delivery.
