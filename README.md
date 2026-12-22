# n0t0r1u5.xyz

A single dark home page. One static file, no build step, no backend, no tracking.

**Look:** pitch black with bone-white ink, coarse print grain, hairline rules, monospace labels, and a single blood-red accent kept for the candle and tiny status dots. Everything is hand-built SVG and CSS, and the hero illustration is an original woodcut-style pale moth.

## Everything lives in `index.html`

- **Hero:** big mono `n0t0r1u5` wordmark with blinking block cursor, jump links, and a pale grainy moth with a furry thorax, engraved wings, drifting dust, and loose ink flecks.
- **01 / This Day in Infamy:** 55-entry daily archive. Deterministic pick for today's date (if an entry matches the date it leads with that one), a `disturb the archive` randomizer, terminal date stamp, and a full archive browser. Keyboard: `→` or space while the section is in view.
- **02 / Memento Mori:** an interactive line-art candle (leans toward your cursor, click or tap the flame to extinguish or relight it), real attributed memento mori quotations that rotate, a ticking "this moment is already gone" counter, and faint crimson embers on a canvas.
- **03 / What Watches Back:** a pale robed watcher in the dark. Its eyes track your pointer; click or tap it and it fades away, then returns. Hint text changes with it.
- **Epilogue:** a Camus line, a hold-to-breathe circle that expands while pressed, and a last quiet sentence.
- Reduced motion is respected. The page declares `color-scheme: dark`, and long-press menus are suppressed on the candle, watcher and breathe circle. No sound, no autoplay, no cookies or analytics.
- **Responsive rhythm:** only the hero is forced viewport-tall. The memento and presence sections are sized by their content with viewport-aware padding, so tall desktop and tablet screens do not get half-empty sections, while the epilogue reserves the viewport above the footer so the closing view lands cleanly. On short landscape screens the hero keeps the moth beside the copy, and the stages compress so each still reads as one view.

## Deploy free (Cloudflare Pages)

1. Cloudflare dashboard → **Workers & Pages** → **Create** → **Pages** → **Upload assets**.
2. Name it `n0t0r1u5`, drag this folder in, deploy.
3. **Custom domains** → add `n0t0r1u5.xyz`.

Or push to GitHub/GitLab, connect the repo in Pages, framework preset **None**, empty build command, output directory `/`.

## Editing

- **Infamies:** the `EVENTS` array in `index.html`. Add `{m: 6, d: 15, y: 1996, tag: "TECH", title: "…", desc: "…"}`. Use `m: 0, d: 0` for unknown dates (shown as `circa`). Counts, date matching, and the archive update automatically. Entries are sorted by year on load.
- **Quotations:** the `QUOTES` array in `index.html`, each with `t` (text) and `a` (attribution). Keep them real and attributable.
- **Hero art:** the inline SVG inside `.hero-art`. Shapes are filled with bone gradients and roughened by the `mothRough` displacement filter; print grain comes from `mothGrain`. The wing halves come from one mirrored `#mothHalf` definition. Sizing is driven by the SVG's own 800x800 intrinsic ratio, so it holds on phones too.
- **Colours and motion:** CSS custom properties at the top of the `<style>` block. All animation is CSS keyframes or the small inline script at the bottom.

## Optional free next steps

- **Catch-all email:** Cloudflare Email Routing → forward `anything@n0t0r1u5.xyz` to your inbox.
- **Tiny backend later:** Cloudflare Workers free tier (guestbook, one-liner paste).

Made for the living.
# n0t0r1u5
