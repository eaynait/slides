# slides

Talk decks, each one a single self-contained HTML file. No build step, no dependencies,
no framework — open the file and it works.

## Decks

| Deck | Topic |
|---|---|
| [`waterdrop-agent/`](./waterdrop-agent/) | A 24/7 ops agent: where it runs, how capabilities get picked, how much autonomy each one gets |

## How a deck works

Everything lives in one `index.html`:

- A fixed **1720 × 900** stage, scaled to the viewport with a `--deck-scale` CSS variable
- Slides are `<section class="slide">`; only `.active` is displayed
- The left sidebar table of contents is generated from a `navSections` array in the inline script
- Inline `<style>` holds the whole design system: `.kicker`, `.slide-title`, `.lead`,
  `.two-col` / `.three-col`, `.panel`, `.card`, `.node`, `.flow`, `.callout`, `.material-table`

## Presenting

| Key | Action |
|---|---|
| `→` `↓` `Space` | Next slide |
| `←` `↑` | Previous slide |
| `Home` / `End` | First / last slide |
| `P` | Print dialog |

Clicking the right side of the stage advances, the left side goes back. Swipe works on touch.
`#7` in the URL deep-links to slide 7.

## Exporting a PDF

Open the deck, press `Cmd+P`, choose **Save as PDF**. The print stylesheet lays every slide
out one per landscape page and drops the sidebar.

## Local preview

```bash
python3 -m http.server 4322
# → http://localhost:4322/waterdrop-agent/
```

## Deploying

Pushed to `main` and served by GitHub Pages from the repository root — no Actions workflow
needed, since there is nothing to build.
