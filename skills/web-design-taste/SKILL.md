---
name: web-design-taste
description: Chen's design rulebook. Read it before making, restyling or reviewing anything people will look at on a screen (websites, landing pages, app screens, dashboards, slide decks, diagrams, components) so it comes out looking intentional and human-made instead of generic. Includes an optional Apple-style mode. Rules and checklists only.
---

# Web design taste

My rules for anything that ends up on a screen. They exist for one reason: most
generated pages look the same, and I want mine to look like someone made a
decision on every line.

Three beliefs sit under everything here:

- **Restraint reads as confidence.** When unsure, take something away.
- **Real beats pretty.** True content in a plain layout wins over invented content in a fancy one.
- **Everyone has to be able to use it.** Contrast, focus, keyboard and zoom are design, not cleanup.

The file is in the order I use it: plan, set foundations, build, write, then check.

---

## Part 1: Plan before pixels

**1.1 Respect what's already there.** If the project has fonts, colour variables, a component library or a design notes file, use them. Consistency inside a product matters more than my taste.

**1.2 Write a one-line brief.** Fill in: *This is a [thing] for [person], and the one thing they should do is [action].* If I can't fill it in, I'm not ready to design.

**1.3 Pick a feeling with an edge.** Two words that would rule things out: "sun-bleached and slow", "sharp and clinical", "loud and handmade". "Modern and clean" rules nothing out, so it doesn't count.

**1.4 Decide the mode.** Default mode is everything in this file. Apple-style mode (Part 7) replaces some defaults when the brief is calm, premium, product-launch, or made for Apple devices.

**1.5 Gather the truth.** Collect the real words, images, prices, dates and numbers. Anything missing gets a clearly marked empty slot. I never make up a stat, a quote, a client logo or a person.

**1.6 Words first.** Write the copy, then plan the page one viewport at a time, then design.

**1.7 Note my picks.** Before coding, write five lines: palette, typefaces, corner style, motion level, density. It keeps me honest later.

**1.8 Nail one thing first.** Build the first viewport (or first slide, or the central node) to a finished standard before touching the rest.

---

## Part 2: Foundations

### Colour

- **Tokens only.** Every colour is a CSS custom property declared once in `:root`. Components use purpose names (`--surface`, `--text-quiet`, `--action`), never raw shades. No stray hex codes in components.
- **OKLCH, in scales.** One neutral scale, one accent scale, and status colours only if the page actually shows status.
- **Warm the neutrals slightly.** Background around 93 to 98% lightness with a faint lean toward the accent hue; text around 18 to 24% lightness. Pure `#000` and `#fff` look harsh and cheap. Dark mode background sits around 12 to 18%.
- **One accent, used like a highlighter.** It marks the main button, links and focus rings, and covers a small fraction of the screen. Photography and the product carry the rest of the colour.
- **One meaning per colour.** Success, warning and error sit far from the accent hue so nobody mistakes a warning for a button.
- **Dark mode gets its own tuning.** Lower the accent's saturation and recheck every contrast pair rather than inverting.
- **Fix contrast with lightness,** not by switching hue. Interpolate gradients in OKLab so they don't go muddy.
- **Contrast floors:** 4.5:1 for normal text (I aim for 7:1), 3:1 for headings, icons, input outlines and the focus indicator. Measure, don't eyeball.
- **Off the table:** purple-to-blue or purple-to-pink gradients, cyan on near-black, gradient-filled text, default Tailwind indigo, lavender everything, blurred glowing orbs, neon outlines.

### Type

- **Two families maximum:** one for display, one for reading. A third is allowed only for a single narrow job (a wordmark, code samples). Three weights maximum, far apart (for example 400, 600, 800).
- **Fonts I avoid for headlines** because they signal "default": Poppins, Inter, Montserrat, Roboto, Plus Jakarta Sans, Lato, Space Grotesk, Open Sans, and the bare system font (except in Apple-style mode). **Fonts I like:** Geist, Satoshi, Manrope, Outfit, Archivo, Cabinet Grotesk; serifs Fraunces, Source Serif 4, Instrument Serif, Cormorant. Monospace only where the content is code or data.
- **Reading comfort:** body at least 16 px, line height 1.5 to 1.65 written without units, lines 45 to 75 characters long. Nothing smaller than 13 px. Form fields exactly 16 px so iPhones don't zoom in.
- **A modest scale.** Multiply by about 1.25 from 16 px. My default set: 13, 16, 18, 24, 36. Big marketing headlines go to roughly 72 px on desktop and 38 px on a phone.
- **Tight big type.** Large headings get negative tracking (about −0.02 em to −0.04 em) and line height 1.0 to 1.15. Body text is left at normal tracking.
- **Hierarchy through size and space,** not by bolding everything. Light weights only at large sizes.
- **Polish:** `text-wrap: balance` on headings, `text-wrap: pretty` on paragraphs, tabular numerals in prices, tables and timers, real curly quotes and a real ellipsis, and every weight actually loaded.
- **Habits I don't use:** title case, small letter-spaced capital labels above headings, a single word in a headline singled out by colour or italics. Italics are for quotations.

