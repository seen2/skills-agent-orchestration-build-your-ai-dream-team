# Agent team

The custom agent team in `.github/agents/` will build Mona's Project Pulse dashboard through GitHub Copilot CLI in this Codespace.

## Orchestrator

- **Model:** Claude Opus 5.5
- **Definition:** `.github/agents/orchestrator.agent.md`
- **Responsibility:** Coordinates the specialist agents, turns the request into phases, assigns file scopes, delegates work, and verifies that the integrated result is complete.

## Planner

- **Model:** Claude Opus 5.5
- **Definition:** `.github/agents/planner.agent.md`
- **Responsibility:** Researches the repository and requirements, identifies implementation steps and edge cases, and produces a practical Project Pulse plan with dependencies and file ownership.

## Designer

- **Model:** Gemini 3.7 Flash
- **Definition:** `.github/agents/designer.agent.md`
- **Responsibility:** Leads the dashboard's visual direction and accessibility, including layout, information hierarchy, responsive behavior, status treatment, project cards, and clear interactions.

## Coder

- **Model:** GPT-5.5
- **Definition:** `.github/agents/coder.agent.md`
- **Responsibility:** Implements and validates the Project Pulse static app files, including `app/index.html`, `app/styles.css`, and `app/project-data.json`, plus the runnable `.vscode/launch.json` configuration when assigned.

## How the team works together

The Orchestrator owns orchestration and does not implement the dashboard itself. It asks the Planner to produce the implementation plan, then delegates design decisions to the Designer and implementation work to the Coder while keeping file scopes separate and clear. The Designer focuses on the polished, accessible dashboard experience, and the Coder builds the HTML, CSS, data, and launch configuration. The team finishes by reviewing the integrated Project Pulse dashboard and validating that the launch configuration opens `app/index.html` in the browser.
