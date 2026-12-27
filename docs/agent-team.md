# Agent team

I am using the following custom agent team in GitHub Copilot CLI in this Codespace to build Mona's Project Pulse dashboard:

| Agent | Target model | Responsibility | Agent definition |
|---|---|---|---|
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates the Planner, Coder, and Designer, separates work into phases, delegates explicit file scopes, and verifies that the integrated dashboard hangs together. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies dependencies and edge cases, and produces an ordered implementation plan with file assignments and validation expectations. | `.github/agents/planner.agent.md` |
| Coder | GPT-5.5 (copilot) | Implements the dashboard code and required support configuration, follows repository patterns, and validates behavior and runnable setup. | `.github/agents/coder.agent.md` |
| Designer | Gemini 3.7 Flash (copilot) | Designs the Project Pulse user experience, accessibility, information hierarchy, responsive layout, and polished visual styling. | `.github/agents/designer.agent.md` |
