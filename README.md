# Product-Agents
A suite of agents and skills for Product Management and Coaching.

## Agents

| Agent | What it does |
|---|---|
| [Product Coaching Agent](Product-Coaching-Agent/) | Coaches drafting, pressure-tests product work and explains product concepts |

## Skills

| Skill | Used for |
|---|---|
| [td-okr-coach](Skills/td-okr-coach/SKILL.md) | Evaluating and building OKRs |
| [review-with-pushback](Skills/review-with-pushback/SKILL.md) | Pressure-testing other product artifacts |
| [strategy-coach](Skills/strategy-coach/SKILL.md) | Building, testing, and assessing product and go-to-market strategy |

## Set up the agent

1. Create an agent in your GenAI tool.
2. Paste `Product-Coaching-Agent/description.md` into the description field.
3. Paste `Product-Coaching-Agent/instructions.md` into the instructions field.
4. Upload each skill. If the tool asks for a ZIP, put `SKILL.md` at its top level.
5. Run the checks in `Product-Coaching-Agent/test-conversations.md`.

## Change a skill or agent

Edit the file here first, then update the copy in your GenAI tool. Keep client names and client data out of this repo.
