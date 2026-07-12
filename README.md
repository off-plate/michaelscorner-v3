# Michael's Corner, website v3

Static multi-page site. V3 extends the palette to **Full V2 green-prominent** (from the Claude Design proposal): cream / ink / muscle orange stay, plus green `#1E5244` as a co-lead surface + structure + secondary controls, deep green `#183A32` as the recurring band (footer site-wide, the Real Bill masthead), sage `#EFE5C8` surface tint, brick `#B23708` for body links + hover, soft orange `#F08A4B` on dark surfaces. Clash Display + General Sans + Space Mono, self-hosted. No framework, no build step to serve (build.mjs only regenerates the prompt library pages).

Rules baked into `styles.css`: orange owns primary CTA, active/selected, the logo, and every money number. Green never touches money or the logo. Titles stay ink with one orange full-stop; green lives in eyebrows, pull-quotes, labels, secondary buttons, nav hover.

Live: https://off-plate.github.io/michaelscorner-v3/

- `index.html` home (broadsheet with the deep-green Real Bill band), `about`, `start`, `library` + `packs/` + `prompts/`, `tools` + `tools/`, `bill`, `channel`, `kit`, `404`
- `styles.css` tokens + chrome + shared components; `shared.js` device mounting + helpers
- `icons.js` dot-matrix icons; `signature.js` signature wave; `photo.js` halftone portrait
- `data/prompts.mjs` the library source; `node build.mjs` regenerates packs/ + prompts/
- v2 stays live and untouched at off-plate.github.io/michaelscorner-v2/
