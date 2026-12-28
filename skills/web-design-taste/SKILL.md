---
name: web-design-taste
description: Read before you build, restyle or critique any web page, landing page, slide deck, dashboard, diagram or UI component, so the output looks deliberately designed rather than machine-made. An original rulebook written after studying ten open-source design skills and Apple's published design guidance (see CREDITS.md). Rules only; no scripts, no install steps.
---

# Web design taste

One rulebook for everything visual. When two ideas pull in different directions,
pick the quieter, stricter one. Accessibility, form and touch standards are not
optional extras; they are part of the design.

## 0. Process for every job

1. **Look before you touch.** Find the fonts, colour variables, framework and any design notes the project already has. A house style that is used consistently is a feature: keep it and build on its variables.
2. **Choose a mode.** Use the base rules below, or switch to "Apple mode" (section 11) if the brief wants something that feels calm, premium, launch-day or native to Apple hardware.
3. **Name the job.** What is being sold or shown, who arrives at the page, and what single thing should they do next? Describe the mood with a strong pair of words ("dusty and analogue", "cold and exact"). Bland pairs like "clean and modern" don't count.
4. **List the real material.** Actual text, photos and figures. Where something is missing, leave an obvious labelled gap. Never fill it with made-up content.
5. **Words come before boxes.** Draft the copy, then sketch the page one screen at a time.
6. **Write down your choices** in a few lines before any code: colours in OKLCH, one or two typefaces, corner radius, how much motion, how dense.
7. **Start with the focal point** (hero, opening slide, central shape), get it right, then build outward.
8. **Look at it in a browser** at phone, tablet, laptop and wide-desktop sizes (for example 320, 390, 768, 1024, 1280, 1440 and 1920 px). Also try reduced motion, 200% zoom and dark mode on their own.
9. **Grade yourself** from 1 to 5 on hierarchy, finish, specificity, restraint and variety. Anything below 3 gets reworked. Finish with the checklist in section 10.

## 1. Colour

- Define every colour once, as a custom property in `:root`. Components reach for role names such as `--text-muted`, not raw scale steps such as `--green-700`. No loose hex values or font stacks elsewhere.
- Build colour in **OKLCH** as stepped scales: one neutral, one accent, and only the status colours you actually need.
- The page background is a very light tint, lightness roughly 0.93 to 0.98, with a whisper of the accent hue (chroma around 0.01). In dark mode it sits near 0.12 to 0.18. Body text sits around 0.18 to 0.24. Avoid pure black, pure white and dead-grey neutrals with zero chroma.
- **A single accent colour**, moderately saturated, reserved for signals: the main button, focus outlines, links. It should cover only a sliver of the screen. Everything else stays neutral and lets photos and the product supply colour.
- Keep success, warning and error colours well away from the accent on the colour wheel, and give each colour exactly one job.
- Dark mode is its own palette, not a flipped light mode. Calm the accent down and check contrast again.
- When contrast fails, adjust lightness rather than swapping hue. Blend gradients in OKLab.
- Minimum contrast: 4.5:1 for body text (7:1 is better) and 3:1 for large text, icons, focus outlines and input borders. Test the colours as they render.
- **Never:** violet-to-blue, violet-to-pink or neon-cyan-on-black gradients; text filled with a gradient; the stock Tailwind indigo; lavender themes; soft blurry colour blobs; glowing edges on dark backgrounds.

## 2. Typography

- Two typefaces at most, one for headings and one for reading, plus an optional third for a single narrow use such as a logo or code. Three weights at most, spaced far apart.
- **Overused for headlines:** Inter, Roboto, Open Sans, Lato, Montserrat, Poppins, Space Grotesk and Plus Jakarta Sans, and the plain system font. Fresher sans options include Geist, Satoshi, Manrope, Outfit, Archivo and Cabinet Grotesk; serif options include Fraunces, Source Serif 4, Instrument Serif and Cormorant. Use monospace for code and figures only, never as decoration.
- Reading text is 16 px or larger (form inputs on iPhone must be exactly 16 px to stop zooming), with a unitless line height between 1.5 and 1.65 and lines of about 45 to 75 characters. Nothing on the page goes under 13 px.
- Step sizes up by about a quarter each time from a 16 px base. A sensible ladder: 13 caption, 16 body, 18 small heading, 24 heading, 36 display. A landing-page headline lands near 72 px on a wide screen and near 38 px on a phone.
- Large headlines get slightly negative letter spacing (about −0.02 to −0.04 em) and tight line height (1.0 to 1.15). Smaller headings take a touch less. Body text keeps normal spacing.
- Build hierarchy with size and spacing; heavy weight on everything flattens it. Thin weights only at large sizes.
- Use `text-wrap: balance` for headings and `text-wrap: pretty` for paragraphs. Use tabular figures wherever numbers line up or change.
- Use sentence case. **Skip the small spaced-out capital labels above headings.** Keep italics for quotations, and don't pick out one word in a headline with colour or italics.
- Use typographic quotes and a true ellipsis character. Load every weight that appears so the browser never fakes bold.

