# SUPERPET Design System

SUPERPET (superpet.ru) is a Russian direct-to-consumer brand of natural, species-appropriate food for cats and dogs. Since 2017 the company develops, produces, sells and delivers raw-style, biologically appropriate food — no preservatives, no chemistry, no heat treatment, human-grade ingredients — in Moscow and Saint Petersburg, expanding across Russia.

The system has two brand themes defined as Figma variable modes: **spet** (SUPERPET, pink, default) and **laiky** (a sister brand, orange). Switch with `<html data-mode="laiky">`.

## Sources
- Figma file **"ui SUPERPET claude.fig"** (one page, four frames: `01. Colour`, `02. Typography`, `03. Buttons`, `04 indentations`). No Figma URL, codebase or deck was provided.
- The file is a foundations + controls library. It contains **no product screens**, so there are no UI kits in this project (see Caveats).

## Index
- `styles.css` — entry point (imports only).
- `tokens/fig-tokens.css` — the 23 Figma Variables, both modes (spet default, laiky).
- `tokens/fig-typography.css` — generated; the file defines 0 Figma text styles (type is documented on the Typography page instead, captured in `tokens/typography.css`).
- `tokens/colors.css` · `tokens/typography.css` · `tokens/spacing.css` · `tokens/fonts.css`.
- `components/buttons/` — Button, SliderButton.
- `components/icons/` — Icon (+ `icon-data.js`), IconL, IconMobM, IconS, IconMobXS, ChevronLeft, ChevronRight, Pills, Placeholder.
- `components/typography/` — FontStyle.
- `guidelines/` — foundation specimen cards (colour, type, spacing, radii, icons, themes, wordmark).
- `thumbnail.html`, `SKILL.md`.

## Components
Figma family → code:
- **button** (style × size × state, 48 variants) → `Button` — `variant` primary | outline | solid-light-neutral | solid-light-color | white-outline; `size` s | m | l | xl; `state` rest | hover | active | disabled.
- **slider button** (size × type, 6) → `SliderButton` — `size` m | l | xl, `direction` left | right.
- **Icon L** (45px) → `IconL` · **Icon mob M** (35px) → `IconMobM` · **Icon S** (25px) → `IconS` · **Icon mob XS** (20px) → `IconMobXS` — all presets of `Icon`.
- **chevron_left** → `ChevronLeft` · **chevron_right** → `ChevronRight` · **pills** → `Pills` · **placeholder** → `Placeholder`.
- **Font style** → `FontStyle`.

The file has two component sets for each name (button ×2, Icon L ×2, …). The duplicate button set is identical apart from label font; icon duplicates hold the remaining glyphs. All glyphs are merged into one `Icon` name list (50 names).

### Intentional additions
- `Icon` — a single name-based wrapper over the extracted SVG data so every icon family shares one API; the Figma-named presets sit on top of it.

## CONTENT FUNDAMENTALS
- Language: **Russian**. Copy talks to the pet owner about the pet's health; benefits are short noun phrases (icon layer names: «Минус влага», «Вес в норме», «Почки ок», «Желудок ок», «Доставка», «Вернём деньги», «Мощный иммунитет», «Для всех возрастов», «Гипоаллергенно», «Заморозка», «Трекинг курьера на карте», «Можно стерелизованным», «Улучшаются анализы»).
- Tone: confident, pioneering, health-first («Эволюция в питании», «первыми в стране задали тренд»). Casual shorthand is acceptable in benefit labels («ок»).
- Address: "мы" for the company; the reader is addressed with "вы" / implied.
- Casing: sentence case for copy; section headers in the spec file are UPPERCASE Montserrat (spec-only, not product copy).
- Emoji: appear in the company's own description (🚀) but nowhere in the UI file. Keep them out of UI.
- Dashes: en-dash with spaces (« – ») in marketing text.

## VISUAL FOUNDATIONS
- **Colour**: one hot pink (#E80F71) carries all emphasis — CTAs, icon discs, section headings. Everything else is white, near-black (#1E1E1E / #222) and light greys. Tints: #FCE8F1 (spet-30) for soft buttons, #FFE2EF palette tint. Green #00A171 is the only semantic colour (success). Laiky swaps pink for orange #FC6B17 / #FCECE3.
- **Type**: headlines TT Chocolates Trl Bold, tight (100–106%). Body Microsoft Sans Serif Regular at 136%. Buttons/links Manrope Bold with 1.0 line-height inside controls. Desktop and mobile scales differ a lot (H1 72 → 30).
- **Spacing**: multiples of 2/4/8; published scale 8 16 24 32 40 48 56 64 80 120.
- **Corners**: 8px on buttons, 20px on info panels, full pills (800) on slider buttons, circles for icon discs and swatches.
- **Borders**: 1px inset rings (box-shadow) instead of borders — #DCDCDC rest, #C8C8C8 hover, brand on active.
- **Shadows**: one — `0 4px 16px rgba(0,0,0,.16)`, used on floating slider arrows only. Cards and buttons are flat.
- **Surfaces / cards**: flat fills, no shadow — #F0ECF0 and #D9DDE1 panels at 20px radius with 36px padding. A full-bleed #222 band hosts white-outline buttons.
- **States**: hover darkens the ring (outline) or drops white to 80% (white-outline); active rings in brand colour; disabled uses #9E9E9E text or 60% white. No press shrink, no transitions defined.
- **Backgrounds / imagery**: none in the file — no photos, gradients, textures or illustrations. Transparency is limited to white-80/white-60 on dark. No blur.
- **Icons**: filled brand-colour discs with white glyphs.

## ICONOGRAPHY
- Custom set drawn in the file, not a public library. Copied as vector path data into `components/icons/icon-data.js` (no icon font, no PNGs).
- **Benefit discs** (28): brand-filled circle + white filled glyph (cat, kidney, stomach, bowl, meat, syringe, snowflake…). Desktop art 40px, mobile art 30px; component sets at 45 (Icon L) and 35 (Icon mob M).
- **Social discs** (10): Telegram, VK, Odnoklassniki, YouTube, Dzen, Instagram, Max, WhatsApp, E-mail, TikTok.
- **Status marks** (8, Icon S 25 / Icon mob XS 20): plus, minus, star, check, check-soft, gift-soft, check-success (green tint), minus-neutral.
- **UI glyphs**: chevron_left / chevron_right (24px, currentColor), pills, placeholder.
- Disc fills use `--controls-brand-base`, so icons re-theme for laiky.
- Some slugs are descriptive guesses where the Figma layer was unnamed or grouped (`virus`, `calendar`); the `label` field keeps the Figma layer name.
- No emoji or unicode symbols as icons.

## Brand mark
The file contains **no logo**. Wherever a mark is needed, set "SUPERPET" in the display face (see `guidelines/brand-wordmark.html`). Provide the real logo to replace this.

## Caveats
- **Fonts**: TT Chocolates Trl Bold is self-hosted from `fonts/TT_Chocolates_Trial_Bold.otf` (trial file; Medium, used for spec meta lines, falls back to faux weight). Microsoft Sans Serif Regular is self-hosted from `fonts/micross.ttf`. Manrope and Montserrat load from Google Fonts.
- Button label font: the Figma component set says TT Chocolates Trl, but the placed buttons and the Typography page say Manrope — Manrope is used.
- Primary and solid-light-color buttons only define `rest` in the file. Other states fall back to rest.
- No product screens, so no UI kits or starting-point screens were built.