### Space and layout

- **One spacing scale:** 4, 8, 12, 16, 24, 32, 48, 64, 96, 128. I allow myself three off-scale tweaks per page, no more.
- **Grouping order:** separate with space first, a tinted background second, a line last. Space between groups should be at least twice the space inside one.
- **Width:** content caps at 1280 to 1440 px and is centred. Margins about 24 px on phones and much wider on desktop. Very wide screens get more margin, never more columns.
- **Rhythm:** sections roughly one laptop screen tall, with more padding on top than bottom, and not every section the same height.
- **The first viewport** on a 1280 × 800 screen holds a headline no longer than seven words, one supporting sentence and one or two actions. Use `svh` or `dvh` units, not `vh`. Left-aligned or asymmetric beats centring everything.
- **Surfaces escalate slowly:** empty space, then a thin line, then a tinted area, then a card. Cards take a border or a shadow, never both. No cards inside cards, no row of three identical icon cards, no coloured bar down one edge.
- **Corners:** one radius family per page. Nested corners are concentric (outer radius = inner radius + padding). Sharp suits finance and developer tools; softer suits consumer products.
- **Overflow safety:** `overflow-x: clip` on the root, never width `100vw`, grid tracks as `minmax(0, 1fr)`, `min-width: 0` on flexible text, `flex-shrink: 0` on icons.
- **Responsive:** breakpoints where the content breaks, container queries where possible. On phones: one column, full-width buttons, 44 px touch targets with at least 8 px between them.
- **Layers:** a short named z-index scale (base, raised, dropdown, sticky, overlay, modal, toast), never arbitrary numbers.

---

## Part 3: Building blocks

### Depth and imagery

- One shadow recipe for the whole page: a barely visible 1 px ring and a short, soft drop, both very low opacity. In dark mode, a faint light ring instead. Keep a transparent 1 px border so forced-colour modes still show the edge.
- Images get a hairline inset outline so light photos don't bleed into the background.
- Blur is reserved for the backdrop behind a modal (or for glass in Apple-style mode).
- Hover effects live inside `@media (hover: hover)`.

### Icons and logos

- One SVG icon set for the whole product (Lucide or Heroicons), coloured with `currentColor`, stroke weight matched to the text beside it.
- Emoji are never icons.
- Brand logos are the official files, never redrawn.

### Buttons and controls

- One filled primary button per view. More than three secondary actions go into a menu.
- Heights: 44 to 52 px on marketing pages, 32 to 40 px in app interfaces with the hit area padded to 44 px.
- Every control has all its states designed: rest, hover, focus-visible, pressed, disabled, loading, error, selected.
- Disabled means: about 50% opacity, `cursor: not-allowed`, and the real `disabled` attribute.
- Focus rings are always visible, at least 3:1 contrast, and never hidden behind a sticky header.

### Forms

- Real `<label>` on every field. Placeholder text is a hint, not a label.
- Correct `type` and `autocomplete` on every input. Never block paste.
- Errors sit under the field, are linked with `aria-describedby`, and say how to fix the problem. On submit, focus jumps to the first error.

### Motion

- **Default is still.** Something moves only if the motion explains a change.
- Animate `transform` and `opacity` (sometimes `filter` or `clip-path`). Never `transition: all`.
- **Timings:** 120 to 150 ms for small feedback, about 250 ms for menus, 350 to 450 ms for dialogs and drawers. Exits run at roughly two thirds of the entrance time.
- **Curves:** ease-out for things arriving, linear only for loaders and loops, springs with no overshoot.
- **Scale:** popovers and dialogs start at 96 to 98% size and grow from their trigger. Pressed buttons shrink briefly to about 96%.
- **Lists:** stagger rows 30 to 50 ms apart and finish within about half a second.
- **One reveal per page at most,** and content is visible even if JavaScript never runs.
- **Never:** bounce, parallax on text, scroll hijacking, tilt effects, custom cursors, auto-advancing carousels or tabs, every card fading in, every card lifting on hover. Anything that moves for more than five seconds has a pause control.
- **Always:** a `prefers-reduced-motion` alternative (a simple fade or nothing).

