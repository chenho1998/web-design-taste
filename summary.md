# Ten open-source design skills, summarised

Where this came from: a 15 Dec 2026 post on X by @iskunzhenbai, written in Chinese, arguing that AI-built web pages all look alike and pointing to ten free agent skills that help with taste, type, motion and detail. Each repo was read on GitHub and the useful ideas were rewritten, in our own words, into `skills/web-design-taste/SKILL.md`. Nothing from the repos (text, code, templates, images) is copied here. Licences and links are in `CREDITS.md`.

Star counts are approximate, as shown on GitHub on 15 Dec 2026.

| # | Skill | Stars | In short | Reach for it when |
|---|---|---|---|---|
| 1 | Archify | ~111k | Generates checked, interactive HTML diagrams of systems and plans, plus single-page explainers | You need an architecture picture you can rely on |
| 2 | Hallmark | ~70k | Fights generic "AI look" in site design with a strict list of things to avoid, rotating themes and a multi-width lint pass | Marketing and landing pages |
| 3 | Frontend Slides | ~35k | Builds animated, single-file HTML presentations and lets you choose a look from rendered samples | Talks and pitch decks |
| 4 | UI/UX Pro Max | ~164k | A large searchable library of styles, palettes, font pairings and UX guidelines that proposes a design system for a given industry | Accessibility, form, touch and performance standards |
| 5 | Scroll World | ~12k | Produces a landing page where scrolling drives a camera through generated 3D scenes and video | One-off brand showpieces (generation fees apply) |
| 6 | Diagram Design | ~82k | Dozens of print-quality diagram and chart types in HTML and SVG, with strict rules on arrows and a small budget of boxes | Diagrams for publication |
| 7 | Taste Skill | ~129k | Art direction for company websites: understand the business, write copy first, plan each screen, pass a browser check | Professional company sites |
| 8 | Google Stitch Skills | ~18k | Connects coding agents to Google Stitch, with a DESIGN.md file as the design source and a path from design to React | Teams already on Google Stitch (needs an API key) |
| 9 | Jakub Krehel's skills | ~14k | A set of focused polish skills (layout, type, colour, motion, accessibility, writing) plus review and audit routines with concrete numbers | Refining an interface that already exists |
| 10 | AI Website Cloner | ~41k | Rebuilds a given website as editable Next.js code | Only sites you own or have permission to copy |

## Where most of them agree

1. **Drop the usual AI look:** violet-blue gradients, gradient text, glowing blobs, the same few overused fonts, emoji as icons, tiny capital labels over headings, and the hero-plus-three-cards template.
2. **Keep one of each:** one accent colour used only as a signal, one solid main button, no more than two typefaces, one shadow, one set of corner radii, one icon family.
3. **Use design tokens:** colour scales in OKLCH defined once, a fixed spacing scale, and no pure black or pure white.
4. **Only real content:** no made-up figures, quotes, customer logos or names; gaps stay visible until real material arrives.
5. **Write first, and write specifically:** headings say what's there, buttons say what they do, buzzwords go.
6. **Move gently:** animate transform and opacity only, keep timings short, ease out, no bounce, and always offer a reduced-motion version.
7. **Test in a real browser** across phone-to-desktop widths, with zoom and reduced motion, before calling it finished.
8. **Remove before adding,** above all in diagrams.

## Worth knowing before you install any of them

- Taste Skill runs a headless browser check after every agent turn.
- Hallmark can add a lint step that runs on every file edit.
- Archify checks for updates in the background and can change your global CLAUDE.md when you switch modes.
- Frontend Slides installs Python and Playwright packages on its own.
- Scroll World relies on paid video-generation services.
- Stitch's upload step reads an API key from your agent's config files.
- AI Website Cloner reproduces another site's text, fonts and images, so use it only where you have the right to.
- Where they disagree: UI/UX Pro Max still recommends fonts and colours that Hallmark and Taste Skill reject, and one Stitch skill favours constant small animations while Jakub's skills default to none. This rulebook sides with the calmer option each time.