## 3. Layout and spacing

- Space comes from one fixed scale that roughly doubles: 4, 8, 12, 16, 24, 32, 48, 64, 96, 128. Allow yourself at most three small hand-tuned exceptions.
- Group things with whitespace first, a background tint second and divider lines last. The space between groups is at least twice the space inside a group.
- Content width tops out somewhere between 1280 and 1440 px, centred, with wide side margins on desktop and about 24 px on phones. Extra-wide screens get wider margins, not more columns.
- Give sections generous, slightly uneven padding (more above than below) and let each section fill roughly one laptop screen.
- The opening screen on a laptop shows a short headline of seven words or fewer, a single supporting sentence, and one or two actions, all without scrolling. Size it with `svh` or `dvh` rather than `vh`, and don't centre every element.
- Escalate surfaces slowly: plain space, then a hairline, then a tinted panel, then a card. A card gets a border or a shadow, not both. **Never nest cards, never line up three identical icon cards**, and never add a coloured stripe down a card's edge.
- Rounded shapes inside rounded shapes are concentric: the outer radius equals the inner radius plus the gap between them. One family of radii per page, sharper for finance and developer tools, softer for consumer products.
- Clip horizontal overflow on the root with `overflow-x: clip` (not `hidden`), and never size anything to `100vw`. Use `minmax(0, 1fr)` grid tracks, `min-width: 0` on text inside flex rows and `flex-shrink: 0` on icons.
- Let the content decide breakpoints, and reach for container queries first. On phones: single column, full-width buttons, tap targets at least 44 px with 8 px between them.
- Keep stacking order on a short named scale (base, raised, dropdown, sticky, overlay, modal, toast) instead of random numbers.

## 4. Surfaces, icons, depth

- One shadow style for the whole page. A good default is a faint one-pixel ring plus a very soft, short drop shadow underneath, both at low opacity; in dark mode, swap it for a faint light ring. Leave a transparent one-pixel border in place so Windows high-contrast mode still draws an edge.
- Give photos a barely visible inset outline so pale images don't melt into the page.
- Use one SVG icon family (Lucide or Heroicons work well), with stroke width matched to the weight of nearby text, coloured with `currentColor`. **Emoji are not icons.** Brand logos are the real files, never traced or redrawn.
- Wrap hover effects in `@media (hover: hover)`. Save blur for the backdrop behind a modal.

## 5. Motion

- Start from no animation and add only what earns it. Animate transform and opacity (filter and clip-path when needed). `transition: all` is off limits.
- Timing: tiny feedback about 120 to 150 ms, menus around 250 ms, sheets and dialogs 350 to 450 ms. Leaving should be quicker than arriving, about two thirds of the time.
- Ease out when things arrive, run linearly only for progress bars and loops, and use springs with zero bounce (in CSS, a steep ease-out curve stands in).
- Popovers and dialogs grow in from just under full size (about 96 to 98%) and expand from the control that opened them. A pressed button dips to about 96% for a moment.
- When rows appear in sequence, offset each by a few tens of milliseconds and keep the whole run under about half a second. Allow at most one reveal effect per page, and keep content visible even if scripts fail.
- **Avoid:** bounce, parallax on text, hijacked scrolling, 3D tilt, custom cursors, auto-rotating carousels or tabs, fading in every card on scroll, the same lift on every hovered card. Anything that keeps moving past five seconds needs a pause button.
- Every animation has a `prefers-reduced-motion` version, usually a plain cross-fade or no movement at all.

## 6. Copy

- Rival test: if a sentence could sit unchanged on a competitor's site, it isn't specific enough. Section titles describe what's in the section ("Fresh pastry before 7 am"), not generic labels like "Features" or "Why choose us".
- The main headline says what this is and who or where it's for, in two to eight words. The first screen carries at least one concrete, true detail.
- Button labels are a verb plus a thing, one to five words ("Reserve a seat"). Not "Learn more", "Discover", "Explore" or "OK". The main action uses the same label everywhere it appears.
- Keep text lean: roughly 60 to 80 words per screen, around 450 visible words and six to nine sections per page, paragraphs of one or two short sentences, lists of four items or fewer.
- **Words to drop:** seamless, robust, empower, elevate, unlock, delve, tapestry, cutting-edge, leverage, world-class, bespoke, nestled, journey, ecosystem, landscape. **Sentence shapes to drop:** the "it isn't this, it's that" reversal, "unleash the power of", "bid farewell to", "whether you're one kind of person or another", vague claims of worldwide trust.
- Never invent numbers, quotes, customer logos, uptime figures or fake batch numbers. No placeholder people or companies, and no row of three or four big stats under the headline.
- Error messages sit next to the field and say how to fix the problem, without "Oops" or exclamation marks. Empty states say what belongs here and offer one next step. Cut filler such as "successfully" and "please".