### Accessibility and performance

- Native elements before custom ones. Toasts use `role="status"`. Dialogs return focus to whatever opened them.
- Never disable zoom. Layouts reflow at 320 px and survive 200% zoom. Colour is never the only signal.
- Images in WebP or AVIF with `srcset` and explicit width and height. `font-display: swap`. Lazy-load below the fold. Skeletons for anything that takes over a second.

---

## Part 4: Words

- **The swap test.** If a sentence would still make sense on a competitor's site, it's too vague. Rewrite until it could only be about this thing.
- **Headings describe contents.** "Open till 2 am on Fridays", not "Features" or "Why us".
- **The main headline** names what this is and who or where it's for, in two to eight words. Somewhere on the first screen there's one solid, true fact.
- **Buttons start with a verb** and name the object, one to five words: "Book a fitting", "Download the menu". The main action has the same label everywhere.
- **Budget:** about 60 to 80 words per viewport, about 450 words per page, six to nine sections, paragraphs of one or two short sentences, lists of four or fewer.
- **Words I cut on sight:** seamless, robust, empower, elevate, unlock, delve, tapestry, cutting-edge, leverage, world-class, bespoke, nestled, journey, ecosystem, landscape.
- **Patterns I cut on sight:** the "this isn't X, it's Y" twist, "unleash the power of", "say farewell to", "whether you're a this or a that", "trusted by teams everywhere".
- **Honesty:** no invented metrics, testimonials, logo strips, uptime numbers or fake serial numbers. No sample names like John Doe or Acme. No strip of big numbers under the hero.
- **Small text matters too.** Errors explain the fix without "Oops" or "!". Empty states say what goes here and give one next step. "Successfully" and "please" are filler.

---

## Part 5: Formats

### Landing and marketing pages

Everything above applies directly. The trap to avoid is the template: hero, three equal feature cards, testimonial carousel, pricing, four-column footer. Build sections around the actual content instead.

### App screens and dashboards

- One sans family plus monospace for numbers, tabular numerals, tighter spacing (8 to 32 px).
- Screenshots and mockups show the real product doing real work, never a fake dashboard made of grey rectangles.
- Charts have legends and tooltips, use accessible colours, never rely on colour alone, and say where every number came from.

### Slide decks

- A fixed 16:9 stage built at 1920 × 1080 and scaled to fit any screen.
- First question: will someone present it (one idea and up to three points per slide) or will people read it alone (denser, four to eight points or a few cards)?
- Too much on a slide means two slides, never smaller text.
- To agree a style, I show three finished opening slides (a safe one, a bold one, a surprising one) instead of asking abstract questions.
- One choreographed entrance beats many little effects. Pace follows tone: slow fades for cinematic, 200 to 300 ms for business, serif and space for calm.

### Diagrams

- First ask if a sentence or a small table would do the job better.
- Limits: about 9 nodes, 12 connectors and 2 highlighted elements. Beyond that, one overview plus separate detail diagrams.
- Cutting is usually the best edit.
- Connectors are right-angled, never diagonal, never overlapping, with labels of about 14 characters on a solid background.
- Each category gets a fixed colour; the legend sits in a strip along the bottom. No shadows, small corner radii.
- Everything must make sense in a static screenshot. Nothing important lives only on hover.
- Typical types: architecture, flowchart, sequence, state machine, entity relationship, timeline, swimlane, 2 × 2 matrix, tree, layer stack, Sankey, Gantt, user journey.

### Scroll-driven story pages

- One art style across every scene. Clip joins are invisible and the camera never reverses at a join.
- Energy lives inside the clips; the scroll mapping stays simple.
- Per scene: a tiny label, a short title, one sentence.
- Reduced-motion users see still frames.
- AI video generation costs money, so it needs an explicit go-ahead.

### Handing over a design system

Keep one DESIGN.md as the single reference: mood, every colour with name, value and purpose, type choices, component styles, layout rules. When prompting a design tool, use precise interface terms ("header with logo on the left and three nav links on the right") instead of vague ones ("a menu at the top").

### Borrowing from other sites

Study the structure and write the recipe down in my own words. Only rebuild a site I own or have permission to copy. Other people's fonts, logos, photos and text stay theirs.

---

## Part 6: Ship check

A page ships only if every answer below is **no**.

