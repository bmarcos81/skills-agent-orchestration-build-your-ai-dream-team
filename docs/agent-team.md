# Agent team

I am using the following custom agent team in GitHub Copilot CLI in this Codespace to build Mona's Project Pulse dashboard:

| Agent | Target model | Responsibility | Agent definition |
|---|---|---|---|
| Orchestrator | Copilot Fusion | Coordinates the Planner, Coder, and Designer, separates work into phases, delegates explicit file scopes, and verifies that the integrated dashboard hangs together. | `.github/agents/orchestrator.agent.md` |
| Planner | Copilot Fusion | Researches the repository and requirements, identifies dependencies and edge cases, and produces an ordered implementation plan with file assignments and validation expectations. | `.github/agents/planner.agent.md` |
| Coder | Copilot Fusion | Implements the dashboard code and required support configuration, follows repository patterns, and validates behavior and runnable setup. | `.github/agents/coder.agent.md` |
| Designer | Copilot Fusion | Designs the Project Pulse user experience, accessibility, information hierarchy, responsive layout, and polished visual styling. | `.github/agents/designer.agent.md` |
