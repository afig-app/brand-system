# Afig brand system

The logo, the tape symbol and the icon of Afig, the free physical assessment software by Actuar, with their construction, their usage rules and every file ready to download.

`index.html` is the brand system page (in Portuguese), live at https://afig-app.github.io/brand-system/.

## The idea

Everything starts with a measuring tape. Rolled up, the tape draws an "a"; stretched out, it is the ruler that shows progress.

The logo is "afig" in letters, in one color. The tape stays beside it, never in place of a letter.

## Structure

```
.
├── index.html      Brand system page
├── logo/           "afig" in letters. The main logo
├── logo-icon/      The plate beside "afig"
├── logo-campaign/  The tape in color beside "afig", for campaigns
├── symbol/         The tape alone, and the tape stretched flat
├── icon/           The red plate and the onyx plate, and the favicons
└── sheet/          The brand construction sheet
```

### logo/ · "afig" in letters

| File | Use |
|---|---|
| `afig-logo-black` | On light backgrounds. Site, menu, screens and reports. **Default.** |
| `afig-logo-white` | On dark backgrounds. |

### logo-icon/ · the plate beside "afig"

| File | Use |
|---|---|
| `afig-logo-icon-red-on-light` | Red plate, name in black. |
| `afig-logo-icon-red-on-dark` | Red plate, name in white. |
| `afig-logo-icon-onyx-on-light` | Onyx plate with the tape in color, name in black. |

### logo-campaign/ · the campaign signature

| File | Use |
|---|---|
| `afig-logo-campaign-on-dark` | Tape in color, name in white. **Preferred.** |
| `afig-logo-campaign-on-light` | Tape in color, name in black. The yellow end nearly disappears on light (1.07:1). |

For campaign pieces only: site opening, video, posts, t-shirts. Everywhere else, use the plate.

### symbol/ · the tape alone

| File | Use |
|---|---|
| `afig-symbol-color` | The eight colors, in order. Campaign pieces. |
| `afig-symbol-white` | White tape with red ticks. On dark backgrounds. |
| `afig-symbol-black` | Black tape with light ticks. On light backgrounds. |
| `afig-symbol-one-color-black` | Flat, no gloss. Stamp, embroidery, engraving and cutting. |
| `afig-symbol-one-color-white` | The same, in white. |
| `afig-tape-flat` | The tape stretched flat: eight colors, sixty ticks. SVG and PNG only. |

The symbol does not replace a letter.

### icon/ · the plate

| File | Use |
|---|---|
| `afig-icon-red` | App and profile picture. **Default.** |
| `afig-icon-onyx` | The alternative, with the tape in color. |
| `favicon.ico` | 16 to 64 px, red. |
| `favicon/afig-favicon-{red,onyx}-{120,60,40,32,20,16}.png` | The same drawing and the same ruler at every size. |

Every piece comes in SVG, PNG (transparent background) and PDF, unless noted.

### sheet/

`afig-brand-construction` (SVG and PDF): the measures of the symbol, the alignment of the logo, the clear space, the minimum sizes and the colors. Version 1, December 2026.

## Where the files come from

The SVG and PDF files are the official vectors, unchanged, renamed in English. The PNG files are renders of those vectors.

The campaign signature puts two official vectors side by side, the tape in color and the logo, with the height and the gap of the plate. It is not on the construction sheet yet.

Two things were generated for this repository and are not part of the official set: `afig-tape-flat`, redrawn from the measures and the drawing on the construction sheet, and the favicon PNGs, which are straight reductions of the icon vectors.

## The tape

Measures are in tape widths (`L`).

| | |
|---|---|
| Size | 8.5 L long by 1 L wide |
| Colors | 8, one per assessment step, always in the same order |
| Divisions | 64, 8 per color. Ticks from the 3rd to the 62nd |
| Major tick | Every 4, 40% of the width |
| Minor tick | 22% of the width |
| Thickness | 8% of the width |
| Turn in space | 24° forward and 30° sideways |
| Loop | Radius 1.22 L, starting at 1.06 L |
| Foot | Radius 0.44 L |

## Colors

| Name | Hex | Use |
|---|---|---|
| Brand | `#DF231A` | The plate of the icon, actions, highlights |
| Ink | `#0A0A0C` | The logo and text on light backgrounds |
| Red | `#FF2A1C` | Tape, 1st step |
| Coral | `#FF6A52` | Tape, 2nd step |
| Violet | `#7B2CF0` | Tape, 3rd step |
| Blue | `#0F74FF` | Tape, 4th step |
| Cyan | `#0CC4FF` | Tape, 5th step |
| Green | `#1ED60A` | Tape, 6th step |
| Lime | `#9CF000` | Tape, 7th step |
| Yellow | `#FFEF00` | Tape, 8th step |

White on brand red measures 4.78:1 (AA). Brand red on the light background (`#F1F2F4`) measures 4.27:1 and on the dark background (`#08080A`) 4.19:1: large text only.

## Rules

- The logo is "afig" whole, in letters. Never put the tape in place of the "a".
- The logo has one color, black or white. The dot of the "i" follows it.
- Never retype the name in another typeface. Use the file.
- Do not rotate, squash or recolor. The eight colors of the tape exist together and in order.
- No glow, shadow or outline around the icon.
- Clear space: one and a half times the stem of the "f" on every side (marked as a proposal on the sheet).
- Minimum sizes: 20 px high for the logo, 32 px high for the logo with icon, 40 px for the tape symbol alone, 16 px for the icon on the plate.
- Campaign signature: always in color, dark background preferred, tape at least 48 px high. Never with the black, white or one-color tape.
- On the site and in the menu, only the logo in letters. The icon takes its place only when the menu is collapsed.
- At most two tapes per screen: progress and the measure. Numbers on the tape only when it is a real measure.

## Voice

The promise is "Software para Avaliação Física grátis, fácil, ilimitado ;)". Use the whole sentence, with the ;) at the end. The tone is direct, good-humored and precise.

## Typography

Actuar Bold for headings and values, Geist for everything else. The page uses Geist for headings too, because the Actuar typeface is not in this repository.

## Download

The whole kit in one file: [afig-brand-kit.zip](https://github.com/afig-app/brand-system/releases/latest/download/afig-brand-kit.zip). It is rebuilt on every change to `main`.

## Brand systems of the group

- actuar.group: https://actuar-group.github.io/brand-system/
- Actuar: https://actuar.github.io/brand-system/
- Toletus: https://toletus.github.io/brand-system/
- Ediz: https://edizeducation.github.io/brand-system/
- FácilFit: https://facilfit.github.io/brand-system/
- Pague.lá: https://paguela.github.io/brand-system/
- trei.no: https://trei-no.github.io/brand-system/
- Tickou: https://tickou-app.github.io/brand-system/
