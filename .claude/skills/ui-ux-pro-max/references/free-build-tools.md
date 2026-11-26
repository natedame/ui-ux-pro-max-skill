# Free Front-End Build Tools (GEN-10565)

Grab-and-go sources for any ticket doing design or UI work. Every library in section 1 was
pulled live on 2026-09-27 with no account, no API key and no cap. Nate's ask: *"lists all free
possiblity build tools like CLI tool or whatever so tickets doing design work can grab anything
instantly and fast"*. **Check here before hand-building a component.** Only free sources belong
on this list; a source that starts needing a login moves to *Not free* at the bottom.

## Which of our surfaces can take what

| Surface | Stack | Takes |
|---|---|---|
| Content Need Manager (`~/apps/content-need-manager`) | Next.js + Tailwind + shadcn (`components.json` present), lucide-react | Everything in section 1 installs directly |
| Content-need proposals tool (`~/local-projects/content-need-proposals`) | Vite + React + Tailwind, no shadcn | Section 1 after `npx shadcn@latest init`, or read source with `view` and paste |
| Web Flight Deck (`~/local-ai/services/status-dashboard/src/web`) | Vanilla JS + CSS, no build step, no Tailwind | Section 2 directly; section 1 only as source to PORT |
| Native Flight Deck app (`~/local-projects/flight-deck-native`) | Kotlin + Jetpack Compose, Material 3 | Section 3 directly; section 1 only as a visual reference |
| deck-studio decks | Static HTML + its own `foundation.css` | Sections 2 and 4 |

**Why Flight Deck cannot install section 1.** Those components are React + Tailwind files. The
web Flight Deck has no React and no Tailwind, and the app is native Compose, not a web view, so
nothing installs. They are still useful: `view` prints a component's full source, and a host
ports the markup, CSS and animation by hand. Porting is real work, and the Flight Deck parity
rule (`~/local-ai/docs/flight-deck-parity.md`) means a web port is also rebuilt in Compose.

## 1. React + Tailwind + shadcn component libraries

All go through the free shadcn CLI. `view` prints the source without installing; `add` installs.
Run from the project root (the folder holding `components.json`).

