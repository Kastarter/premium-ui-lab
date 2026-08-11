# Shell grammar — the floating panel

Copy this structure (proven in the reference app behind assets/ screenshots):

```tsx
<div className="bg-background text-foreground flex h-svh w-full gap-0 p-3">
  {/* borderless icon rail ON the canvas */}
  <nav className="flex w-14 shrink-0 flex-col items-center gap-1 py-1">
    <div className="bg-foreground text-background mb-3 grid size-9 place-items-center rounded-lg">{/* brand */}</div>
    {/* nav: 40px icon buttons; active = bg-card + shadow-sm; inactive = muted hover fill */}
    <button className={cn("grid size-10 place-items-center rounded-lg transition-[background-color,color,transform] duration-150 active:scale-95",
      active ? "bg-card text-foreground shadow-sm" : "text-muted-foreground hover:bg-card/60 hover:text-foreground")}>
      <Icon className="size-[19px]" strokeWidth={1.8} />
    </button>
    <div className="mt-auto">{/* search, theme, avatar */}</div>
  </nav>
  {/* ONE floating content panel */}
  <div className="bg-card border-border/60 flex min-w-0 flex-1 overflow-hidden rounded-2xl border shadow-lg">
    {children}
  </div>
</div>
```

Rules:
- NEVER a border between rail and panel. Separation = canvas gap + fill difference.
- Inner list panes: `bg-muted/30`, no border. Headers inside panel: h-16, px-6, no border-b.
- Page content: `ScrollArea` + centered `max-w-3xl..6xl px-8 py-8`.
- Light mode: canvas is grey (`--background` ~oklch .95), panel white. Dark: canvas near-black ~.13-.16, panel ~.205.
