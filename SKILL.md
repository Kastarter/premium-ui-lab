---
name: premium-ui-lab
description: Build premium-feeling product UI (AI platforms, SaaS, dashboards, chat) on real shadcn/ui. Use whenever creating or restyling any web app UI, page, dashboard, chat interface, or component — especially when the user wants it to "feel premium/smooth/polished/clean" or mentions T3 Chat, Cursor, Codex, Linear, Vercel, Buzz, or HUMAIN Meet as the bar. Covers project setup, shell grammar, composition rules, theming, and the feel contract (motion, feedback, streaming). Trigger words: premium, smooth, polished, taste, shadcn app, AI chat UI, SaaS dashboard, prompt box, "looks cheap", "feels stiff".
---

# Premium UI

Method distilled from real premium source (block/buzz, T3 Chat, HUMAIN Meet/Connect, Linear/Vercel technique) and proven in a working reference app (screenshots in `assets/`). The core insight: **premium is copied, not invented**. Always compose from real shadcn primitives and semantic tokens; never hand-roll imitations.

## Non-negotiable order of operations

1. **Real shadcn project first.** If there is no `components.json`, scaffold one:
   `printf '<name>\n' | npx shadcn@latest init --template vite -d` (or `--template next`).
   NEVER hand-write components that imitate shadcn. Add primitives with `npx shadcn@latest add <component>` before composing.
2. **Read `references/shell.md`** and build the app shell with the floating-panel grammar.
3. **Interactive controls and widgets come from shadcn primitives** (`Card`, `Button`, `Table`, `Tabs`, `Badge`, `Progress`, `DropdownMenu`, `ChartContainer`, `ScrollArea`, `Avatar`, `Switch`…); ordinary semantic HTML (`div`, `nav`, headings, paragraphs) is expected for layout and content. The rule is: never hand-write a lookalike of something shadcn ships. If the official shadcn agent skill is installed (`.agents/skills/shadcn/`), follow its rules files too — they agree with this skill.
4. **Theme via tokens last** — one accent into `--primary`/`--ring`, both modes. Never restyle components directly.
5. **Apply the feel contract** (`references/feel.md`) to every interactive surface.
6. **Verify against `references/checklist.md`** and screenshot before declaring done.

## The shell grammar (what makes separation "smooth")

- The whole app is **one rounded content panel (rounded-2xl, border-border/60, shadow-lg) floating on a recessed canvas** (`bg-background` page, `bg-card` panel, page padding ~12px).
- Left of the panel: a **borderless icon rail on the canvas** (~56px, icon buttons 40px, tooltips, active = `bg-card shadow-sm`). NO border between rail and panel — separation is negative space + fill difference. Never `border-r`.
- Inner list panes (chat threads, mail lists) are **subtle fill panels** (`bg-muted/30`), again no border.
- Nav is quiet ghost rows, never boxed/outlined buttons. Max ~5 primary destinations; overflow goes behind a `MoreHorizontal` icon opening a `DropdownMenu` (icon tile + label + one-line description per item), which also shows active state (`bg-card shadow-sm`) when one of its pages is open.
- Detail pages (run detail, message view) are hidden page states, NOT nav slots — the parent nav item stays highlighted while they're open, and Back returns to the parent.

## Composition rules (the ten that matter)

1. Density is premium, and it is shape-specific: dashboards carry stat rows + charts + tables; master-detail tools (inbox, mail, tickets) get a rich list pane (~360-380px) + reading pane + assist/action areas; observability gets a trace timeline + metadata rail; onboarding gets hero question + progress steps + template gallery. Never 3 items floating in a void — fill with realistic seeded content (9+ list rows, 12+ trace steps).
2. The prompt box is the most scrutinized object: ONE capsule (`rounded-[22px]`, `bg-background`, faint border, shadow-md→lg on focus-within), autosize textarea (optically inert: transparent, no ring), pills INSIDE (model selector via `DropdownMenu`, context chips), **circular send button with ArrowUp** (`size-9 rounded-full`), Stop replaces it while streaming.
3. Cards: `shadow-sm` at rest, `hover:shadow-md` + 150ms `transition-shadow` when interactive. Icon tiles `size-9/10 rounded-lg/xl bg-muted` (or `bg-primary/12 text-primary` for brand objects).
4. Chat: user messages = `bg-muted rounded-2xl rounded-br-md` bubbles right; assistant = bare text with small Avatar, no bubble. Streaming appends instantly (no text animation) with a pulsing caret; empty-thread state is a single big centered question (`text-[28px] font-semibold tracking-tight`).
5. Buttons: default variant for THE one primary action per view; everything else `secondary`/`ghost`. Destructive confirmation = `AlertDialog`, never `Dialog`.
6. Type hierarchy = size+weight+color together: page title `text-[22px] font-semibold tracking-tight`, section labels `text-xs font-medium uppercase tracking-wide text-muted-foreground`, body 13–15px, `tabular-nums` on every changing number.
7. Tables live inside a Card with `py-0`; segmented view switches use `Tabs`; timestamps/metadata right-aligned, muted, tabular.
8. States are designed: skeletons preserve final geometry; empty states get icon+title+hint; "Running/Generating" gets a pulse; badges are `rounded-full text-[11px]`, soft fills (`bg-primary/15 text-primary`), never loud.
9. Hover reveals secondary actions (opacity-0 → group-hover:opacity-100, 150ms, opacity only). Row actions never shift layout.
10. Semantic tokens ONLY (`bg-card`, `text-muted-foreground`, `border-border`, `ring-ring`). Zero raw hex/palette classes in components. `size-*` not `w-* h-*`; `flex gap-*` not `space-*`.

## Theming (brand = one variable sheet)

Default: neutral base (the shadcn scaffold). Brand accent goes into `--primary`, `--primary-foreground`, `--ring` in BOTH `:root` and `.dark` — lift lightness ~0.1 and cut chroma slightly in dark. HUMAIN teal: light `oklch(0.58 0.11 178)`, dark `oklch(0.70 0.12 178)`. Because everything sits on tokens, this one edit re-brands charts, progress, focus, badges, buttons everywhere. Reference sheets: `references/themes.md`.

## Feel contract (summary — full rules in references/feel.md)

- Acknowledge every action synchronously (insert message + clear composer + show Stop BEFORE any await). The premium feeling is the absence of hesitation.
- Transitions 140–200ms, property-scoped (never `transition-all`); overlays 100–150ms scale-from-96% origin-aware; press = `active:scale-95..0.98` on every control.
- Never animate: streaming text, live counts, drag, selected-state commits.
- Focus visible ring everywhere; Escape closes overlays AND returns focus to trigger.
- Skeletons > spinners; stale-while-revalidate > loading flashes; `empty` only after load succeeded.
- Reduced-motion removes travel/scale globally.

## Keyboard: hints vs handlers

Visible shortcut hints (a J/K/E/R footer) do NOT require global key handlers — hints alone are fine for a static surface. But if you wire a handler, wire ALL hinted keys; a hint for a dead key is worse than no hint. Focus-visible rings and Enter/Space activation on custom clickable rows (role="link", tabIndex=0) are always required.

## Self-verification (required before "done")

Run through `references/checklist.md`; screenshot at 1440×900 in BOTH themes; compare against the reference shots in this skill's `assets/`. If a page has <3 distinct content blocks (per its product shape — see composition rule 1) or any bordered sidebar, it fails. If your execution context forbids browsers/screenshots (e.g. a build agent whose orchestrator owns visual QA), run the typecheck + grep gates yourself and state explicitly that screenshots are delegated — never silently skip verification.
