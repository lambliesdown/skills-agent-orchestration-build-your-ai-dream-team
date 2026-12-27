# Agent team

I will build Mona's Project Pulse dashboard with a GitHub Copilot CLI custom-agent team orchestrated from a Codespace.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Breaks the dashboard work into phases, delegates scoped tasks to the specialists, and verifies that the integrated result is cohesive. | [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md) |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies edge cases and dependencies, and produces an ordered implementation plan with file assignments. | [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md) |
| Designer | Gemini 3.7 Flash (copilot) | Defines the dashboard's UI/UX, accessibility, visual hierarchy, responsive behavior, project cards, status badges, and priority treatment. | [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md) |
| Coder | GPT-5.5 (copilot) | Implements the planned dashboard behavior and styling, creates any assigned runnable-app support, and validates the result. | [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md) |
