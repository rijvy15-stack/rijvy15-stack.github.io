# Mohaimen Ahmed Rijvy — portfolio

Personal research portfolio. One page, no build step, no dependencies, no trackers.

**Live site:** https://rijvy15-stack.github.io

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole site — HTML, CSS and JavaScript in one file. Fonts load from Google Fonts. |
| `portrait.webp` | Cut-out portrait used in the hero. |
| `og.jpg` | 1200 × 630 link-preview card (what shows when the link is shared). |

## How to change something

1. Open this repository on GitHub and click **Add file → Upload files**.
2. Drag in the new `index.html` (or a new photo).
3. Write a short message and click **Commit changes**.
4. Wait 1–10 minutes, then hard-refresh the site (Ctrl + F5 / Cmd + Shift + R).

## Two optional files

Drop either of these next to `index.html` and the site picks them up on its own:

- **`cv.pdf`** — a "Download CV" button appears in the hero and in the contact section.
- Replacing **`portrait.webp`** with a new cut-out swaps the hero photo (keep the same name).

## What is on the page

- **Figure 1 — virtual screening bench.** An interactive version of the screening funnel from the
  *Scientific Reports* paper: drag the docking cut-off, switch the downstream filters on, and watch
  13,381 compounds narrow to the two prioritised hits.
- **Figure 2 — siRNA design bench.** A 21-nucleotide window walked along the measles hemagglutinin
  coding sequence, scored live against the design criteria, with the three reported candidates marked.

Both figures state in their captions which numbers come from the papers and which parts are modelled
so the page runs offline.

## Notes

- Works from 360 px phones to wide desktops; keyboard-navigable; respects *reduce motion*.
- Hosted free on GitHub Pages from the `main` branch, root folder.