- [ ] Any purple, blue or cyan gradient, gradient text, glow blob or stock indigo?
- [ ] A small capital label sitting above a heading?
- [ ] The hero, three cards, call to action, four-column footer template?
- [ ] Emoji icons, fake device or browser frames, dot-separated meta strings, a "Learn more" link with an arrow?
- [ ] Anything invented: stats, quotes, logos, names, success messages?
- [ ] An overused headline font, more than two typefaces, pure black or white?
- [ ] A card in a card, a card with both border and shadow, the same hover on every card?
- [ ] `transition: all`, bounce, parallax text, fade-in on every section, no reduced-motion version?
- [ ] Buzzwords, the "not X, it's Y" twist, or a button that doesn't start with a verb?
- [ ] Sideways scroll at 320 px, a missing focus ring, or text under 4.5:1?
- [ ] A page that ends on a lonely email sign-up?

Then I score the page 1 to 5 on hierarchy, finish, specificity, restraint and variety, and rework anything under 3. Last, I check it in a real browser at 320, 390, 768, 1024, 1280, 1440 and 1920 px wide, plus 200% zoom, reduced motion and dark mode.

---

## Part 7: Apple-style mode

My own take on the calm, premium feel of Apple's software, translated to the web. It's inspired by Apple's publicly shared design thinking, but the ideas and wording here are mine. I never use Apple's logo, product names, icons, photos or copy, and nothing I build should look like it came from Apple.

### What I check for

- **One job.** The page's purpose fits in one sentence, and anything that doesn't serve it goes.
- **People stay in control.** They reach their goal fast, can skip any intro, and can undo or back out of any action.
- **Data handled openly.** I explain what happens to personal information before asking for it, and ask only for what's needed.
- **Nothing surprising.** Navigation, icons and controls work the way people expect, and a control behaves the same everywhere it appears.
- **Works for every input.** Touch, mouse, keyboard and screen reader, with controls that stay in place as the window resizes.
- **Clear, not empty.** The aim is clarity, not fewer elements. Important things are close at hand, everything else recedes, and labels use as few words as stay clear.
- **Finished at every size.** Smooth movement, careful words, no rough edges, whatever the screen.
- **One feeling.** I choose the single emotion the page should leave (calm, excitement, focus) and let it steer every choice, without ever slowing the task down.

### Layout

- Importance comes from position, grouping and size before extra backgrounds, borders or colour. Bars and toolbars stay plain.
- Content is the star. Controls float lightly above it and don't fight for attention.
- Toolbar items are grouped by purpose and frequency; rarely used ones go into a menu. The main action sits apart and is the only tinted control.
- An icon and a separate text label never sit so close they look like one button.
- Each component has the same parts in the same order at every size, and each action keeps the same icon everywhere. If there's no obvious icon, I use a word.

### Corners

- Three kinds only: fixed radius, pill (half the height), or derived from the parent (parent radius minus padding).
- Anything rounded inside something rounded is concentric, so no corner looks pinched or flared.
- Pills for touch targets and standout buttons; small rounded rectangles for dense desktop controls.

### Frosted glass, used sparingly

- Only for the floating control layer: top bar, tab bar, toolbar, popover. Never for content cards or whole sections.
- My starting recipe: a slightly tinted, semi-transparent fill, a background blur near 20 px with a little extra saturation, a faint bright inner edge, and the concentric radius.
- Over busy imagery, dim what's behind a modal glass panel. For a panel opened for focused work, make it more solid.
- Always ship a solid fallback for `@media (prefers-reduced-transparency: reduce)` and for browsers without `backdrop-filter`. Text on glass passes 4.5:1 against the busiest content that can scroll under it.
- Controls stay mostly neutral so the content's colour shows through. Only the main action is tinted.
- Where a floating bar overlaps scrolling content, one soft fade at its edge. Never several, and never darkening the content itself.

### Type, colour and motion here

- This is the one place I allow the system font stack: `system-ui, -apple-system, "SF Pro Text", "Segoe UI", sans-serif`, so Apple devices show their own built-in font. I never download, bundle or self-host Apple's fonts; their licence only covers Apple platforms.
- Big, confident, tightly tracked headlines. Heavier, left-aligned type for alerts, onboarding and headings. Lots of whitespace.
- Respect the visitor's text size: sizes in `rem`, layouts that still work at 200% text.
- Separate colour tuning for light, dark and high contrast (`prefers-contrast: more`), never a simple inversion.
- Motion is calm and physical: springs without overshoot, panels and menus growing out of the control that opened them, transitions that keep people oriented.
- Touch targets at least 44 × 44 px.

### Apple-style check

- [ ] Purpose fits in one sentence.
- [ ] Content leads; controls float lightly above it.
- [ ] Glass only on floating controls, with a solid fallback.
- [ ] Every nested corner is concentric.
- [ ] Only the main action is tinted.
- [ ] Each icon means one thing everywhere.
- [ ] Every action can be undone and every intro skipped.