## 7. Controls, forms, accessibility

- Each view has one solid primary button. If there are more than three secondary actions, tuck them into a menu. Buttons run 44 to 52 px tall on marketing pages and 32 to 40 px inside apps, with the tap area padded out to 44 px.
- Design every state a control can be in: resting, hovered, keyboard-focused, pressed, disabled, busy, invalid and selected. Disabled controls are dimmed to about half, show a not-allowed cursor and use the real `disabled` attribute.
- Keyboard focus is always visible at 3:1 contrast. Never remove the outline without a replacement, and make sure sticky headers don't cover it.
- Every field has a real label (placeholder text is not a label), the right input type and `autocomplete` value, and errors linked through `aria-describedby`. Move focus to the first error, and never block pasting.
- Prefer native HTML elements. Toasts use `role="status"`. Closing a dialog puts focus back on the control that opened it.
- Never stop people zooming (`maximum-scale=1` is out). The layout reflows at 320 px wide and holds up at 200% zoom. Colour alone never carries meaning.
- Speed: modern image formats with `srcset`, width and height on every image, `font-display: swap`, lazy loading below the fold, skeleton screens for anything slower than a second.

## 8. Special formats

**Slide decks:** design on a fixed 16:9 canvas at 1920 by 1080 and scale the whole canvas to the screen. First ask whether the deck will be presented (one idea and up to three bullets per slide) or read alone (more text, four to eight bullets or a few cards). If a slide overflows, split it; never shrink the text. Rather than asking abstract style questions, show three real opening slides: a safe one, a bold one and an unexpected one. A single well-timed entrance sequence beats effects scattered everywhere. Match pace to mood: slow fades for cinematic decks, quick 200 to 300 ms moves for business decks, serif type and space for calm ones.

**Diagrams:** before drawing, ask whether a short paragraph or a small table would explain it better. Keep to about nine boxes, a dozen arrows and two highlighted elements; past that, make an overview diagram plus detail diagrams. Removing things is usually the biggest improvement. Arrows bend at right angles, never run diagonally or cross on top of each other, and carry short labels (about 14 characters) on a solid backing. Give each category its own fixed colour and put the legend in a strip along the bottom. No drop shadows, small corner radii. Everything important must be readable in a still image; nothing may hide behind hover. Common forms: system architecture, flowchart, sequence, state machine, entity relationship, timeline, swimlane, two-by-two, tree, layered stack, Sankey, Gantt, customer journey.

**Scroll-driven story pages:** keep one art style across every scene, make the cut between clips seamless, and never let the camera reverse direction at a cut. Put the drama inside each clip and keep the scroll-to-progress mapping plain. Text per scene: a tiny label, a short title and one sentence. Reduced motion shows still frames. Generated video costs money, so get approval before using it.

**Design-system handoff:** keep a single DESIGN.md as the reference: overall mood, every colour with a name, value and job, type choices, component styles and layout rules. When writing prompts for design tools, use proper interface vocabulary ("top bar with brand mark and primary links") rather than loose phrasing ("a menu up top").

**Learning from existing sites:** study how a site is put together and describe the recipe in your own words. Rebuild a site only if you own it or have permission. Its typefaces, logos, photos and text belong to whoever made them.

## 9. Dashboards and app UI

- One sans face plus monospace for numbers, tabular figures, and tighter spacing (8 to 32 px).
- Product shots show the real product doing its real work, never a pretend dashboard made of grey boxes.
- Charts get legends, tooltips and accessible colours, and never rely on colour alone. Every figure says where it came from.

## 10. Final checklist (any yes means it fails)

- [ ] Violet, blue or cyan gradients, gradient-filled text, glowing blobs or the stock indigo
- [ ] A small capitalised label sitting above a heading
- [ ] The stock template: hero, three matching feature cards, call to action, four-column footer
- [ ] Emoji used as icons, fake browser or phone frames, strings of dot-separated metadata, a "Learn more" arrow link
- [ ] Made-up statistics, quotes, logos, names or success messages
- [ ] An overused headline font, more than two typefaces, or pure black or white
- [ ] Cards inside cards, a border and a shadow on the same card, identical hover on every card
- [ ] `transition: all`, bounce, parallax text, fade-ins on every section, or no reduced-motion version
- [ ] Buzzwords, the "isn't this, it's that" reversal, or buttons that don't start with a verb
- [ ] Sideways scrolling at 320 px, a missing focus outline, or text under 4.5:1 contrast
- [ ] A page that ends on nothing but an email sign-up box

