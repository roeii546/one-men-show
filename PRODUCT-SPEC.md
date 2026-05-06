# PRODUCT-SPEC — Boba AI Command Center

Static demo (HTML + CSS only) of an AI agent management platform for the fictional company **Boba AI**. No JavaScript. Forms submit to Formspree.

---

## Vision

Boba AI is an enterprise platform that helps organizations deploy, monitor, and govern AI agents across departments. The dashboard is a single page where a team can: see system status at a glance, browse agents per department, watch token usage vs budget, submit human reviews on agents, and provision new agents.

---

## Layout

- Left: sticky **sidebar** (6 items, collapses to bottom tab on mobile)
- Top of content: **header** (brand + search + notification bell with badge + user avatar with Live dot)
- Below: long scrolling page with anchor sections

---

## Sidebar — 6 items

1. **Home** — `#home`
2. **Dashboard** — `#dashboard` (Bento Box of stats)
3. **Departments** — `#departments` — has a hover-dropdown with 4 sub-links to scroll directly to a specific department
4. **Budget** — `#budget`
5. **Human Review** — `#human-review`
6. **Create Agent** — `#create-agent`

---

## Sections in detail

### Header
- Brand text "Boba AI"
- Search input ("Search agents...")
- Notification bell icon + red dot badge (`position: absolute`)
- User avatar (Roi Razon) + green Live dot (`position: absolute`, blinking)

### 1. Home (#home)
- Welcome `<h1>` "Welcome to Boba AI"
- Intro `<p>` describing the platform (1 paragraph)
- 2-3 quick action buttons ("Browse agents", "Create agent")

### 2. Dashboard (#dashboard) — BENTO BOX
Each card has a `?` icon top-right with `data-tooltip` showing a one-line explanation on hover.

Cards:
- **Active Agents** — big number stat ("24")
- **Total Executions** — big number stat ("12.5k")
- **Performance Trends** — CSS-only bar chart (Jan-Aug, varying heights)
- **All Progress** — CSS `conic-gradient` gauge ring (89.05%)
- **Recent Activity** — list with avatars + timestamps
- **Processing...** — CSS spinner card

### 3. Departments (#departments)
Section title `<h2>` "Departments". Below, 4 stacked tables, each with own `<h3>` heading and clear separation.

Per department: Marketing / Sales / Customer Retention / Product Development.

Table columns:
- **Agent** — thumbnail + name (active agents have green pulsing Live dot)
- **Objective** — short text
- **Planned Steps** — short text or numbered list
- **Status** — colored badge with tooltip on hover (Working / Error / Completed / Planning / Awaiting Approval)
- **Tokens Spent** — number
- **Active toggle** — CSS Checkbox Hack toggle switch (Active/Paused)

Visuals:
- Zebra rows (`:nth-child(even)`)
- Hover row highlight
- Subtle box-shadow around table wrapper
- Custom webkit scrollbar (visible on horizontal scroll on mobile)

### 4. Budget (#budget)
Per department, a CSS-only bar chart showing token usage / monthly budget.
- Marketing dept exceeds budget — bar in red, with pulsing red dot animation
- Tooltips on bars showing exact percentages

### 5. Human Review (#human-review)
Form `<form>` action="https://formspree.io/f/PLACEHOLDER" method="POST":
- **Agent name** (text)
- **Reporter email** (email) — for reply notifications
- **Category** (radio group): Output / Process / Cost / Security / Other
- **Type** (radio group): One-time incident / Ongoing trend
- **Sentiment** (radio group): Positive / Negative
- **Description** (textarea)
- **Emergency stop** (checkbox styled as red button)
- **Submit** button
- Validation visuals: `:valid` green border, `:invalid` red border, `:focus` blue ring, `:placeholder-shown` muted text
- Footer link with `text-decoration: underline` to "Privacy policy"

### 6. Create Agent (#create-agent)
Form `<form>` action="https://formspree.io/f/PLACEHOLDER" method="POST":
- **Name** (text)
- **Model** (select): GPT-4o / Claude 3 Opus / Gemini Pro
- **Reports To** (select): CTO Roi Razon (Human) / Boba (CTO Agent) / Department Manager
- **Department** (checkbox group): Marketing / Sales / Customer Retention / Product Development
- **Token Budget** (`<input type="range">` slider + `<input type="number">` for manual entry)
- **Notification email** (email)
- **Submit** button
- Same validation visuals as Human Review

---

## Visual Identity (already in `style.css` `:root`)

