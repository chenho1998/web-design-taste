---
name: web-design-taste
description: Use whenever building, redesigning or reviewing a web page, landing page, slide deck, dashboard, diagram or UI component, so the result looks designed instead of "AI-made". Distilled from 10 open-source design skills (Hallmark, Taste Skill, UI/UX Pro Max, Jakub Krehel's skills, Diagram Design, Archify, Frontend Slides, Scroll World, Google Stitch Skills, AI Website Cloner), plus Apple's design principles and Liquid Glass guidance. Rules only, no install steps or scripts.
---

# Web design taste

A single working rulebook. Where the source skills disagree, the stricter, calmer
rule wins (Hallmark + Taste Skill + Jakub), and UI/UX Pro Max supplies the
accessibility, forms, touch and performance standards.

## 0. Workflow (do this every time)

1. **Read the project first.** Existing fonts, tokens, framework, any DESIGN.md. A consistent house style is never a bug; reuse its tokens.
2. **Pick the mode.** Default rules below, or "Apple mode" (section 11) when the brief asks for an Apple-like, premium, calm or product-launch feel, or the product lives on Apple devices.
3. **Classify the job.** What is it (software, product, service, place, deck, diagram)? Who is the visitor, and what is the ONE action they should take? Pick a tone that is an extreme ("warm and handmade", "stark and technical"), never "clean and modern".
4. **Inventory what is real.** Real copy, real photos, real numbers. Anything missing becomes a visible placeholder slot, never an invented value.
5. **Write the copy before the layout.** Plan the page screen by screen.
6. **Write a short "Picks" block** before coding: palette (OKLCH), 1–2 fonts, radius, motion level, density.
7. **Build the hero / first slide / focal element first**, check it, then the rest.
8. **Check in a real browser** at 320, 390, 768, 1024, 1280×800, 1440, 1920. Check reduced motion, 200% zoom, dark mode separately.
9. **Self-critique 1–5** on Hierarchy, Execution, Specificity, Restraint, Variety. Revise anything under 3. Then run the slop checklist (section 10).

## 1. Colour

- All colours live in `:root` tokens. No literal hex or `font-family` outside the token block. Components use semantic tokens (`--color-text-secondary`), never primitives (`--blue-600`).
- Work in **OKLCH**. Build ramps (one neutral, one accent, only the status ramps used), never pick by eye.
- Paper L 92–98 with chroma 0.005–0.015 tinted toward the accent hue (dark paper L 12–18). Ink L 16–24. **Never pure #000 or #fff**, no zero-chroma greys.
- **One accent**, chroma 0.12–0.22, used as a signal: under ~5% of the viewport, on the one filled button, focus ring and links. The page stays 90–95% neutral; colour comes from photos and product.
- Status colours sit at least 15° of hue away from the accent. One colour = one meaning.
- Dark mode is not inverted light mode: lower accent chroma and re-measure contrast.
- Fix contrast by changing lightness, not hue. Gradients `in oklab`.
- Contrast: body 4.5:1 (aim 7:1), large text / icons / focus rings / field edges 3:1. Measure the rendered pair, never guess.
- **Banned:** purple→blue / purple→pink / cyan-on-dark gradients, gradient text, Tailwind default indigo `#6366f1`, violet/lavender, aurora / blurred orb glows, neon glow on dark.

## 2. Typography

- At most 2 families (display + text), optionally one outlier font for one job (wordmark or code). At most 3 weights, chosen as extremes.
- **Avoid as display face:** Inter, Roboto, Open Sans, Lato, Montserrat, Poppins, Space Grotesk, Plus Jakarta Sans, system UI. Good picks: Geist, Satoshi, Cabinet Grotesk, Outfit, Manrope, Archivo; serifs Fraunces, Instrument Serif, Cormorant, Source Serif 4. Mono only for code/data, never as a "dev costume".
- Body 16px minimum (iOS inputs exactly 16px), line-height 1.5–1.65 (unitless), measure 45–75ch (aim ~62ch). Nothing below 13px.
- Scale ratio ~1.25 from 16px. Starter: Display 36/1.1/600, Title 24/1.2/600, Heading 18/1.3/600, Body 16/1.5/400, Caption 13/1.4/400. Landing h1 ~72px at 1440 (38 at 390), h2 48/30.
- Display tracking −0.02 to −0.04em, line-height 1.0–1.15. Headings ≥24px get −0.01 to −0.02em. Body tracking 0.
- Hierarchy from size and tight tracking, not from bold everywhere. Light weights only at 28px+.
- `text-wrap: balance` on headings, `pretty` on paragraphs. `tabular-nums` for prices, timers, number columns.
- Sentence case everywhere. **No tracked caps / small-caps eyebrow labels above headings.** Italic only for quotes; never one italic or coloured "highlight" word in a heading.
- Curly quotes, real ellipsis. Load every weight you use (no faux bold).

## 3. Layout and spacing

- Spacing scale: 4, 8, 12, 16, 24, 32, 48, 64, 96, 128 (no raw lengths; max 3 optical nudges).
- Group with space first, background second, lines last. Gap between groups ≥ 2× gap within a group.
- Container ~1280–1440px, centred, 80px gutter desktop / 24px mobile. At 1920 gutters grow, columns don't.
- Section padding ~120px top / 72px bottom (96/48 mobile). Vary section gaps; one section ≈ one screen at 1440×900.
- Hero at 1280×800: headline (≤7 words), one sentence lede (≤12 words), 1–2 actions, all above the fold. Use `dvh/svh`, never `vh`. Not centred-everything.
- Surface ladder: whitespace → hairline → tinted well → card. A card has border OR shadow, never both. **No card inside a card, no three equal icon-tile cards**, no coloured side-stripe cards.
- Concentric radius: outer = inner + padding. One radius scale per page (sharp for fintech/dev tools, soft default, round for consumer).
- `overflow-x: clip` on html/body (not `hidden`, never `100vw`). Grid tracks `minmax(0,1fr)`. Flex text child `min-width:0`, icons `flex-shrink:0`.
- Breakpoints come from content; prefer container queries. Mobile: one column at 390, full-width buttons, 44px targets ≥8px apart.
- Z-index scale, e.g. 1/10/100/200/300/400/500/600.

## 4. Surfaces, icons, depth

- At most one shadow recipe. Subtle ring-style depth (light): `0 0 0 1px oklch(0 0 0/.06), 0 1px 2px -1px oklch(0 0 0/.06), 0 2px 4px 0 oklch(0 0 0/.04)`; dark: `0 0 0 1px oklch(1 0 0/.08)`. Keep `border:1px solid transparent` underneath for forced-colours mode.
- Images: `outline:1px solid oklch(0 0 0/.1); outline-offset:-1px`.
- One SVG icon set (Lucide / Heroicons), stroke matched to text weight (1.5px beside 400, 2px beside 500–600). Icons use `currentColor`. **Never emoji as icons.** Real brand logos, never redrawn.
- Hover styles behind `@media (hover:hover)`. Blur only for modal backdrops.

## 5. Motion

- Default to not animating. Animate only `transform`, `opacity` (plus `filter`, `clip-path`). Never `transition: all`.
- Durations: micro 120–150ms, tooltip 150ms, dropdown 250ms, modal/drawer 350–450ms. Exits 60–75% of the entrance.
- Ease-out for arrivals, linear only for progress/loops, spring with bounce 0 (CSS stand-in `cubic-bezier(0.2,0,0,1)`).
- Enter scale from 0.96–0.97 (popovers) or 0.98 (modals); press scale 0.96 over 150ms; `transform-origin` at the trigger.
- Stagger 30–50ms per row, ~500ms total. At most one reveal per page and content visible by default (no JS-gated hiding).
- **No** bounce, parallax on text, scroll-jacking, tilt, custom cursors, carousels, timed tabs, fade-in-on-scroll for every card, same hover lift on every card. Anything moving >5s gets a pause control.
- Every animation has a `prefers-reduced-motion` fallback (swap to opacity cross-fade or stillness).

## 6. Copy

- Swap test: if a line would work on a competitor's page, rewrite it. Section heads name what you'll see ("Three loaves a morning"), never "Features" / "Why us".
- h1 names the category + buyer/place in 2–8 words. First screen holds one hard, real fact.
- Buttons = verb + object, 1–5 words ("Book a table"). Never "Learn more", "Discover", "Explore", "OK". Same wording for the main action everywhere.
- ~60–80 words per screen, ~450 visible words per page, 6–9 sections. Paragraphs ≤2 short sentences, lists ≤4 items.
- **Banned words:** seamless, robust, empower, elevate, unlock, delve, tapestry, cutting-edge, leverage, world-class, bespoke, nestled, journey, ecosystem, landscape. **Banned frames:** "Not X. It's Y.", "Unlock the power of", "Say goodbye to", "Whether you're A or B", "Trusted by teams worldwide".
- No invented metrics, testimonials, logo walls, "Batch No. 047", "99.98% uptime", no John Doe / Acme, no stat strip of 3–4 numbers under the hero.
- Errors say how to fix it, beside the field, no "Oops" or "!". Empty states: what this is + one next action. Cut "successfully" and "please".

## 7. Controls, forms, accessibility

- One filled primary button per view; >3 secondary actions go in a menu. Buttons 44–52px tall on marketing pages, 32–40px in app UI with a 44px hit area.
- Every control has its states: default, hover, focus-visible, active, disabled, loading, error, selected. Disabled = opacity ~0.5 + `not-allowed` + native attribute.
- Visible focus ring at 3:1, never `outline:none` without a replacement, never hidden under sticky headers.
- Real labels (never placeholder-only), `autocomplete`, right input types, errors linked with `aria-describedby`, focus the first error, never block paste.
- Native elements first. `role="status"` for toasts. Dialogs return focus to the trigger.
- Never `maximum-scale=1`. Reflow at 320px, survive 200% zoom. Colour is never the only signal.
- Performance: WebP/AVIF + srcset, explicit width/height, `font-display: swap`, lazy-load below the fold, skeletons for waits over 1s.

## 8. Special formats

**Slide decks** (Frontend Slides): fixed 16:9 stage authored at 1920×1080 and scaled to fit. Ask density first: speaker-led (1 idea, 1–3 bullets) or reading-first (4–8 bullets / 4–6 cards). Overflow means split the slide, never shrink text. Show 3 real first-slide previews (one safe, one bold, one wildcard) instead of asking abstract style questions. One orchestrated staggered entrance beats scattered effects. Match motion to mood: cinematic = 1–1.5s fades; corporate = 200–300ms; calm = slow fades, serif, whitespace.

**Diagrams** (Diagram Design + Archify): first ask whether a paragraph or 3-column table would do. Budget ≤9 nodes, ≤12 arrows, ≤2 accent elements; split into overview + detail beyond that. "The highest-quality move is usually deletion." Orthogonal elbow connectors only, no diagonals or overlapping strokes, labels ≤14 chars on an opaque mask. Fixed colour per category (frontend, backend, database…). Legend as a strip at the bottom. No shadows, radius ≤6–10px. The static frame must carry every fact; nothing only on hover. Pick from types: architecture, flowchart, sequence, state machine, ER, timeline, swimlane, quadrant, tree, layer stack, Sankey, Gantt, user journey, etc.

**Scroll-story landing pages** (Scroll World): one consistent art style reused byte-for-byte across scenes; seams between clips must be frame-identical; camera velocity never reverses at a seam; expressive motion inside clips, restraint in the scroll mapping; copy = 2–4 word eyebrow, 3–6 word title, one plain sentence. Reduced motion shows stills only. Costs money (video generation) and needs approval first.

**Design system handoff** (Google Stitch): keep a DESIGN.md as the source of truth: atmosphere, each colour as name + hex + role, typography, component styles, layout. Improve vague prompts with proper UI terms ("navigation bar with logo and menu items", not "menu at the top").

**Learning from other sites** (AI Website Cloner / explain-interface): study a site's structure and write the recipe in words. Only clone sites you own or have permission to reproduce; fonts, logos, images and copy belong to their owners.

## 9. Dashboards and app UI

- Sans + mono only; tabular numbers; density spacing 8–32px.
- Software shows its own real UI doing its real job, never a generic fake dashboard built from divs.
- Charts: legends, tooltips, accessible colours, never colour alone. Every number shows where it came from.

## 10. Final slop checklist (fail if any is true)

- [ ] Purple/blue/cyan gradient, gradient text, glow orbs, indigo default
- [ ] Eyebrow label or tracked caps above a heading
- [ ] Hero + 3 equal feature cards + CTA + 4-column footer template
- [ ] Emoji icons, drawn browser/device frames, middle-dot meta strings, `Learn more →`
- [ ] Invented stats, testimonials, logos, names, success messages
- [ ] Inter/Poppins/Roboto display face, more than 2 families, pure #000/#fff
- [ ] Card in card, border + shadow together, every card hovers the same
- [ ] `transition: all`, bounce, parallax text, fade-in on every section, no reduced-motion fallback
- [ ] Buzzwords or "Not X, it's Y" copy; buttons that don't start with a verb
- [ ] Horizontal scroll at 320px, focus ring missing, contrast under 4.5:1
- [ ] Page ends on a bare email sign-up

## 11. Apple design concepts ("Apple mode")

From Apple's Human Interface Guidelines (design principles reintroduced June 2026) and its Liquid Glass design system, translated for the web. Use the ideas, never Apple's logo, product names, icons or page copy, and never make a page that could pass as Apple's.

**The eight principles, as checks**
- **Purpose:** name the one thing this page is for. Cut features and sections that don't serve it.
- **Agency:** get people straight to the task or content. Any guided flow can be skipped. Every action can be undone or backed out of.
- **Responsibility:** say plainly what the product does with people's data before asking for it. Ask only for what's needed.
- **Familiarity:** use patterns people already know (standard nav, standard icons for standard actions). Once a control looks or behaves a certain way, it does so everywhere.
- **Flexibility:** works with touch, mouse, keyboard and screen readers; keeps controls in the same place as the layout changes size.
- **Simplicity:** simplicity is not minimalism. Keep what's important close and let the rest fall away. Every element earns its place; labels use exactly the words needed.
- **Craft:** smooth motion, precise wording, polished details at every size. Prototype, test, throw away what doesn't work.
- **Delight:** decide the one feeling the page should give (calm, energy, thrill) and let it shape everything. Delight is not decoration: it never gets in the way of the task.

**Hierarchy, harmony, consistency**
- Show hierarchy with layout, grouping and size, not with extra backgrounds, borders or colour. Strip decoration from bars and toolbars.
- Content is the hero. Controls sit in a light layer that floats above content without taking focus.
- Group toolbar items by function and how often they're used; move rarely used actions into a menu; keep the primary action (Done, Buy, Save) separate and the only tinted one.
- Don't put an icon and a text label side by side in a way that reads as one button.
- Same anatomy for a component everywhere: a menu always has the same parts (selection mark, icon, label, accessory) on phone and desktop.
- Same icon for the same action everywhere; when no icon is instantly clear, use a text label.

**Shapes**
- Only three corner types: fixed radius, capsule (radius = half the height), concentric (inner radius = outer radius − padding).
- Nested shapes are always concentric; no corners that look pinched or flared.
- Capsules for touch and standout actions; on dense desktop layouts keep small controls as rounded rectangles.

**Glass on the web** (use sparingly)
- Glass is for the floating control layer only (nav bar, tab bar, toolbar, popover), never for content cards or whole sections.
- Recipe: translucent tinted background (e.g. `oklch(98% 0.005 h / 0.6)`), `backdrop-filter: blur(20px) saturate(1.6)`, a 1px inner highlight border, the concentric radius.
- Over busy imagery, add a dim layer behind modal glass; for a sheet pulled up for focused work, make the glass more opaque.
- Fallbacks are required: `@media (prefers-reduced-transparency: reduce)` and browsers without `backdrop-filter` get a solid surface. Text on glass still meets 4.5:1 against the worst background behind it.
- Use colour in controls sparingly so content colour shows through; tint only the primary action.
- Edge fade where floating bars overlap scrolling content is functional, not decorative: one subtle fade per bar, never darkening content.

**Type, colour and motion in Apple mode**
- The system font stack (`system-ui, -apple-system, "SF Pro Text", "Segoe UI", sans-serif`) is allowed here on purpose, as the one deliberate exception to the "no system font" ban: it shows Apple's own font on Apple devices. Never download or self-host Apple's fonts; their licence covers Apple platforms only.
- Bolder, left-aligned type for alerts, onboarding and headings; big, confident product headlines with tight tracking; generous whitespace.
- Respect the user's text-size setting: sizes in `rem`, layouts that survive 200% text.
- Colours tuned for light, dark and increased-contrast (`prefers-contrast: more`), not inverted.
- Motion is physical and calm: springs with no bounce, sheets and menus grow from the control that opened them, transitions keep the person's place.
- Touch targets at least 44×44px.

**Apple mode checklist**
- [ ] Can you say the page's one purpose in a sentence?
- [ ] Is content the hero, with controls in a light floating layer?
- [ ] Is glass only on floating controls, with a solid fallback?
- [ ] Are all nested corners concentric?
- [ ] Is the primary action the only tinted control?
- [ ] Does the same icon mean the same thing everywhere?
- [ ] Can every action be undone and every flow skipped?

## Sources

The ten repositories, from the post by @iskunzhenbai (15 Dec 2026):
tt-a1i/archify · Nutlope/hallmark · zarazhangrui/frontend-slides · nextlevelbuilder/ui-ux-pro-max-skill · oso95/scroll-world · cathrynlavery/diagram-design · Leonxlnx/taste-skill · google-labs-code/stitch-skills · jakubkrehel/skills · JCodesMore/ai-website-cloner-template

Apple design: Human Interface Guidelines, Design principles (developer.apple.com/design/human-interface-guidelines/design-principles); Liquid Glass technology overview; WWDC25 session 356, "Get to know the new design system".