## 11. Apple-style design ("Apple mode")

Written in our own words after reading Apple's public Human Interface Guidelines and its material on the Liquid Glass design language, then adapted for websites. Borrow the thinking only. Don't use Apple's logo, product names, icons, imagery or wording, and don't build anything that could be mistaken for an Apple page. This repo is not affiliated with or endorsed by Apple.

**Eight questions to ask of the page**
- **Purpose:** can you say in one sentence what the page is for? Remove anything that doesn't help with that.
- **Agency:** do people reach what they came for quickly? Can they skip any walkthrough and back out of or reverse any action?
- **Responsibility:** before you ask for personal data, have you said plainly what happens to it? Are you asking only for what you need?
- **Familiarity:** do navigation, icons and controls behave the way people expect from elsewhere, and does each control behave the same every time it appears?
- **Flexibility:** does it work by touch, mouse, keyboard and screen reader, and do controls stay put as the window changes size?
- **Simplicity:** fewer things is not the goal; clarity is. Put what matters within easy reach and let the rest recede. Each element and each label should be as short as it can be while staying clear.
- **Craft:** does it look and move well at every size, with careful wording and finished details? Try things, test them, discard what fails.
- **Delight:** what one feeling should a visitor leave with (calm, excitement, focus)? Let that guide every choice, and never let charm slow down the task.

**Structure**
- Express importance through position, grouping and size before reaching for extra fills, borders or colour. Toolbars and bars stay plain.
- The content leads. Controls live on a thin layer that hovers over the content and doesn't compete with it.
- Arrange toolbar items by what they do and how often they're used. Send rare actions into a menu. The main action (Save, Buy, Done) stands apart and is the only coloured control.
- Avoid placing an icon and a separate text label so close that they read as a single button.
- A component keeps the same parts in the same order on every screen size, and a given action always uses the same icon. If no icon is obvious, use a word.

**Corners**
- Use only three kinds: a fixed radius, a pill (radius equal to half the height), or a radius derived from its container (container radius minus the padding).
- Any rounded shape inside another is concentric with it, so corners never look squeezed or splayed.
- Pills suit touch targets and stand-out actions. On compact desktop layouts, small controls stay as rounded rectangles.

**Frosted glass on the web** (sparingly)
- Glass belongs only to floating controls such as a top bar, tab bar, toolbar or popover. Content cards and page sections stay solid.
- A starting point: a lightly tinted, partly transparent background, a background blur of around 20 px with a small saturation boost, a faint light edge inside the border, and the concentric radius from above.
- Over busy photos, dim the content behind a modal glass panel. When a panel opens for focused work, make it more opaque.
- Always provide a solid fallback: for `@media (prefers-reduced-transparency: reduce)` and for browsers without `backdrop-filter`. Text on glass must still pass 4.5:1 against the busiest thing that can scroll behind it.
- Keep controls mostly colourless so the content's colours come through; only the main action is tinted.
- Where a floating bar overlaps scrolling content, one gentle fade at its edge helps legibility. Don't stack fades or darken the content.

**Type, colour and motion in this mode**
- Here the system font stack (`system-ui, -apple-system, "SF Pro Text", "Segoe UI", sans-serif`) is allowed, as the single intended exception to the rule against system fonts in section 2: Apple devices then show their built-in typeface. Never download, bundle or self-host Apple's fonts, because their licence limits them to Apple platforms.
- Headlines are large, confident and tightly spaced; alerts, onboarding and headings use heavier, left-aligned type; whitespace is generous.
- Honour the visitor's text-size setting: size type in `rem` and make sure layouts still work with text at 200%.
- Tune colours separately for light mode, dark mode and high contrast (`prefers-contrast: more`) rather than inverting.
- Motion feels physical and unhurried: springs without overshoot, panels and menus that grow from the control that opened them, transitions that keep the visitor oriented.
- Tap targets are at least 44 by 44 px.

**Apple-mode checklist**
- [ ] The page's purpose fits in one sentence.
- [ ] Content leads, with controls on a light floating layer.
- [ ] Glass appears only on floating controls and has a solid fallback.
- [ ] Every nested corner is concentric.
- [ ] Only the main action is tinted.
- [ ] Each icon means one thing everywhere.
- [ ] Every action can be reversed and every walkthrough skipped.

## Sources

Credits and licences for every source are in CREDITS.md at the repo root.