- Surfaces: `#0a0d14` (base), `#13171f` (card), `#1a1f2b` (elevated), `#1f242e` (border)
- Text: `#e8eaed` (primary), `#8b92a3` (secondary), `#5a6172` (muted)
- Accents: `#8b5cf6` (purple) / `#3b82f6` (blue)
- Status: `#22c55e` (live) / `#ef4444` (error) / `#f59e0b` (warning)
- Font: Inter (Google Fonts), weights 400/500/600/700
- Radii: 6 / 10 / 14px
- Shadow: `0 4px 12px rgba(0, 0, 0, 0.35)`

---

## Requirement → Implementation Map (Grading Checklist for 100)

### 1. Setup
- [x] `index.html` + `style.css` separate (no inline/internal)
- [x] Reset CSS with `box-sizing: border-box`
- [x] Meta viewport
- [ ] Semantic HTML: `<header>`, `<aside>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<ul>`, `<table>`, `<form>`, headings hierarchy

### 2. Layout
- [ ] CSS Grid for outer layout (sidebar + content)
- [ ] CSS Grid for Dashboard Bento Box
- [ ] `place-items` used (e.g., centering content within cards)
- [ ] Sidebar `position: sticky`
- [ ] Notification badge & Live dot use `position: absolute`
- [ ] Flexbox in each card with `flex-grow` / `flex-shrink` / `flex-basis`
- [ ] `rem` for typography
- [ ] `vw` / `vh` / `%` for flexible elements (sidebar height, container widths)

### 3. Data Tables
- [ ] Tracking table with execution log columns
- [ ] `:nth-child(even)` zebra rows
- [ ] `:hover` row highlight
- [ ] CSS Combinators: `>` (direct child) on `tbody > tr`, descendant on `.table img`
- [ ] Agent thumbnails in cells
- [ ] Box shadow on table wrapper

### 4. Interaction without JS
- [ ] Tooltips on `?` icons + status badges using `::before` / `::after` with `content: attr(data-tooltip)` + `position: absolute`
- [ ] Toggle Switch on agent rows using `input[type="checkbox"]:checked + label` (CSS Checkbox Hack)
- [ ] Custom scrollbar via `::-webkit-scrollbar`, `::-webkit-scrollbar-thumb`, `::-webkit-scrollbar-track`

### 5. Forms (across both Human Review + Create Agent)
- [ ] `<input type="text">`
- [ ] `<input type="email">`
- [ ] `<input type="number">`
- [ ] `<select>` with `<option>`
- [ ] `<input type="checkbox">`
- [ ] `<input type="radio">` (multiple groups)
- [ ] `action="https://formspree.io/f/..." method="POST"`
- [ ] `:valid` → green border
- [ ] `:invalid` → red border
- [ ] `:focus` → blue ring
- [ ] `:placeholder-shown` → muted text
- [ ] `text-decoration: underline` on Privacy policy / footer links

### 6. Animations
- [ ] Green blinking dot (Live Status) using `@keyframes` opacity + `box-shadow` pulse
- [ ] Red blinking dot for budget overflow (variant of above)
- [ ] Hover transitions on buttons (color, background)
- [ ] `transform: translateY(-2px)` on hover for cards/buttons
- [ ] CSS-only spinner using `@keyframes` rotate

### 7. Responsive
- [ ] Desktop (>=1024px): full grid layout
- [ ] Tablet (768-1023px): reduce Bento columns, sidebar narrows
- [ ] Mobile (<768px): single column stack; sidebar becomes fixed bottom tab nav; tables get `overflow-x: auto`

### Style guidelines
- [ ] Google Font Inter, weights 400/500/600/700
- [ ] Clear hierarchy (h1 large, h2/h3 smaller, body normal)
- [ ] Modern dark palette with neon accents
- [ ] No `!important` (or only documented exceptions)
- [ ] CSS inheritance demonstrated (font-family on body cascades, color cascades)

---

## Image strategy

- Avatars: pravatar.cc with seed names (`https://i.pravatar.cc/80?u=alex-chen`)
- Icons: inline SVG (paste from Heroicons / Lucide) or Unicode symbols
- AI-generated images: can be swapped in later if user generates them

## Sample data

- 3 LLM models: GPT-4o, Claude 3 Opus, Gemini Pro
- 4 departments: Marketing, Sales, Customer Retention, Product Development
- ~5-7 sample agents per department: Alex Chen, Joera Mason, Maya Patel, Daniel Kim, Sara Levy, Tom Wright, Yael Cohen
- Statuses: Working / Error / Completed / Planning / Awaiting Approval
