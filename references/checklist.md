# Pre-done checklist (all must pass)

Structure
[ ] Real shadcn project (components.json exists; primitives via CLI, none hand-rolled)
[ ] Floating panel shell; zero border between rail/panel; no border-r/border-b chrome anywhere
[ ] Every page ≥3 distinct content blocks (stat row / cards / table / chart), realistic data

Composition
[ ] Only semantic tokens (grep: no bg-#, no bg-blue-500 etc. in app code)
[ ] One default-variant button per view; secondary/ghost elsewhere
[ ] tabular-nums on all changing numbers; uppercase tracking-wide section labels
[ ] Prompt box (if any): capsule 22px, pills inside, circular ArrowUp send, Stop while streaming

Feel
[ ] No transition-all on interactive elements (grep)
[ ] Press feedback (active:scale) on every clickable control
[ ] Send acknowledged synchronously; streaming text un-animated with caret
[ ] Escape closes + returns focus; focus ring visible on Tab
[ ] prefers-reduced-motion respected

Verification
[ ] tsc clean; screenshots 1440×900 dark AND light; compared vs the reference shots in this skill's assets/
