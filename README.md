# AI agent team templates

Templates for teams of people and AI agents that work from shared plans. Agent rules, role prompts, a plan template, a review checklist and the featureloom MCP setup.

The templates are plain Markdown. Copy what you need and edit it. They suit a coding agent that reads instructions from your repository or from your prompt.

## What is inside

| File | What it gives you |
|---|---|
| [AGENTS.md](AGENTS.md) | Rules for an agent working in your repository. What it may do, how it works and when it asks a person. |
| [roles/planner.md](roles/planner.md) | A role prompt for the agent that turns a conversation into plans. |
| [roles/realizer.md](roles/realizer.md) | A role prompt for the agent that delivers one plan. |
| [roles/reviewer.md](roles/reviewer.md) | A role prompt for the agent that looks for what is wrong with a change. |
| [roles/tester.md](roles/tester.md) | A role prompt for the agent that checks the result against the plan. |
| [plans/plan-template.md](plans/plan-template.md) | A plan an agent can deliver without guessing. Goal, scope, steps, acceptance criteria and definition of done. |
| [plans/examples/](plans/examples/) | Two filled-in plans from a fictional invoicing project. |
| [acceptance/review-checklist.md](acceptance/review-checklist.md) | What a person checks before accepting an agent's work. |
| [mcp/README.md](mcp/README.md) | How to connect an agent to featureloom over MCP. This one is for teams that use featureloom. |

## How to use the templates

1. Copy `AGENTS.md` to the root of your repository and fill in the four lines under The project.
2. Pick the roles your team needs and give each agent session one role.
3. Write each piece of work as a plan from the plan template. One plan, one agent session.
4. Before you accept the work, go through the review checklist.

Start with one plan and one role. Add the rest when the first plan has gone through.

## Why these files

An agent does good work when the plan says what done means, when the rules of the team are written down, and when a person decides what is accepted. Leave one of the three out and the work comes back.

- **The plan** carries the goal, the limits and the checks, so the agent does not have to guess.
- **The rules** say what the agent may touch and when it has to stop and ask.
- **The roles** keep planning, delivery, review and testing apart, so no session grades its own work.
- **The checklist** keeps the decision with a person.

## Using the templates with featureloom

The templates work on their own. With featureloom the team keeps the plans, their order and the role prompts in one place, and each agent takes its plan over MCP.

- A role prompt saved in featureloom becomes a console command, such as `featureloom tester`. With a plan key, such as `featureloom tester SHOP-14`, the console gets the prompt and the whole plan together. Every new organization has the prompts Realizer and Planner, and the files in roles are a starting point for your own. See [Prompts for consoles: your team’s process as commands](https://featureloom.com/en/tutorials/role-prompts-your-teams-process-as-console-commands/).
- The team sets the order of the plans, and an agent asks for the next one. See [Epics and Order: what to take first](https://featureloom.com/en/tutorials/epics-and-order-what-to-take-first/).
- The agent reports back, and the decision to accept the work stays with a person. See [Acceptance: Do not accept and the agent’s rework](https://featureloom.com/en/tutorials/acceptance-do-not-accept-and-the-agents-rework/).
- Some MCP clients, such as Claude Code, the Claude app, Codex or Grok Build, connect with a button or a connect command from the app. See [mcp/README.md](mcp/README.md) and the [tutorials](https://featureloom.com/en/tutorials/).

## Questions and corrections

Found a mistake? Write to help@featureloom.com. This repository does not take pull requests for now.

## License

The templates in this repository are licensed under the MIT License (see LICENSE). The featureloom name and logo are not covered by this license.

## Contact

featureloom, [featureloom.com](https://featureloom.com/), help@featureloom.com
