# Kintsugi Flow

An interactive generative art piece inspired by *kintsugi*, the Japanese
practice of mending broken pottery with lacquer dusted in gold — treating
the repair itself as the beautiful part, rather than hiding it.

Drag across the dark surface and golden "cracks" branch and spread from
your cursor, each one grown by a small recursive algorithm with just
enough randomness that no two pieces — and no two sessions — ever turn
out exactly alike.

**[Live demo →](#)** *(replace with your GitHub Pages link once deployed — see below)*

## Try it locally

No build step, no dependencies. Just open the file:

```bash
git clone https://github.com/YOUR-USERNAME/kintsugi-flow.git
cd kintsugi-flow
open index.html   # or just double-click it
```

## How it works

- Every drag seeds a branch that grows outward, splitting occasionally,
  thinning and cooling in color as it extends — from a bright metal near
  the source to a deeper tone at the tips.
- Small flecks (and the occasional accent-colored inlay) scatter near
  each new joint, echoing the flecks of real lacquer repair work.
- Everything is drawn live on an HTML5 canvas with plain JavaScript —
  no libraries, no images, no external assets.
- Use **Save Image** to export your piece as a PNG, or **Start Over** to
  clear the surface and begin a new one.

## Features

- **Four palettes** — Gold, Silver, Jade, and Copper — each pairing a
  different lacquer background with a different metal-repair color, all
  chosen to run through the same "bright near the source, deep at the
  tips" gradient logic. Switch with the swatches in the top-right corner.
- **Three density modes** — Delicate, Balanced, and Wild — that change
  how deep each crack branches and how eager it is to split, so you can
  go from a single hairline crack to a dense web of gold.
- **Ambient dust motes** drift slowly across the surface even before you
  draw anything, so the piece feels alive from the first moment.

## Publish it with GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under "Build and deployment," set the source to your default branch
   (root folder).
4. Your piece will be live at `https://YOUR-USERNAME.github.io/kintsugi-flow/`.

## License

Released under the MIT License — see [LICENSE](LICENSE). You're free to
use, modify, and share this, including for commercial purposes, as long
as the original copyright notice is kept.
