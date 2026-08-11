# Feel contract — full rules

## Acknowledgement (rule zero)
Send/submit handlers contain NO await before the UI updates. Insert the optimistic row, clear the composer synchronously, swap Send→Stop, then start the work. Verified target: user message in DOM <50ms after click.

## Motion vocabulary
- Controls: `transition-[background-color,color,transform] duration-150`, `active:scale-95` (icons) / `active:scale-[0.97-0.98]` (rows/buttons).
- Cards: `transition-shadow duration-150`, shadow-sm → hover:shadow-md.
- Overlays (menus/dialogs/palettes): 100–150ms, `scale(0.96)` + 4-8px translate from anchor side, origin-aware. Exits faster than entries.
- Composer focus: border-color + box-shadow both transition 200ms; shadow-md → shadow-lg on focus-within.
- Sidebar/panel width: `transition: width .26s cubic-bezier(0.32,0.72,0,1)` — width/transform only.
- NEVER `transition-all` on interactive elements.

## Never animate
Streaming text (append instantly; blinking caret carries the life), operational counts, drag-follow, selected-state commits, live media geometry.

## Streaming chat mechanics
- Interval-fed word chunks (~45ms), batch renders; completed messages memoized; only the live row re-renders.
- Empty streaming row → three staggered pulsing dots. Streaming row → thin `animate-pulse` caret block after text.
- Auto-scroll: `scrollIntoView({block:"end"})` instant for ambient tokens; smooth only for the user's own send.
- Stop must work before the first token (cancel the kickoff).

## Focus & keyboard
- `:focus-visible` ring on everything (ring token, 2px offset). Escape closes overlay AND returns focus to its trigger. Cmd+K palette, Cmd+Enter send. Roving arrows in menus/palettes.

## Loading & data
- Skeletons mirror final layout geometry (shell mounted, zero reflow). Spinners only for tiny local waits.
- Stale-while-revalidate: never replace shown content with a loader; refresh on visibility/attention; pause polls when hidden.
- State precedence: error → loading → content → empty. Empty ONLY after a successful load.
- Debounce by tempo: search 250-300ms, typeahead ~180ms, autosave ~1500ms; AbortController + sequence guard.
- Optimistic ONLY with deterministic local representation + snapshot rollback (reactions, toggles, drag). Authoritative commitments (RSVP, payment) wait for the server with a pending state.

## Reduced motion
Global media query: kill transitions/animations/smooth-scroll; keep state changes instant and visible.