| Library | Find | Install | Notes |
|---|---|---|---|
| [shadcn/ui](https://ui.shadcn.com) | `npx shadcn@latest search @shadcn -q <term>` | `npx shadcn@latest add <name>` | The base set. Raw JSON: `https://ui.shadcn.com/r/styles/new-york-v4/<name>.json` |
| [Magic UI](https://magicui.design) | `npx shadcn@latest search @magicui -q <term>` | `npx shadcn@latest add @magicui/<name>` | Animated pieces: marquee, globe, number ticker, shimmer. MIT |
| [Aceternity UI](https://ui.aceternity.com) | browse the site, then `npx shadcn@latest view @aceternity/<name>` | `npx shadcn@latest add @aceternity/<name>` | Hero and background effects. Free set only; All-Access is paid |
| [Kibo UI](https://www.kibo-ui.com) | browse the site, then `npx shadcn@latest view @kibo-ui/<name>` | `npx shadcn@latest add @kibo-ui/<name>` | Composites: kanban, gantt, calendar, code block. MIT |
| [ReUI](https://reui.io) | `npx shadcn@latest search @reui -q <term>` | `npx shadcn@latest add @reui/<name>` | ~1,800 items incl. data grids and dashboard blocks. MIT |
| [Animate UI](https://animate-ui.com) | browse the site, then `npx shadcn@latest view @animate-ui/<name>` | `npx shadcn@latest add @animate-ui/<name>` | Motion-animated primitives |
| [beUI](https://beui.dev) | browse the site, or the list at `https://beui.dev/r/registry.json` | `npx shadcn@latest add @beui/<name>` | 160 Motion-animated components (bookshelf, before/after slider, timeline). MIT, pulled free 2026-11-25 (GEN-23006) |
| [affectUI](https://www.affectui.com) | list at `https://www.affectui.com/r/registry.json` | `npx shadcn@latest add @affectui/<name>` | 128 free zero-dependency components for AI product UI (chat, prompt input). Pro tier is paid; a Pro item returns 401. Pulled free 2026-11-26 (GEN-23006) |
| [BoardUI](https://www.boardui.com) | list at `https://www.boardui.com/r/registry.json` | `npx shadcn@latest add https://www.boardui.com/r/<name>.json` (no `@boardui` namespace yet) | 90 free dashboard components and blocks (modal, tables, charts). Pro tier is paid. Pulled free 2026-11-26 (GEN-23006) |
| [Bencho](https://bencho.dev) | list at `https://bencho.dev/r/registry.json` | `npx shadcn@latest add https://bencho.dev/r/<name>.json` (no `@bencho` namespace yet) | 43 interactive micro-interaction blocks plus 30 UI sounds. MIT ([repo](https://github.com/cabralorenzo/bencho)); Pro blocks are paid. Pulled free 2026-11-26 (GEN-23006) |

- **Browse for looks on [21st.dev](https://21st.dev)**, then install from a free library above.
  Its own pulls are not free (see bottom), but many of its components are the Magic UI or
  Aceternity originals under the same name.
- **Optional MCP:** `npx shadcn@latest mcp init --client claude` wires the official free shadcn
  MCP into a project. The CLI above does the same job with nothing to set up, so use it first.

## 2. Plain HTML / CSS / vanilla JS (web Flight Deck, decks)

| Tool | Grab | License |
|---|---|---|
| [Uiverse.io](https://uiverse.io) | Copy any element as plain HTML + CSS from the site, no login | MIT |
| [Open Props](https://open-props.style) | `<link rel="stylesheet" href="https://unpkg.com/open-props">` (design tokens as CSS variables) | MIT |
| [Pico CSS](https://picocss.com) | `https://cdn.jsdelivr.net/npm/@picocss/pico@2/css/pico.min.css` (classless base styles) | MIT |
| [Animate.css](https://animate.style) | `https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css` | Hippocratic 2.1 (ethical-use clause) |
| [transitions.dev](https://transitions.dev) | Copy `transitions/<name>/index.html` from https://github.com/Jakubantalik/transitions.dev (47 recipes: accordion, card stack, checkbox, confetti) | Free to use and modify; no resale of the library itself |
| Any section-1 component | `npx shadcn@latest view @magicui/<name>` and port its CSS and keyframes | per library |

## 3. Jetpack Compose (native Flight Deck app)

| Tool | Grab | License |
|---|---|---|
| [Material 3 components](https://m3.material.io/components) | Already in the app via `androidx.compose.material3` | Apache 2.0 |
| [Material Icons Extended](https://developer.android.com/reference/kotlin/androidx/compose/material/icons/package-summary) | `implementation("androidx.compose.material:material-icons-extended")`, version from the Compose BOM | Apache 2.0 |
| [android/compose-samples](https://github.com/android/compose-samples) | `git clone https://github.com/android/compose-samples` | Apache 2.0 |
| [Now in Android](https://github.com/android/nowinandroid) | `git clone https://github.com/android/nowinandroid` (Google's reference app) | Apache 2.0 |

## 4. Icons, fonts, illustrations, SVG (any surface)

| Tool | Grab | License |
|---|---|---|
| [Lucide](https://lucide.dev) | `lucide-react` (CNM already uses it); raw SVG at `https://unpkg.com/lucide-static/icons/<name>.svg` | ISC |
| [Heroicons](https://heroicons.com) | Raw SVG from https://github.com/tailwindlabs/heroicons | MIT |
| [Tabler Icons](https://tabler.io/icons) | `https://cdn.jsdelivr.net/npm/@tabler/icons@latest/iconfont/tabler-icons.min.css` | MIT |
| [Phosphor](https://phosphoricons.com) | `<script type="module" src="https://unpkg.com/@phosphor-icons/webcomponents@2.1"></script>` | MIT |
| [Material Symbols](https://fonts.google.com/icons) | Google Fonts variable icon font | Apache 2.0 |
| [Google Fonts](https://fonts.google.com) / [Fontsource](https://fontsource.org) | CSS link, or `npm i @fontsource/<font>` to self-host | OFL, per font |
| [unDraw](https://undraw.co) | Download SVG, recolor in-file | Free; no resale, no AI training |
| [Hero Patterns](https://heropatterns.com) | Copy CSS background | CC BY 4.0 (attribution) |
| [svgo](https://github.com/svg/svgo) | `npx svgo in.svg -o out.svg` to shrink any SVG before shipping | MIT |

## Not free (checked 2026-09-27; do not route work here)

- **21st.dev component pulls** - its registry answers the shadcn CLI with `403 Authentication
  required`; a free account allows 2 pulls a day, unlimited is $72/yr. Browsing stays free.
- **shadcnblocks** - `search @shadcnblocks` lists 4,000+ blocks, but almost all return "not
  authorized" to `view`/`add` without a paid login; only a few samples (e.g. `hero1`,
  `feature1`) pull free. Try one if it fits; never pay for the rest.
- **Tailwind Plus** (formerly Tailwind UI) - paid.
- **Originkit** (originkit.dev) - browsing is free, but fetching any component's source needs an
  account API key. Checked 2026-11-26 (GEN-23006).
- **HorizonX** (horizonx.so) - shader backgrounds and mockups, $24 subscription. Checked 2026-11-26 (GEN-23006).

Spending on any of these is Nate's call, never a host's.
