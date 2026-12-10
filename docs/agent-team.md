# Agent team

I am using GitHub Copilot CLI in a Codespace to coordinate a custom agent team for Mona's Project Pulse dashboard. The team keeps planning, design, implementation, and orchestration responsibilities separate.

## Orchestrator

- **Target model:** Copilot Fusion
- **Responsibility:** Coordinates the other specialists, turns the implementation plan into phases, assigns explicit file scopes, sequences dependent work, and verifies the integrated result.
- **Definition:** [.github/agents/orchestrator.agent.md](../.github/agents/orchestrator.agent.md)

## Planner

- **Target model:** Copilot Fusion
- **Responsibility:** Researches the repository and requirements, identifies dependencies and edge cases, and produces an ordered implementation plan with file assignments and validation expectations.
- **Definition:** [.github/agents/planner.agent.md](../.github/agents/planner.agent.md)

## Coder

- **Target model:** Copilot Fusion
- **Responsibility:** Implements the assigned application code and support configuration with clear, deterministic behavior. For Project Pulse, this includes the dashboard implementation and `.vscode/launch.json` when assigned.
- **Definition:** [.github/agents/coder.agent.md](../.github/agents/coder.agent.md)

## Designer

- **Target model:** Copilot Fusion
- **Responsibility:** Defines the dashboard's UI/UX, accessibility, visual hierarchy, responsive layout, and styling. For Project Pulse, this includes clear project cards, status badges, priority treatment, and polished visual affordances.
- **Definition:** [.github/agents/designer.agent.md](../.github/agents/designer.agent.md)
