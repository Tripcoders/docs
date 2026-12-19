# FlowBuilder — Product Requirements Document (Build-Your-Own-Tool Edition)

**Version 1.2**

> This PRD is not about the FlowBuilder product itself — it is the **blueprint for building any tool that looks, feels and behaves exactly like FlowBuilder**. Pair it with `DESIGN-SYSTEM.md` (the complete design language: tokens, typography, components, motion, infrastructure). Together, the two documents are everything an engineer — human or AI — needs to ship a FlowBuilder-grade application.

---

## Table of contents

1. [Product vision & principles](#1-product-vision--principles)
2. [Target form](#2-target-form)
3. [Application structure](#3-application-structure)
4. [Screen-by-screen requirements](#4-screen-by-screen-requirements)
5. [Component requirements](#5-component-requirements)
6. [State & data requirements](#6-state--data-requirements)
7. [The build-engine pattern](#7-the-build-engine-pattern)
8. [Persistence & resume requirements](#8-persistence--resume-requirements)
9. [Design-system integration requirement](#9-design-system-integration-requirement)
10. [Non-functional requirements](#10-non-functional-requirements)
11. [Acceptance criteria](#11-acceptance-criteria)
12. [Build order (implementation plan)](#12-build-order-implementation-plan)

---

## 1. Product vision & principles

**Vision.** A prompt-to-output studio where nothing is hidden: every capture, every build, every decision is visible, explainable, resumable and downloadable.

**Principles (non-negotiable, apply to any tool built on this system):**

1. **Visual-first.** Any abstract backend process must have a visible representation — a graph, a board, a log stream, a live window. If it happens, the user can watch it happen.
2. **Nothing disappears.** Captures autosave. Drafts persist with full selection state. Interrupted builds resume exactly where they stopped. Failed steps are retryable.
3. **Quiet surfaces, honest signals.** Flat cards, hairline borders, hover = darker fill only. Glows and motion only where they mean something.
4. **Everything explains itself.** Status badges, info hints on artifacts ("What is this file? What's it useful for?"), a co-pilot that can explain any part in plain language.
5. **Skeleton or data — never blank.** Every loading surface shows a skeleton matching its final layout — skeletons render with the very first paint, never delayed.
6. **One design language everywhere.** Purple-forward tokens, Montserrat, lucide icons at 2.25 rounded strokes, the same motion curves in every corner of the app.

## 2. Target form

- Single-page application shell with client-side view switching (one route, many views).
- Responsive: mobile-first layouts that enhance at `sm`/`md`/`lg`/`xl`.
- Light and dark themes; the navigation rail is always dark.
- Works fully from the Preview Panel; no external ports or absolute URLs.

## 3. Application structure

### 3.1 Shell anatomy (top to bottom, left to right)

```
┌──────────┬──────────────────────────────────────────────┐
│ SIDEBAR  │ HEADER (sticky): trigger · breadcrumb ·       │
│ (dark)   │   AI Lab · Live logs · New ▾ · theme toggle  │
│          ├──────────────────────────────────────────────┤
│ Brand    │                                              │
│ Studio   │              MAIN (view)                     │
│  ├ Dash  │                                              │
│  └ Cap   │   max-w-7xl · p-4 sm:p-6 lg:p-8              │
│ Build    │                                              │
│  ├ AI Lab│                                              │
│  ├ Wf Bld│                                              │
│  └ DS    │                                              │
│ Engine   ├──────────────────────────────────────────────┤
│ (bare)   │ FOOTER (mt-auto): mark · links · engine ver  │
└──────────┴──────────────────────────────────────────────┘
```

- **Sidebar:** collapsible to icon rail. Groups: "Studio" (core views) and "Build" (creation views). Footer = engine status: a *bare* button (no background, no border) with the circuit icon + breathing halo + name + Online/Standby; opens the persisted engine-settings popover.
- **Header:** breadcrumb (parent / current), AI Lab shortcut, Live logs toggle (active state = primary fill; pulsing dot while log events arrive), ShinyButton "New" dropdown, theme toggle.
- **Retractable live logs console** available on every view.

### 3.2 View map

| View | Purpose |
|---|---|
| Dashboard | Stats, how-it-works steps, kanban board, recent captures |
| Capture | Save text/voice prompts; dictate with transcript |
| Design Systems | Extract/manage design systems (URL / paste / upload); versions; docs downloads |
| Workflow Builder | The 4-step create form + the persistence panel (saved & in-progress workflows) |
| Workflow detail | Status, to-do list, live log, doc tabs, downloads, live window, co-pilot |
| AI Lab | Blueprint graph, guided interview, simulation console, terminal studio |

## 4. Screen-by-screen requirements

### 4.1 Dashboard

1. **Stat cards (4):** Saved prompts · Design systems · Workflows · Ready to build. Layout: number + label + 2-line desc left, single ink icon right. **Skeletons render with the very first paint** (no entrance-animation delay) while data is in flight.
2. **How-it-works steps (4):** numbered `01–04` cards on the darker step surface; no icons; click-to-navigate.
3. **Workflow board:** kanban Drafts/Building/Ready/Failed; **skeletons while loading**; cards clickable; building cards get the border beam + progress; live-poll (2.5s) while anything is building.
4. **Recent captures:** 3-col grid; voice = mic icon, text = pen icon; starred = filled star; click → open in builder. **Skeletons while loading.**

### 4.2 Capture

Text/paste/voice capture. Voice recording shows the inner-molten glow while active, canvas waveform + volume readout, a progress bar under the box, and the transcript with a copy action when done. Captures autosave when "voice persistency" is on. Auto-build preference jumps straight to the builder after save.

### 4.3 Design Systems

- Grid of extracted systems (favicon, name, swatch strip, source badge). Skeletons (6 tiles) while loading.
- Creation: From URL (browser-agent crawl, terminal-style progress panel that never hard-fails — proxies/fallbacks always produce a synthetic system), Paste markdown, Upload .md.
- Detail drawer with versions, token tables, markdown preview.
- The studio's own `DESIGN-SYSTEM.md` and `PRD.md` are delivered **outside the application** (in the project chat), not as in-app downloads — the app never documents itself through its own UI.

### 4.4 Workflow Builder

1. **Persistence panel (top):** "Your workflows" card listing every workflow. Groups: **Continue where you left off** (draft/building/failed) and **Saved builds** (ready). Each row: platform icon, title, status badge, actions:
   - draft → **Resume editing** (loads prompt/title/platform/stack/design system into the form; edits update the workflow **in place**)
   - building (stalled) / failed → **Continue build** (resumes the pipeline from the first non-done step)
   - always → **Open**
   Rows show progress bars while building, tech badges, platform label, time ago. **Skeleton while loading.** Live-poll (3s) while anything builds.
2. **Step 1 — Prompt:** title (optional) + prompt textarea; auto-fills from a chosen capture. An **Import .md** button loads a Markdown blueprint: the document fills the prompt box, names the workflow from its first H1 heading (or the file name), and the AI **self-analyzes the document** — what it is, what it will do, the platform, and the tech stack — auto-applying the detected platform + stack unless the user picked a platform manually. The analysis panel is dismissable and lists detected technologies as logo chips.
3. **Step 2 — Platform:** selectable tiles (icon, name, blurb, checkmark on select; lift on hover). Six platforms: AI Engineering, Web Application, Mobile App (cross-platform and fully native), Desktop App (web-tech shells and native toolkits), CLI / API / Backend, Browser Extension.
4. **Step 3 — Stack:** curated stack cards with tech badges; "AI pick" ribbon on the recommendation; CTO AI helper (reasoning, confidence, considerations, best pairs). Stacks include the AI-forward native pairings — Native Android (Kotlin + Java), Native iOS (Swift + Objective-C), .NET 9 + WinUI 3, Qt 6 + C++ — each pairing on-device AI (Gemini Nano, Core ML, ML.NET) and AI build agents (GitHub Copilot) alongside the platform language.
5. **Step 4 — Design system:** root select + version select with favicon tiles and swatch strips.
6. **Sticky create bar:** state summary + `Save as draft`/`Save changes` + `Build entire workflow…`/`Rebuild with your updates`.
7. **Editing banner** while editing a resumed workflow, with a "Start fresh" escape.

### 4.5 Workflow detail

- Header: back to Dashboard, title, status badge, platform badge, summary, stack chips (tooltips with role/note), design system chip with color strip.
- Actions: build/retry/rebuild (with info hint), **Continue build** (when the build is stalled — with info hint), Live window, Download dropdown (full md/json + per-artifact), delete (confirm dialog).
- Right rail (always visible): **Build to-do list** (progress bar, step rows with status icons; if stalled, an amber interruption notice with a Continue build button) + **terminal log**.
- Doc tabs for all 12 artifacts, rendered markdown, info dialogs explaining each artifact.
- Stalled build → poll continues; toast fires exactly once on completion.

### 4.6 AI Lab

Prompt bar → generated blueprint. **Graph canvas** (numbered, color-coded, breathing active nodes, click-to-inspect drawer), **guided interview** (why + options; answers retained; context budget meter; finalize), **simulation console** (browser frame + logs + PiP view modes + telemetry + Nova mascot narration + design-system skin picker), **terminal studio** (shell selector, whitelisted commands, TUI installer), **runtime matrix** (Python/React/TypeScript target detection).

## 5. Component requirements

Every component below is specified exactly in `DESIGN-SYSTEM.md` §8–§11; build them from that spec:

1. Ink stat card (+ full-body skeleton state)
2. Step card (numbered, no icons)
3. Kanban column + workflow card (+ skeleton states)
4. Persistence row card (resume/continue/open actions)
5. ShinyButton (hero CTA) and standard Button set
6. Status badges, count pills, kind chips
7. Skeletons for every data surface
8. Empty states (dashed border, hero icon, guidance, one action)
9. Info hints + info dialogs (every artifact explains itself)
10. Engine status popover (persisted settings)
11. Live logs console + retractable panel
12. Terminal log component
13. Tech badges (locally served brand logos + monogram fallback), favicon tiles, platform icons
14. Voice recorder (molten glow, waveform, volume, transcript)
15. BeamBorder for in-motion cards; engine-pulse; light leaks; inner-molten (see DS §11.3)

## 6. State & data requirements

- **Client state (Zustand):** current view, active ids, builder entry, logs open + activity timestamp. No route changes for view switching.
- **Preferences (Zustand persist):** engine settings survive reloads (localStorage).
- **Fetch layer:** `apiGet`/`apiSend` helpers with JSON error extraction; API routes only (no server actions for data).
- **Polling:** workflow detail 2s; lists 2.5–3s; in-flight guards prevent pile-ups; a single completion toast per transition.
- **Serialization:** one serializer per entity; `parseJson` with fallbacks everywhere — malformed stored data must degrade, never crash.

## 7. The build-engine pattern

Any long-running generation follows this contract:

1. **A visible plan first.** A 10-step to-do list exists before work starts.
2. **Incremental persistence.** Each step persists its output as it completes — docs, step status, progress, log lines.
3. **A self-analysis pass.** Audit every output for emptiness/failure markers; regenerate critical pieces once; a bounded critique reviews the digest; the report lands in the log.
4. **Registry + stall detection.** A process-wide registry of live runs; "building but not running" is surfaced to the UI as a resumable state.
5. **Audit trail.** Every meaningful action appends an immutable event row.

## 8. Persistence & resume requirements

**Requirement: the user can always continue exactly where they left off.**

1. **Saved drafts** reopen in the builder with prompt, title, platform, stack and design system restored (stack restored by saved id, with a name-match fallback for legacy rows).
2. **Editing updates in place** — no duplicate workflows from resuming.
3. **Interrupted builds** (restart, closed tab, crash) are detected (`buildStalled`) and offer one-click **Continue build**, which skips every completed step and resumes at the first unfinished one — log and progress kept.
4. **Failed builds** offer the same resume (retry from failure point) plus a clean rebuild.
5. **Archive** is soft (`archivedAt`), restorable, excluded from default lists.

## 9. Design-system integration requirement

- The application must be skinnable by any extracted design system: tokens (colors, typography, radius, shadows, spacing, motion) drive the theme at runtime.
- The design-system markdown and token tables are first-class citizens in the UI (preview, edit, version, revert).
- The studio's own documentation (`DESIGN-SYSTEM.md`, `PRD.md`) lives outside the application UI and is delivered in the project chat — the app itself never hosts its own documentation downloads.

## 10. Non-functional requirements

- **Framework:** Next.js App Router, TypeScript strict. **Styling:** Tailwind + shadcn/ui (New York). **Icons:** lucide-react only.
- **Data:** Prisma + SQLite. **AI:** z-ai-web-dev-sdk, server-side only.
- **Responsive & accessible:** mobile-first; semantic landmarks; labeled controls; visible focus rings; ≥44px touch targets; `prefers-reduced-motion` honored.
- **Sticky footer** on every page (min-height column + `mt-auto`).
- **Lint/typecheck clean.** No unbounded lists (max-height + nice-scroll). No blue/indigo. No Sparkles-family icons.

## 11. Acceptance criteria

1. Every data surface shows a skeleton while loading — including the four dashboard stat cards — and nothing shifts when data arrives. Skeletons appear with the first paint; there is no delayed appearance.
2. A draft saved, page reloaded, and reopened in the builder restores every selection and updates in place.
3. A build interrupted mid-run offers "Continue build" in both the builder panel and the workflow page; resuming skips completed steps and completes the workflow.
4. The build log and to-do list update live during builds; a single toast fires on completion.
5. The design system can be extracted from a URL and applied; the app re-skins accordingly.
6. Light-mode card strokes are clearly visible; icons render at 2.25 rounded strokes everywhere; no Sparkles icons exist anywhere.
7. Light and dark themes both pass visual inspection on mobile and desktop widths; footer is bottom-pinned on short pages and pushed down on long pages.
8. Importing a .md blueprint fills the prompt + title and auto-detects the platform, stack and tech stack (a manually chosen platform is never overridden).
9. Every catalog technology resolves a real brand logo (locally served from `/logos`) or a clean monogram — never a broken image.

## 12. Build order (implementation plan)

1. **Foundation:** tokens (globals.css), fonts, theme provider, app shell (sidebar + header + sticky footer).
2. **Core UI kit:** buttons (incl. ShinyButton), cards (ink/step), badges, skeletons, tooltips, dropdowns/popovers/selects, toasts, nice-scroll.
3. **Data layer:** Prisma schema, API routes, serializer, fetch helpers, Zustand stores.
4. **Views in order:** Dashboard → Capture → Design Systems → Workflow Builder (+ persistence panel) → Workflow detail (+ resume) → AI Lab.
5. **Engine:** build pipeline with incremental persistence, self-analysis, registry, resume, audit trail, live polling.
6. **Signature motion:** engine pulse, molten recorder, border beam, node breathing, entrance staggers.
7. **Docs:** write DESIGN-SYSTEM.md + PRD.md from the final implementation and deliver them in the project chat (not wired into the app UI).
8. **Verify:** lint, typecheck, browser pass over every view and every interaction (skeletons, resume flows, themes, responsiveness).
