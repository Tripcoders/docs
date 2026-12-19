# FlowBuilder Design System

**Version 1.2 — the complete design language of the FlowBuilder application.**

This document is the single source of truth for FlowBuilder's entire visual and interactive language. Follow it precisely and any tool you build — dashboard, studio, terminal app, admin panel — will look, feel and behave exactly like FlowBuilder. It covers: design philosophy, color tokens, typography, spacing, layout, iconography, the logo system, every component pattern, dropdowns, skeleton and lazy loading, all animations and motion, backend and UI infrastructure, and how icons and logos are pulled.

---

## Table of contents

1. [Design philosophy](#1-design-philosophy)
2. [Color system](#2-color-system)
3. [Typography](#3-typography)
4. [Spacing, layout & grids](#4-spacing-layout--grids)
5. [Borders, radii & elevation](#5-borders-radii--elevation)
6. [Iconography](#6-iconography)
7. [Logo system](#7-logo-system)
8. [Component patterns](#8-component-patterns)
9. [Dropdowns, popovers & selects](#9-dropdowns-popovers--selects)
10. [Skeleton & lazy loading](#10-skeleton--lazy-loading)
11. [Motion & animations](#11-motion--animations)
12. [Scrollbars](#12-scrollbars)
13. [App shell & navigation](#13-app-shell--navigation)
14. [Sticky footer rule](#14-sticky-footer-rule)
15. [Dark mode](#15-dark-mode)
16. [Toasts & feedback](#16-toasts--feedback)
17. [How tech icons & logos are pulled](#17-how-tech-icons--logos-are-pulled)
18. [Backend infrastructure](#18-backend-infrastructure)
19. [UI infrastructure](#19-ui-infrastructure)
20. [Accessibility](#20-accessibility)
21. [Do's and don'ts](#21-dos-and-donts)

---

## 1. Design philosophy

- **Purple-forward, never blue/indigo.** The brand hue is a deep violet (`oklch(0.33 0.28 294)` light / `oklch(0.47 0.28 294)` dark). No indigo or blue accents anywhere unless explicitly requested.
- **Quiet surfaces, honest signals.** Cards are flat with hairline borders. Hover is always a *quiet darker fill* — borders never change on hover. Glows exist only where they carry meaning (recording = molten, building = beam, online = breathing pulse).
- **Everything is visible.** Nothing loads silently: skeletons appear while data loads, builds stream their log, statuses are labeled with badges.
- **One shared ink tone.** Stat icons and numerals use a single neutral ink (`--stat-ink`), not per-card accent rainbows.
- **Motion with purpose.** Every animation communicates state (alive, working, moving) and respects `prefers-reduced-motion`.

## 2. Color system

All colors are OKLCH CSS variables defined in `globals.css`, consumed via Tailwind theme tokens (`bg-background`, `text-foreground`, `border-border`, `bg-card`, `text-primary`, …).

### 2.1 Light theme (`:root`)

| Token | Value | Use |
|---|---|---|
| `--background` | `oklch(0.987 0.004 300)` | App canvas |
| `--foreground` | `oklch(0.216 0.012 295)` | Body text |
| `--card` | `oklch(1 0 0)` | Card surface |
| `--card-2` | `oklch(0.966 0.008 300)` | Accent card surface (stat tiles) — a touch darker than white |
| `--popover` | `oklch(1 0 0)` | Popover/menu surface |
| `--primary` | `oklch(0.33 0.28 294)` | Deep brand violet — buttons, links, active states |
| `--primary-foreground` | `oklch(0.985 0.001 0)` | Text on primary |
| `--secondary` / `--muted` | `oklch(0.965 0.006 300)` | Muted fills |
| `--muted-foreground` | `oklch(0.532 0.02 295)` | Secondary text |
| `--accent` | `oklch(0.94 0.038 300)` | Hover accents |
| `--destructive` | `oklch(0.577 0.245 27.325)` | Errors |
| `--border` | `oklch(0.874 0.012 300)` | Hairlines — deliberately dark enough to stay visible on white cards |
| `--input` | `oklch(0.874 0.012 300)` | Input strokes |
| `--ring` | `oklch(0.33 0.28 294)` | Focus rings |

### 2.2 Dark theme (`.dark`)

| Token | Value | Use |
|---|---|---|
| `--background` | `oklch(0.178 0.012 295)` | App canvas |
| `--foreground` | `oklch(0.937 0.006 300)` | Body text |
| `--card` | `oklch(0.229 0.015 295)` | Card surface |
| `--card-2` | `oklch(0.202 0.017 295)` | Accent card surface |
| `--popover` | `oklch(0.241 0.015 295)` | Popover surface |
| `--primary` | `oklch(0.47 0.28 294)` | Deep saturated violet |
| `--border` | `oklch(0.293 0.025 295)` | Hairlines |
| `--muted-foreground` | `oklch(0.679 0.02 300)` | Secondary text |

### 2.3 Sidebar (always dark, both themes)

| Token | Light value | Dark value |
|---|---|---|
| `--sidebar` | `oklch(0.205 0.02 295)` | `oklch(0.155 0.015 295)` |
| `--sidebar-foreground` | `oklch(0.937 0.006 300)` | same |
| `--sidebar-accent` | `oklch(0.293 0.025 295)` | `oklch(0.268 0.025 295)` |
| `--sidebar-border` | `oklch(0.293 0.025 295)` | `oklch(0.268 0.025 295)` |

### 2.4 Functional colors

- Success / ready: emerald (`text-emerald-500`, `bg-emerald-500/10`)
- Building / active: primary violet
- Failure: destructive red
- Interrupted / warning: amber (`border-amber-500/30 bg-amber-500/10`)
- Chart ramp: `--chart-1..5`, purple-led (`oklch(0.33 0.28 294)` → lighter violets, magenta, neutral)

### 2.5 AI Lab functional hues (kind colors)

Muted, purposeful hues used only for node kinds, edge tints and halos in the engineering canvas:

```
--lab-input   oklch(0.66 0.11 80)   amber    --lab-agent    oklch(0.68 0.11 275)  violet
--lab-data    oklch(0.66 0.10 145)  green    --lab-service oklch(0.68 0.11 30)   coral
--lab-model   oklch(0.68 0.12 300)  purple   --lab-storage  oklch(0.66 0.09 60)  sand
--lab-layer   oklch(0.68 0.11 330)  magenta  --lab-infra    oklch(0.68 0.10 195) teal
--lab-tool    oklch(0.66 0.10 120)  lime     --lab-eval     oklch(0.68 0.11 5)   red
--lab-output  oklch(0.68 0.12 295)  brand    --lab-user     oklch(0.68 0.02 295) neutral
```

### 2.6 Stat ink

One neutral ink for stat icons and step numerals — never per-card accents:

```
--stat-ink: oklch(0.46 0.015 295)          /* light */
--stat-ink: oklch(0.74 0.012 295)          /* dark  */
```

## 3. Typography

### 3.1 Fonts

- **UI font:** Montserrat (Google), weights 400/500/600/700/800, `display: swap`, loaded via `next/font` as `--font-montserrat`.
- **Mono font:** Geist Mono, loaded as `--font-geist-mono`. Used for terminals, logs, code (`terminal-log`, `font-mono`).

### 3.2 Global rules

```css
body {
  font-family: var(--font-montserrat), ui-sans-serif, system-ui, sans-serif;
  letter-spacing: -0.005em;      /* brand tracking spec — everywhere */
  font-weight: 500;             /* paragraph text runs medium by design */
  font-feature-settings: 'ss01';
}
```

### 3.3 Hierarchy

| Level | Weight | Line height | Notes |
|---|---|---|---|
| h1 / display | 700 | 1.15 | Reserved for the top of a page |
| h2 | 600 | 1.2 | Section headers |
| h3 | 600 | 1.3 | Card headers |
| h4–h6 | 600 | 1.35 | Sub-headers |
| p (body) | 500 | relaxed | |
| small print | 500 | — | `text-xs text-muted-foreground` |

All headings get `text-wrap: balance`.

### 3.4 Scale (Tailwind classes used in this app)

- Page title: `text-2xl font-bold tracking-tight`
- Section header: `text-lg font-bold tracking-tight`
- Card title: `text-base font-semibold`
- Stat number: `text-xl font-bold tabular-nums`
- Body: `text-sm`
- Meta/labels: `text-xs` / `text-[11px]` / `text-[10px]`
- Uppercase labels: `text-xs font-semibold uppercase tracking-wide text-muted-foreground` (section eyebrows)

## 4. Spacing, layout & grids

- **Page container:** `mx-auto w-full max-w-7xl space-y-6 p-4 sm:p-6 lg:p-8` (wide views) or `max-w-4xl` (form views).
- **Section rhythm:** `space-y-6`–`space-y-8` between sections; `gap-2.5`–`gap-4` between cards in a grid.
- **Card padding:** `p-3.5`–`p-5` (compact rows `p-3`), `px-3 py-2.5` for stat tiles.
- **Stat grid:** `grid grid-cols-2 gap-2.5 sm:gap-3 lg:grid-cols-4`.
- **Card grids:** `grid gap-4 sm:grid-cols-2 lg:grid-cols-3` (design systems), `md:grid-cols-2 xl:grid-cols-4` (kanban).
- **Long lists:** `max-h-96 overflow-y-auto` (or `max-h-[22rem]`) with the `nice-scroll` class — never unbounded.
- **Form steps:** one `Card` per step, numbered with a `StepBadge` (28×28 rounded tile, `bg-primary/10 text-primary`).

## 5. Borders, radii & elevation

- **Base radius:** `--radius: 0.625rem` (10px). Derived: `sm` 6px, `md` 8px, `lg` 10px, `xl` 14px.
- **Cards:** `rounded-lg` + `border border-border/70` + `shadow-none` (quiet surfaces; use `shadow-sm` sparingly).
- **Inner top stroke:** `.ink-card` and `.ink-inset` add `inset 0 1px 0 rgba(255,255,255,0.05)` so the border reads as drawn *inside* the card.
- **Quiet hover rule:** hover = darker fill only (`.quiet-hover:hover { background: color-mix(in oklab, var(--card) 90%, var(--background)) }`). Borders NEVER change on hover.
- **Stat cards:** `.ink-card` — surface `var(--card-2)`, hover `color-mix(in oklab, var(--card-2) 88%, var(--background))`.
- **Step cards:** `.step-card` — a noticeably darker tier: `color-mix(in oklab, var(--card) 58%, var(--muted))` light / `color-mix(in oklab, var(--card) 16%, var(--background))` dark.
- **Dashed borders** (`border-dashed border-border/60-70`) mark empty states and placeholders.

## 6. Iconography

- **Library:** `lucide-react` only.
- **Global stroke spec** (applied in `globals.css` to every `svg.lucide`):

```css
svg.lucide {
  stroke-width: 2.25;        /* slightly thicker than default for dominance */
  stroke-linecap: round;     /* always rounded caps */
  stroke-linejoin: round;    /* always rounded joins */
}
```

- **Sizes:** `h-4 w-4` standard · `h-3.5 w-3.5` compact/buttons · `h-3 w-3` inline/mini · `h-8 w-8` empty-state hero.
- **Placement:** stat-card icons sit on the RIGHT edge, bare (no background tile), tinted `--stat-ink` via `.stat-icon`. Step cards carry NO icons — only numbers and text.
- **Sidebar nav icons:** `h-4 w-4`, inherit the menu button color; active item highlighted by the button fill, not the icon.
- **Status badges:** tiny icon + label inside a badge (Hammer = building, BadgeCheck = ready, CircleX = failed, FileText = draft/archived).
- **No sparkles rule:** the Sparkles / WandSparkles icon family is banned in this application. Every icon must be a literal representation of the label it accompanies (examples below).

| Context | Correct icon |
|---|---|
| System pipeline / graph | `Waypoints` |
| AI co-pilot / assistant | `Bot` |
| Generate / finalize blueprint | `DraftingCompass` |
| Explain / idea | `Lightbulb` |
| Design system styling | `Palette` |
| Info note | `Info` |
| Simplified/condensed rendering | `Shrink` |
| Continue build | `Play` |
| Resume editing | `PenLine` |
| Your workflows / history | `History` |

## 7. Logo system

- **Structure:** inline SVG paths (no raster), `fill="currentColor"` so the mark always inherits the exact brand purple of its context (`text-primary`).
- **Variants:**
  - `variant="mark"` — the icon alone, viewBox `0 0 68 72`. Used: collapsed sidebar, footer, favicon-style contexts.
  - `variant="full"` — mark + wordmark, viewBox `0 0 303 72`. Used: expanded sidebar header. Wordmark is white-on-dark (inherits currentColor).
- **Sidebar usage:** mark sits in a 36×36 `rounded-xl bg-sidebar/60` tile; wordmark block to its right with `font-semibold tracking-tight` title and `text-[11px] text-sidebar-foreground/50` subtitle.
- **Footer usage:** `h-4 w-4` mark inline with the copyright line.
- **Favicon:** `/logo-mark.svg`.
- **Sheet/drawer logo header:** any drawer that opens over the app repeats the same pattern — mark tile on the left, title + subtitle stacked right, close affordance on the far right.

## 8. Component patterns

### 8.1 Stat cards ("ink cards")

```
Card: rounded-lg border-border/70 shadow-none overflow-hidden + .ink-card
Body: flex items-start justify-between gap-2 px-3 py-2.5
Left  : number (text-xl font-bold tabular-nums, --stat-ink neutral, never a hue)
        label (text-[11px] font-semibold)
        desc  (text-[10px] leading-snug, 2 lines)
Right : icon only, .stat-icon, h-4 w-4, no background
```

Hover: quieter darker fill, border never changes. Clicking navigates.

### 8.2 Step cards (visual pipeline row)

Number (`01`–`04`, `text-[11px] font-bold tabular-nums` in `--stat-ink`) + uppercase title + one-line description on the darker `.step-card` surface. No icons, ever.

### 8.3 Kanban board

Four columns (Drafts / Building / Ready / Failed), each `rounded-xl border border-border/70 bg-muted/30 p-2.5`. Column header: status icon (colored by status), `text-xs font-semibold uppercase tracking-wider` label, count pill (`rounded-full bg-background ring-1 ring-border`). Cards inside: `.ink-inset .quiet-hover` rows with platform icon, title, 2-line summary, design-system color strip (1.5px), status row with stacked `TechBadge`s, status badge, platform label + relative time.

### 8.4 Workflow cards in lists (persistence rows)

`motion.div` with `ink-inset quiet-hover rounded-lg border border-border/70 bg-card p-3`. First row: platform icon · title (`truncate text-sm font-semibold`) · status badge · action cluster (Resume editing / Continue build / Open). Below: building progress (Progress bar + `X% · building docs…`), tech badges (up to 5, `-space-x-1.5`, `ring-2 ring-card`), platform label + time ago.

### 8.5 Buttons

- **Primary:** default shadcn `Button` (primary fill, `rounded-md`, `gap-1.5`, icon left).
- **Secondary/outline:** `variant="outline"` for tertiary actions; `variant="ghost"` for quiet actions (`Open`, nav).
- **Hero CTA:** `ShinyButton` — dark violet fill (`var(--primary)`), rotating conic gleam sweeping the border (`accentColor #a78bfa`, soft fuchsia `#f0abfc` on hover), subtle speckle (`opacity 0.4`), sheen, breathing glow. In-app usage: `size="sm" cornerRadius={8} sweepDuration={4}`. Honors `prefers-reduced-motion`.
- **Button sizing in toolbars:** `size="sm" className="h-8 gap-1.5"`.

### 8.6 Badges & chips

- Status badge: outline badge + status classes (e.g. `bg-emerald-500/10 text-emerald-500 border-emerald-500/25`) + icon.
- Kind chip: `Badge variant="secondary"` with `text-[10px] uppercase tracking-wide`.
- Count pill: `rounded-full bg-background px-2 py-0.5 text-[10px] font-semibold tabular-nums ring-1 ring-border`.

### 8.7 Empty states

Dashed-border card, centered, muted hero icon (`h-8 w-8 text-muted-foreground/40`), one sentence of guidance, one primary action button. Never scold; always offer the next step.

## 9. Dropdowns, popovers & selects

All overlays are shadcn/Radix (New York style) with app tokens.

- **Dropdown menu:** trigger is a `Button` (often `ShinyButton` with a `ChevronDown`); content `w-52`–`w-72`, `align="end"`, items `gap-2 py-2.5` with icon + label (+ inline `InfoHint`). Separators between groups; a `DropdownMenuLabel text-xs text-muted-foreground` caps groups.
- **Popover (engine settings):** `side="right" align="end" sideOffset={8}`, `w-72 p-0`. Header strip (`border-b border-border px-4 py-3`) with icon, title, subtitle, status pill. Body: `divide-y divide-border` rows — each row is label + helper text (`text-[11px] leading-snug text-muted-foreground`) + control (`Switch`, segmented buttons, `Slider`). Footer: `border-t border-border px-4 py-2.5` with quiet actions.
- **Select:** full-width trigger, items carry leading glyph (favicon tile, swatch strip, or icon) + label; version selects group with `Layers` / `GitBranch` icons.
- **Sheets/drawers:** right side, `SheetContent` with standard header; exit action labeled literally ("Back to graph").
- **Tooltips:** used for inline identity (stack items); content `max-w-56`, title + role + note.

## 10. Skeleton & lazy loading

**Rule: no surface ever renders as empty while its data is in flight.** Every data view skeleton-matches its final layout so nothing shifts when data arrives.

- **Stat cards:** while loading, the card chrome stays and the body becomes skeletons — number (`Skeleton h-5 w-9`), label (`h-2.5 w-2/5`), two desc lines (`h-2 w-full` + `h-2 w-3/5`), and an icon square (`h-4 w-4 rounded-md`). The skeletons are part of the server-rendered first paint — they appear the instant the page loads, with no entrance-animation delay.
- **Kanban:** `Skeleton className="h-64 rounded-xl"` per column.
- **Card grids:** 3–6 `Skeleton h-28 rounded-xl` cards matching the final grid.
- **Panel lists:** `h-4 w-44` header skeleton + `h-16` row skeletons inside the card chrome.
- Skeletons use the shadcn `Skeleton` component (muted pulse).

## 11. Motion & animations

Motion is Framer Motion + CSS keyframes. Everything respects `prefers-reduced-motion`.

### 11.1 Page & card entrances

- View/page: `initial={{ opacity: 0, y: 10 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.35, ease: 'easeOut' }}`
- Cards in grids: same with `delay: Math.min(i * 0.04, 0.3)` stagger (stats use `i * 0.05`).
- List rows: `{ opacity: 0, y: 4 }` → `{ opacity: 1, y: 0 }`, `duration 0.25`.
- Buttons/cards that lift: `hover:-translate-y-0.5 hover:shadow-md` (only on selection tiles).
- **Exception — skeleton-first surfaces:** loading skeletons must never be hidden by an entrance animation. Stat cards render their skeleton state with zero delay on the first paint.

### 11.2 Hover (quiet rule)

Background fill darkens over `0.18s ease`. Borders never change. See `.ink-card`, `.quiet-hover`, `.step-card`.

### 11.3 Signature effects (CSS, `globals.css`)

| Effect | Class | What it looks like | Where |
|---|---|---|---|
| Engine breathing | `.engine-pulse` | radial violet halo scaling 0.86→1.08, opacity 0.35→0.85, 2.8s ease-in-out loop (12s reduced-motion) | sidebar engine icon, online |
| Molten recording | `.inner-molten` | two counter-rotating conic blobs (7s + 9s reverse), blur 20–26px, violet→fuchsia→pink ramp, inset 2px | voice recorder while capturing |
| Border beam | `BeamBorder` | rotating conic light on the border, `beamWidth 2.5`, `duration 3.2`, colorful variant | workflow cards that are building |
| Light leak | `.light-leak-*` | blurred inner-edge radial glows (right edge / corners), `mix-blend-mode: plus-lighter`, opacity 0.34–0.5 (0.28–0.42 dark) | select hero surfaces |
| Node breathing | `.lab-node-active` | 1.5px hue border + 14–22px hue glow breathing at 2.2s in the node's own kind color | the graph node currently executing |
| Pulse ring | `.recording-pulse` | 1.4s `pulse-ring` ripple behind round rec controls | record button |
| Spinners | `Loader2 animate-spin` | standard busy affordance | every async action button |

### 11.4 Drawer/sheet open-close

Radix sheet with CSS transform transitions (`data-[state]` driven). Content slides in from the right over a dimmed scrim; the exit action is a labeled button (never an unlabeled X only).

## 12. Scrollbars

`.nice-scroll` everywhere a panel or list scrolls:

```css
scrollbar-width: thin;
scrollbar-color: color-mix(in oklab, var(--muted-foreground) 35%, transparent) transparent;
/* 8px thumb, 30% ink, 999px pill; transparent track */
```

## 13. App shell & navigation

- **Shell:** shadcn `SidebarProvider` + dark `Sidebar` (`collapsible="icon"`) + `SidebarInset` main column.
- **Sidebar groups:** "Studio" (Dashboard, Capture) and "Build" (AI Lab, Workflow Builder, Design Systems). Items: icon + title, `tooltip` when collapsed.
- **Header (sticky):** `SidebarTrigger` · breadcrumb (Dashboard / current view) · right cluster: AI Lab ghost button, Live logs outline button (active = primary fill; pulsing dot while logs stream), `ShinyButton` "New" dropdown (Capture text or voice / New workflow / Design system from URL), theme toggle.
- **Engine status footer (sidebar rail):** a *bare* button — no background, no border. CircuitBoard icon in brand violet with the breathing halo when online, "FlowBuilder Engine" + Online/Standby line, settings gear on the right. Opens the persisted engine settings popover.
- **Views** (client-side switch, no route changes): dashboard · capture · design-systems · builder · workflow detail · ai-lab.

## 14. Sticky footer rule

Main column is `flex min-h-screen flex-col`; `<main>` is `flex-1`; footer uses `mt-auto`. Short pages: footer sits at the viewport bottom. Long pages: it is pushed down naturally, never overlapping. Footer content: mark + "flowbuilder — prompt-to-workflow studio", quiet links (Design systems, Workflow builder), "Engine v1.1".

## 15. Dark mode

- `next-themes`, `attribute="class"`, `defaultTheme="system"`, `disableTransitionOnChange`.
- The sidebar is dark in BOTH themes (its own token set).
- Light mode card strokes are intentionally darker than a default palette so hairlines stay visible on white (see §2.1).
- Theme toggle: ghost icon button, Sun (dark mode) / Moon (light mode).

## 16. Toasts & feedback

- `sonner`, `position="bottom-right"`.
- Success on completion, info for navigations/resumes, warning for degraded flows, error for failures. Messages say *what happened* and *what to do next*.
- Every async button shows its own busy state (spinner + "…"/gerund label) — never a silent wait.

## 17. How tech icons & logos are pulled

- **Tech badges (`TechBadge`):** real brand glyphs served **locally from `/logos/*.svg`** (imported once from free public icon sources — Simple Icons, Devicon and the projects' own sites — so there is zero runtime CDN dependency), drawn via CSS `mask` so they inherit the tech's brand color and stay legible in both themes. The file is probed with an `Image()` onload check; on failure (or for unknown techs) it falls back to a brand-colored monogram tile (`h-7 w-7 rounded-md`, first letters, luminance-checked text color).
- **Favicons (design systems):** a scraped `iconUrl` rendered in a `rounded-[3px] ring-1 ring-border/70` tile with a tinted-initial fallback.
- **Platform icons:** per-platform lucide glyphs via `PlatformIcon`.
- **Brand logo:** inline SVG paths, currentColor — see §7.

## 18. Backend infrastructure

### 18.1 Stack

Next.js (App Router, route handlers only — no server actions for data), TypeScript strict, Prisma + SQLite, z-ai-web-dev-sdk for all AI features (server-side only), lucide-react, Tailwind + shadcn/ui, Zustand (client state), Framer Motion.

### 18.2 API surface

| Endpoint | Purpose |
|---|---|
| `GET/POST /api/entries`, `PATCH/DELETE /api/entries/[id]` | captured prompts/transcripts |
| `GET/POST /api/design-systems`, `GET/PATCH/DELETE /api/design-systems/[id]`, `POST /api/design-systems/scrape`, `POST /api/design-systems/[id]/version` | design systems, URL scraping, versions |
| `GET/POST /api/workflows` | list (filters: `?status=`, `?archived=1`; every row carries `buildStalled`) / create (with `draftState`) |
| `GET/PATCH/DELETE /api/workflows/[id]` | detail (includes `events` audit trail + `buildStalled`) / update (incl. `draftState`, `archived`) / delete |
| `POST /api/workflows/[id]/build` | start a build; `{ resume: true }` continues an interrupted build from the first non-done step |
| `POST /api/workflows/[id]/assistant` | co-pilot chat with full workflow context |
| `GET /api/workflows/[id]/export` | downloadable artifacts (md/json) |
| `GET/POST /api/ai-lab/*` | blueprint, projects, explain, sim chat/speak |
| `GET /api/tech/recommend` | CTO stack recommendation |
| `POST /api/import/analyze` | AI self-analysis of an imported .md blueprint (what it is / does, platform, stack, tech stack) |
| `POST /api/transcribe` | voice → text |
| `GET /api/logs` | engine log stream |

### 18.3 The build engine

- 10-step pipeline (standard product / AI-engineering variants), each step persisted as it completes (docs written incrementally, `BuildStep` rows flip pending → in_progress → done).
- **Self-analysis pass:** after generation, every doc is audited (empty/short/failure markers), critical docs are regenerated once, and a bounded LLM critique reviews the digest. The report lands in the build log.
- **Build registry** (`src/lib/build-registry.ts`): process-wide map of live builds; powers stall detection (`buildStalled`) and 409 double-start protection.
- **Resume:** `POST build { resume: true }` keeps steps/docs/log/progress, resets failed/in-progress steps to pending, and the pipeline skips every step already done — an interrupted build continues exactly where it stopped.
- **Audit trail:** every meaningful action appends a `WorkflowEvent` (created / updated / build-started / build-resumed / build-done / build-failed / archived / restored).
- **Draft persistence:** `Workflow.draftState` stores the builder snapshot (chosen stackId, designSystemId, savedAt) so a saved draft reopens with every selection intact.

## 19. UI infrastructure

- **State:** `useAppStore` (Zustand) — current view, active ids, builder entry, logs panel + activity heartbeat. `usePrefs` (Zustand persist, localStorage key `flowbuilder-prefs`) — engine settings.
- **Fetch helpers:** `apiGet<T>(url)` / `apiSend<T>(url, method, body)` with JSON error extraction.
- **Live updates:** polling with in-flight guards (2s workflow detail, 2.5–3s lists) while anything is building; a single completion toast fires on the building→ready/failed transition.
- **Serialization:** one `serializeWorkflow` maps every DB row to its view shape (JSON fields parsed with `parseJson` fallbacks — malformed data never crashes the UI).

## 20. Accessibility

- Semantic landmarks: `header`, `nav`, `main`, `aside`, `footer` (aria-labeled).
- Every interactive control has an accessible name (`aria-label` or visible text); icon-only buttons are `aria-label`ed; icon-only decorations `aria-hidden`.
- Focus: visible `focus-visible:ring-2 ring-ring` (or `outline-2 outline-ring`) on every interactive element; `outline-ring/50` on all elements globally.
- Touch targets ≥ 36–44px; toasts never block actions.
- `prefers-reduced-motion`: molten 40s, engine pulse 12s, shiny sweep disabled.

## 21. Do's and don'ts

**Do**

- Skeleton every data surface; match final geometry.
- Keep borders quiet; hover by fill only.
- Put icons on the right of stat cards; never in step cards.
- Label every status, every artifact, every action ("What does X do?" info hints).
- Use one shared ink for numerals/icons in quiet contexts.

**Don't**

- No blue/indigo. No Sparkles/WandSparkles icons. No gradient text.
- No silent loading, no unbounded lists, no dead-end errors.
- No border color changes on hover. No glows on quiet surfaces.
- Never lose user data: drafts persist, builds resume, fallbacks everywhere.
