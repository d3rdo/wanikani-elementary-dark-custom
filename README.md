# WaniKani Elementary Dark — Custom Fork

Customized dark theme for [WaniKani](https://www.wanikani.com), based on [Everesh/WaniKani-ElementaryDark](https://github.com/Everesh/WaniKani-ElementaryDark).

## Features

- Canonical WaniKani subject colors by default (Radical `#00AAFF`, Kanji `#FF00AA`, Vocabulary `#AA00FF`)
- Subject palette switch: **Canonical**, **Soft muted** (less bright, white text), **Classic**, or **Custom**
- Lessons & Reviews cards/header badges in canonical colors by default; extra **Soft muted cards** option
- Neutral dark Review Forecast header by default (no arbitrary red)
- Pleasant green Review Forecast graph bars and profile progress bars (`#35a753`) with color pickers
- Vanilla-style Item Spread rows and separate rounded pills
- Vanilla-like Meaning / Reading sections (sizes, labels, highlights) adapted for dark mode
- Global **Text contrast** setting: Very low / Low / Normal / High / Maximum
- Extension compatibility:
  - Self-Study Quiz (dark modal, inputs, selects, summary)
  - Reorder Omega (removes stray text-shadow from `Preset:` button)
  - Level Duration 2 (removes white text-shadow)
  - WaniKani Open Framework scripts menu & settings dialogs
- Dark account dropdown caret in global header

## Install

1. Install [Stylus](https://add0n.com/stylus.html) in your browser.
2. Install the UserCSS file:
   - Direct raw link: <https://raw.githubusercontent.com/d3rdo/wanikani-elementary-dark-custom/main/WaniKani-ElementaryDark-Custom.user.css>
   - Or download the latest versioned file from [Releases](https://github.com/d3rdo/wanikani-elementary-dark-custom/releases).
   - Or paste the contents into a new UserCSS style in Stylus for `www.wanikani.com`.
3. Make sure the style shows the gear icon (⚙️) in the Stylus popup — click it to configure:
   - **Subject colors (Radicals / Kanji / Vocabulary)**
   - **Widget headers & cards**
   - **Text contrast (all site text)**
   - color pickers and **Open Framework integration**

If you have the old plain-CSS copy installed, disable/remove it and keep the UserCSS copy with the gear icon.

## Settings overview

| Setting | Options |
|---|---|
| Subject colors | Canonical WaniKani, Soft muted, Classic Elementary Dark, Custom |
| Widget headers & cards | Canonical cards + neutral Forecast, Soft muted cards, Neutral dark, Custom single color, Brand Forecast, Semantic pickers |
| Text contrast | Normal, Very low, Low, High, Maximum |
| Color pickers | Radical / Kanji / Vocabulary, Header, Brand / Forecast, Lessons, Reviews, Review Forecast bars, Progress bars |
| Open Framework integration | Adaptive, Force, None |

## Credits

Original theme: [Everesh/WaniKani-ElementaryDark](https://github.com/Everesh/WaniKani-ElementaryDark) (MIT).
