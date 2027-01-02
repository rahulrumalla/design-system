# Rahul Rumalla

Personal brand for side projects: tools, sites, CLIs, decks and PDFs. Source: rahulrumalla.com (`Github/website`).

## Voice
Plain, first person, calm and concrete. "Building systems people can truly own." Sentence case. No hype, no emoji.

## Look
Off-white (`bg`), near-black text (`ink`), one marigold (`accent`). Bricolage Grotesque for headings, Inter for reading. Lots of space. One accent per view.

- `accent` is for fills, rules and highlights, never for text on a light ground. Links use `accent-text` (ochre). In light theme, emphasize a heading word with a marigold highlight behind `ink`.
- Text on a marigold fill is `on-accent`.
- Warnings use `warning` with an icon or the word, never marigold.
- Signature move: a 3px `accent` underline on the current or hovered nav item.
- Optional page texture: 1px `accent` dots on a 60px grid, very faint. Web hero and covers only.

## Icons and drawings
Two families. Do not mix their rules.

- **Icons** sit with text: one path on a 24px grid, no fill, the colour of the text. 16px inline, 20px in buttons.
- **Drawings** are pictures of things: lines in `on-accent`, fills in `accent` and white, the same in both themes. On a dark ground add a 1px light rim (`#ececea`) so the outer line stays visible.
- **Line weight** is set in screen pixels, never scaled with the art (`vector-effect: non-scaling-stroke`): `line-s` under 48px, `line-m` up to 100px, `line-l` above.
- Round caps and joins everywhere.
- The shared icon set is in `icons/`. Use it before drawing a new one.

## Light and dark
- **Start with the device.** Use its setting until the visitor picks one.
- **A pick wins and is remembered.** Set class `light` or `dark` on `<html>`, and set it before the page paints so the other theme never flashes.
- **Drawings keep their colours** in both themes (see Icons and drawings).

## Using it
- `tokens.css`: all values. Dark applies when `<html>` has class `dark`. Use it for sites with a theme switch.
- `follow-device.css`: add it when no script sets the theme, so the page follows the device.
- `fonts.css`: loads the fonts from Google. Skip it if the project loads them itself.

## Installing
In an npm project, install a released version from GitHub. It isn't published to a registry.

```sh
npm install github:rahulrumalla/design-system#v2.1.0
```

```css
@import "@rahulrumalla/design-system/tokens.css";
```

To release, raise `version` in `package.json`, merge, then tag that commit `v` plus the version. npm 12 and newer installs from GitHub only with `--allow-git=root`.

## By medium
- **Web and apps:** all tokens, light and dark.
- **CLI:** headings and highlights in accent (truecolor `38;2;255;204;51` on dark terminals, plain bold on light ones), secondary text dim, everything else the terminal default. Respect `NO_COLOR`. Never rely on color alone.
- **Slides:** light theme, one idea per slide, `title` scaled up, a short marigold rule under the title.
- **PDF and print:** light theme, white or `bg` page, `body` at 11–12pt, links in `accent-text`.

## Changing it
Tokens are the single source of truth. Change a value there first, never hard-code a hex in a project. Add a component only after two projects need it.

## Product interfaces
- **States:** hover uses `accent-hover` or `hover`; pressed uses `accent-pressed`; selected uses `selected`; focus is a 2px `accent-text` outline, offset 2px; disabled is 45% opacity and not clickable.
- **Density:** `control-md` by default, `control-sm` in toolbars and data views. Buttons, labels and tables use Inter, never the heading font.
- **Motion:** `motion-time` with `motion-ease`, for movement only. Colours change at once, so a theme switch never fades through unreadable text. With `prefers-reduced-motion`, nothing moves.
- **Status:** `success`, `warning`, `danger`, always with an icon or a word.
