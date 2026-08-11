# premium-ui-lab

**A Claude Code skill that makes agents build UI that feels premium — not just looks themed.**

Most AI-generated UI is technically correct and emotionally dead: bordered sidebars, gray boxes floating in a void, `transition-all` everywhere, buttons that don't acknowledge your click. This skill encodes *why* apps like Linear, Cursor, T3 Chat, and Codex feel expensive — as enforceable rules an agent can follow and be audited against.

<p align="center">
  <img src="assets/val-run-detail.png" alt="Agent run detail — trace viewer built by an agent from this skill alone" width="900">
</p>

## The core insight: premium is copied, not invented

Great UI teams don't invent from scratch — they compose from [shadcn/ui](https://ui.shadcn.com) with taste. The taste is learnable, and it lives in three places:

1. **A shell grammar** — one rounded content panel floating on a recessed canvas, a borderless icon rail, separation by negative space instead of borders. This single structural decision is most of the "smooth" feeling.
2. **Composition rules** — density per product shape, one primary button per view, `tabular-nums` on every changing number, capsule prompt boxes, hover-revealed secondary actions.
3. **A feel contract** — every action acknowledged synchronously (<50ms), 140–200ms property-scoped transitions (never `transition-all`), press feedback on every control, streaming text never animated, skeletons that preserve geometry.

The skill forces a non-negotiable order of operations: scaffold a **real** shadcn project first (`npx shadcn@latest init`), never hand-roll imitations of primitives, theme through semantic tokens last — so one accent variable re-brands the entire app.

## Proof: built by agents, from the skill alone

Every screenshot below was built by an autonomous agent that read **only this skill** — no design mockups, no human taste in the loop. Then audited against the skill's own checklist: TypeScript clean, zero `transition-all`, zero raw palette classes, zero bordered panes.

| AI chat | Inbox / triage |
|---|---|
| ![Chat](assets/shot-chat.png) | ![Inbox](assets/val-inbox.png) |

| SaaS dashboard | Evaluation lab |
|---|---|
| ![Dashboard](assets/shot-home.png) | ![Evals](assets/val-evals.png) |

| Onboarding | Knowledge base | Workflow builder |
|---|---|---|
| ![Onboarding](assets/val-onboarding.png) | ![Knowledge](assets/val-knowledge.png) | ![Workflows](assets/val-workflows.png) |

Seven distinct product shapes — chat, dashboard, master-detail inbox, observability trace, onboarding, retrieval console, automation builder — one grammar, one token sheet.

## Install

Clone into your Claude Code skills directory:

```bash
git clone https://github.com/Kastarter/premium-ui-lab.git ~/.claude/skills/premium-ui-lab
```

That's it. Claude Code picks it up automatically. It triggers whenever you ask for UI that should feel *premium, smooth, polished, clean* — or name-drop T3 Chat, Cursor, Linear, or Vercel as the bar. You can also invoke it explicitly:

```
/premium-ui-lab build me an AI agents console
```

## What's inside

```
SKILL.md                  the method: order of operations, shell grammar,
                          10 composition rules, theming, feel contract
references/
  shell.md                copy-paste shell structure (floating panel + icon rail)
  feel.md                 full motion vocabulary, streaming mechanics,
                          focus/keyboard, loading & optimistic-update rules
  themes.md               neutral default + brand-accent edit points (oklch)
  checklist.md            pass/fail gates — grep-able, so agents can be audited
assets/                   reference screenshots (the visual bar)
```

## The rules that matter most

A taste of what the skill enforces:

- **No borders between panes.** Separation is negative space + fill difference (`bg-background` canvas, `bg-card` panel, `bg-muted/30` inner panes). A `border-r` on a sidebar is an automatic fail.
- **The prompt box is the most scrutinized object in an AI app.** One capsule (`rounded-[22px]`), pills *inside* it, a circular `ArrowUp` send button, Stop replacing it while streaming.
- **Never animate streaming text.** The pulsing caret carries the life; animating tokens makes it feel fake.
- **Density is shape-specific.** A dashboard needs stat rows + charts + tables; an inbox needs a rich ~370px list pane + reading pane + assist area. Three items floating in a void reads as cheap, always.
- **Max ~5 nav destinations.** Overflow goes behind a `⋯` dropdown with icon tiles and descriptions — never a cramped rail.
- **Semantic tokens only.** Zero raw hex, zero `bg-blue-500`. Brand = one `--primary`/`--ring` edit in both modes, and the whole app — charts, focus rings, badges, progress bars — follows.

## Why a skill and not a component library?

Because the failure mode of AI-generated UI isn't missing components — shadcn already solved that. It's missing *judgment*: where borders go, what gets animated, how dense a page should be, what the send button looks like. A skill puts that judgment into the agent's context at exactly the moment it's composing, and the checklist makes it verifiable after.

## License

MIT
