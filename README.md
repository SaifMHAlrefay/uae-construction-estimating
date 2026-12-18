# UAE Construction Estimating & Procurement

**Quantity take-off, unit-rate estimating, BOQs, RFQs, bid tabulation, LPOs, FIDIC and UAE construction regulation, plus safe use of AI for take-offs.**

A [Claude Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
(Construction). Built from current primary sources — standards bodies, official documentation,
peer-reviewed research and recognised practitioners — and checked in December 2026.
Time-sensitive facts are dated inside the files; re-verify anything you rely on.

Not legal or tax advice. Prices and regulations are dated — get current quotes and confirm with the authority.

## What's inside

```
uae-construction-estimating/
├── SKILL.md        # when to use it, method, rules (loaded first)
└── references/     # detailed reference files, loaded only when needed
```

| File | Contents |
|---|---|
| `references/ai-and-tools.md` | AI and tools for estimating |
| `references/contracts-regulation.md` | Contracts and regulation (explain, don't give legal advice) |
| `references/estimating-methods.md` | Estimating methods |
| `references/procurement.md` | Procurement |
| `references/sources.md` | Sources |
| `references/uae-volatile.md` | Volatile UAE data — VERIFY BEFORE USE (last checked December 2026) |

## Install

**Claude Code (all projects)**
```bash
git clone https://github.com/SaifMHAlrefay/uae-construction-estimating ~/.claude/skills/uae-construction-estimating
```

**Claude Code (one project)**
```bash
git clone https://github.com/SaifMHAlrefay/uae-construction-estimating .claude/skills/uae-construction-estimating
```

**Claude.ai / Claude desktop app**: download [`dist/uae-construction-estimating.skill`](dist/uae-construction-estimating.skill) (a ready-made
skill package) and upload it under Settings → Capabilities → Skills (the exact menu may change).

## Example prompts

> Build a unit rate for 200 mm blockwork in Dubai.

> Draft an RFQ for rebar and ready-mix for a G+2 villa.

> Compare these three supplier quotes in a bid tab.

> Explain FIDIC 1999 clause 20.1 and the 28-day notice.

> How do I check AI-extracted quantities from drawings?

## Sources

Every claim traces to `references/sources.md`. Corrections and updates are welcome via issues
or pull requests.

## License

MIT © 2026 SaifMHAlrefay
