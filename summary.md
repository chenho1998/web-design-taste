# web-design-taste on one page

The short version of my rulebook. The full rules are in `skills/web-design-taste/SKILL.md`.

## What I believe

1. **Restraint reads as confidence.** When unsure, remove something.
2. **Real beats pretty.** True content in a plain layout beats invented content in a fancy one.
3. **Everyone has to be able to use it.** Contrast, focus, keyboard and zoom are part of the design.

## How I work

1. Use the project's existing style if it has one.
2. Write the one-line brief: what it is, who it's for, the one action.
3. Pick a two-word feeling that rules things out.
4. Collect real content; mark gaps, never fake them.
5. Write the words, then plan each viewport, then design.
6. Finish the first viewport before the rest.
7. Run the ship check and test in a real browser.

## The defaults at a glance

| Area | My default |
|---|---|
| Colour | OKLCH tokens in `:root`, warm off-white and off-black, one accent used like a highlighter |
| Type | Two families, three weights, body 16 px+, line height 1.5 to 1.65, 45 to 75 character lines |
| Space | 4, 8, 12, 16, 24, 32, 48, 64, 96, 128 |
| Width | 1280 to 1440 px max, centred |
| Surfaces | Space, then line, then tint, then card; border or shadow, never both |
| Corners | One radius family, nested corners concentric |
| Motion | Still by default; transform and opacity; 120 to 450 ms; ease-out; reduced-motion version always |
| Buttons | One filled primary per view; verb + object labels |
| Contrast | 4.5:1 text, 3:1 large text, icons and focus rings |
| Touch | 44 px targets, 8 px apart |

## Never

- Purple-blue gradients, gradient text, glow blobs, stock indigo
- Small capital labels above headings
- Hero + three cards + call to action + four-column footer
- Emoji as icons, fake device frames
- Invented stats, quotes, logos or names
- Card inside a card, border and shadow together
- `transition: all`, bounce, scroll hijacking, parallax text
- Buzzwords and the "not X, it's Y" twist

## Apple-style mode

For calm, premium or Apple-device briefs: content leads, controls float lightly above it, glass only on floating controls (with a solid fallback), concentric corners, only the main action tinted, system font stack allowed, calm spring motion.
