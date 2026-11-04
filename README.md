# grill-me-business

An agent skill that stress-tests business decisions by interviewing you relentlessly — pricing changes, go-to-market plans, hiring, vendor switches, partnerships, fundraising, org changes — until you and the agent share a clear, scrutinized understanding. It ends with a decision memo.

It's a business-focused adaptation of Matt Pocock's [`grill-me` / `grilling`](https://github.com/mattpocock/skills) skill.

## What's different from the original

- **Research before asking:** looks up market data, competitors, regulations and internal docs (via web search or connected tools) instead of exploring a codebase.
- **Business decision tree:** goal & success metric, customers, economics, competition, legal/compliance, operations, stakeholders, risk & reversibility, timing.
- **Sharper grilling:** challenges assumptions, sanity-checks numbers, steelmans the opposite, asks for kill criteria, flags one-way vs. two-way doors.
- **Decision memo as output:** instead of a PRD, you get a memo with decision, assumptions, risks, kill criteria, stakeholders and next steps.

## Install

With the [skills CLI](https://skills.sh):

```bash
npx skills add adziendziolD/skills --skill grill-me-business
```

Manually: copy the `grill-me-business/` folder into your agent's skills directory (e.g. `~/.claude/skills/` for Claude Code, or `.agents/skills/` in a project). In the Claude app, upload the folder as a zip under Settings → Skills.

## Usage

> Grill me on our plan to move from Stripe to in-house SEPA direct debit.

> Grill me: should we raise prices for existing customers in Q1?

The agent opens with a short summary of what it researched, then asks questions in numbered rounds, each with a recommended answer. Reply briefly (e.g. "Q1 yes, Q2 no — keep annual billing"). When you confirm you're aligned, it writes the decision memo.

## License

MIT — see [LICENSE](LICENSE). Derived from [mattpocock/skills](https://github.com/mattpocock/skills) (MIT).
