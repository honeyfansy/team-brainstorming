# Team Brainstorming

> A multi-agent brainstorming workshop. Six thinking styles argue their own corner: diverge until saturation, then attack each other's ideas, then converge into a conclusion with action items — not a pile of ideas nobody owns.

[中文](README.md) | English · Workshop rules (written for the AI) live in [SKILL.md](SKILL.md)

## How it differs from "give me ten ideas"

Ask one AI for ten ideas and you get ten variations of the same line of thinking, because there is one mind doing the thinking. This workshop splits ideation along two axes:

- **How it thinks** (thinking style): the divergent agent only produces, the critical one only attacks, the synthesizer only connects
- **What it knows** (professional perspective): market, technology, finance, operations, users — defined by you

Combine them, and you can also run **multiple instances of the same style** — two critics, one attacking technical feasibility, one attacking the market assumption. That is when the discussion actually fights.

## Six thinking styles

| Style | Code | Responsibility | Suggested temperature |
|---|---|---|---|
| Divergent | `divergent` | Wild ideas, quantity over quality, no criticism | 0.8 |
| Critical | `critical` | Holes, challenged assumptions, risks | 0.5 |
| Synthesizer | `synthesizer` | Connects ideas, extracts the common thread | 0.5 |
| Practical | `practical` | Feasibility, cost, resources, timeline | 0.4 |
| User advocate | `user_advocate` | Speaks for the end user or customer | 0.6 |
| Neutral observer | `neutral` | States facts and data without a stake | 0.3 |

## Five phases

| Phase | Goal | Round cap |
|---|---|---|
| 1. Warm-up | Turn "let's talk growth" into a debatable question with boundaries | 4 |
| 2. Divergence | Add only; absurd and half-formed ideas are welcome | 20 |
| 3. Convergence | Score ideas on pros and cons; killing them is allowed | 16 |
| 4. Clustering | Group them and find the real themes | 10 |
| 5. Action planning | Every actionable item gets a priority and a source idea | 10 |

Criticism is **banned during divergence** — a hard rule. Critical output is buffered until convergence, otherwise the session collapses early into safe answers.

## Getting started

```bash
git clone https://github.com/honeyfansy/team-brainstorming.git ~/workspace/claude-code/skills/team-brainstorming
```

Then ask:

> Use team-brainstorming on this: our mini-app repeat purchase rate has been stuck at 18% for a year. How do we break it?

It asks which thinking styles and perspectives to enable and how often to consult you, then walks the phases.

### Optional: local web canvas

```bash
npm install
cp packages/backend/.env.example packages/backend/.env   # set LLM_API_KEY / LLM_BASE_URL
npm run dev                                              # backend :3002, frontend :5174
```

Open http://localhost:5174 to watch the cards fill the board.

## What a run looks like

Topic (fictional): repeat purchase stuck at 18%.

| Phase | Typical output |
|---|---|
| 1 | Narrows to "users with no second order within 30 days of their first — where do they stall", explicitly excluding price-sensitive churn |
| 2 | Subscription, group-buy coupons, category expansion, membership tiers, community, gamified tasks… (~40 items over 20 rounds, including obviously bad ones) |
| 3 | The critics work through them: group-buy attracts coupon hunters; category expansion is a three-month project; tiers are invisible in a low-frequency category |
| 4 | Four themes: timing of outreach, incentive structure, category breadth, fulfilment experience |
| 5 | Actions: move the second-order coupon to "day 7 after first order" (high), baseline repeat rate by category (medium), community pilot (low) |

The final output has a fixed shape:

```
Topic / Participants / Intervention mode / Phase log /
Idea table (idea · author · pros · cons · group) / Themes / Action items / Decisions / Open questions
```

## Repository layout

```
SKILL.md              workshop rules: thinking styles, 5 phases, cards, prompt templates (for the AI)
configs.json          saved role presets; edit by hand to pin your own
packages/shared       card / session / canvas type definitions
packages/backend      web orchestration: concurrent agents, WebSocket, LLM calls
packages/frontend     canvas UI (React + Vite)
```

## Configuration

- **Role set** — `configs.json` in the skill directory; pin presets such as a "pure divergence trio" or a full seven
- **Intervention mode** — `smart_pause` (default) / `automatic` / `manual`
- **API key** — the web build reads `packages/backend/.env`

## FAQ

**Won't it turn into agreeable fluff?** That is the main risk, and the structure is built against it: critics are separate agents that only fire in convergence, and criticism is forbidden during divergence.

**How many roles?** Start with 3–5 (one divergent, one critical, one practical, one user advocate, optionally a synthesizer). Past seven, tokens grow faster than insight.

**How is this different from team-product-workshop?** This one produces directions and action items, not requirement documents. Once a direction is chosen, take it into the product workshop.

**Can it feed the other workshops?** Yes — action items make good input for the next workshop.

## Related workshops

- [team-product-workshop](https://github.com/honeyfansy/team-product-workshop) — requirement discovery and PRD review
- [team-architecture-kata](https://github.com/honeyfansy/team-architecture-kata) — system architecture design
- [team-root-cause](https://github.com/honeyfansy/team-root-cause) — incident root cause analysis
- [agent-timeline](https://github.com/honeyfansy/agent-timeline) — session tracing across AI tools