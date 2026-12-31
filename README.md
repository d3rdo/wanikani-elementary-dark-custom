# wanikani elementary dark — custom fork

customized dark theme for [wanikani](https://www.wanikani.com), based on [everesh/wanikani-elementary-dark](https://github.com/Everesh/WaniKani-ElementaryDark).

also supports the official blog at [blog.wanikani.com](https://blog.wanikani.com), the knowledge base at [knowledge.wanikani.com](https://knowledge.wanikani.com), plus `/privacy` and `/terms` pages, with the same dark surfaces, palette and contrast settings.

## features

- canonical wanikani subject colors by default (radical `#00AAFF`, kanji `#FF00AA`, vocabulary `#AA00FF`)
- subject palette switch: **canonical**, **soft muted** (less bright, white text), **classic**, or **custom**
- palette automatically applies to lessons/reviews colors (header badges, cards, accents) across the site
- lessons & reviews cards/header badges in canonical colors by default; extra **soft muted cards** option
- neutral dark review forecast header by default (no arbitrary red)
- pleasant green review forecast graph bars and profile progress bars (`#35a753`) with color pickers
- vanilla-style item spread rows and separate rounded pills
- vanilla-like meaning / reading sections (sizes, labels, highlights) adapted for dark mode
- global **text contrast** setting: very low / low / normal / high / maximum
- extension compatibility:
  - self-study quiz (dark modal, inputs, selects, summary)
  - reorder omega (removes stray text-shadow from `preset:` button)
  - advanced context sentence (recognized kanji highlights follow selected palette/contrast)
  - level duration 2 (removes white text-shadow)
  - wanikani open framework scripts menu & settings dialogs
- dark dropdown carets in global header (levels, account, help, subject menus)
- dark theme for blog.wanikani.com (cards, article band, prose, filters, inverted line-art logos)
- dark theme for knowledge.wanikani.com, `/privacy`, `/terms`, contact links, and dark front chat widget

## install

1. install [stylus](https://add0n.com/stylus.html) in your browser.
2. install the usercss file:
   - direct raw link: <https://raw.githubusercontent.com/d3rdo/wanikani-elementary-dark-custom/main/WaniKani-ElementaryDark-Custom.user.css>
   - or download the latest versioned file from [releases](https://github.com/d3rdo/wanikani-elementary-dark-custom/releases).
   - or paste the contents into a new usercss style in stylus for `www.wanikani.com`.
3. make sure the style shows the gear icon (⚙️) in the stylus popup — click it to configure:
   - **subject colors (radicals / kanji / vocabulary)**
   - **widget headers & cards**
   - **text contrast (all site text)**
   - color pickers and **open framework integration**

if you have the old plain-css copy installed, disable/remove it and keep the usercss copy with the gear icon.

## settings overview

| setting | options |
|---|---|
| subject colors | canonical wanikani, soft muted, classic elementary dark, custom |
| widget headers & cards | canonical cards + neutral forecast, soft muted cards, neutral dark, custom single color, brand forecast, semantic pickers |
| text contrast | normal, very low, low, high, maximum |
| color pickers | radical / kanji / vocabulary, header, brand / forecast, lessons, reviews, review forecast bars, progress bars |
| open framework integration | adaptive, force, none |

## credits

original theme: [everesh/wanikani-elementary-dark](https://github.com/Everesh/WaniKani-ElementaryDark) (mit).
