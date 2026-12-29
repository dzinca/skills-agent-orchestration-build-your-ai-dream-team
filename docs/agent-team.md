# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard team.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates the Planner, Coder, and Designer, splits the work into dependency-aware phases, assigns file scopes, and verifies the integrated dashboard. It does not implement the work itself. | [.github/agents/orchestrator.agent.md](../.github/agents/orchestrator.agent.md) |
| Planner | Claude Opus 5.5 (copilot) | Researches the codebase and requirements, identifies risks and dependencies, and produces a practical implementation plan with file assignments and validation expectations. | [.github/agents/planner.agent.md](../.github/agents/planner.agent.md) |
| Coder | GPT-5.5 (copilot) | Implements the dashboard code and logic within its assigned scope, creates assigned runnable-app support such as launch configuration, and validates the result. | [.github/agents/coder.agent.md](../.github/agents/coder.agent.md) |
| Designer | Gemini 3.7 Flash (copilot) | Shapes the dashboard's UI/UX, accessibility, visual hierarchy, responsive behavior, project cards, status badges, and interaction patterns. | [.github/agents/designer.agent.md](../.github/agents/designer.agent.md) |
