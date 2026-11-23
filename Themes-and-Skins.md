# Themes and skins

Runic has 12 themes. A theme is **tokens**: colours, type families, corner radius, motion, density. A **skin** is the kit those tokens are drawn with: how each page is composed and what the chrome looks like. Several themes can share a skin and differ only in tokens, and a new theme with a new skin changes the *metaphor* of the panel, not just its colours.

Pick one in **Settings → Appearance**. The font picker defaults to **Theme default**, which follows the theme's own typeface; any family you pick overrides it.

## The nine kits

| Theme | Skin | The idea | Faces |
| --- | --- | --- | --- |
| Glass | LiquidGlass | Default translucent dark glass with specular bevels and capillary quota bars. | Mona Sans, JetBrains Mono |
| Atelier | Atelier | Adaptive Swiss-Nordic architectural studio (`18px` dot-grid paper / night elevation) with a Quota Skyline overview hero, sharp `1px` spec sheets, `9999px` pill tabs, and blueprint cobalt crop-marks. | Geist, Geist Mono |
| Meridian | Meridian | Adaptive Swiss astronomical chronometer (Porcelain Enamel light / Grand Feu Midnight dark) with a 200° power-reserve sub-dial, Dauphine hand, railway gauges, and ruby pivot jewels. | Fraunces, Manrope, Geist Mono |
| Relief | Relief | Tactile neomorphic paper surfaces with sculpted recessed wells and embossed dials. | Space Grotesk, IBM Plex Mono |
| Gazette | Gazette | Adaptive WSJ / NY Times broadsheet (Morning Edition warm newsprint / Evening Edition dark newsprint) with Baskerville mastheads, Georgia numerals & italics, Archivo Narrow datelines, and crisp ink rules. | Baskerville, Georgia, Archivo Narrow |
| Sumi | Sumi | Ink on washi: hanko seals, brush-stroke gauges, an ensō for the day's average, dry-brush rules. | Shippori Mincho, Zen Kaku Gothic New |
| Blueprint | Drafting | An engineering sheet: dimensioned bars, 45° hatching, callouts, a title block. | Geist, Geist Mono |
| Departures | Departures | A split-flap board. Every reset is a departure with a gate, a time and a status. | Barlow, Barlow Condensed |
| Flight deck | FlightDeck | An avionics primary flight display. Usage is a tape; pace is the attitude indicator. | B612, B612 Mono |

System, Dark and Terminal draw with the standard kit. Previously retired themes (`retro`, `receipt`, `yantra`) migrate automatically on load (`retro` → `relief`, `receipt` → `gazette`, `yantra` → `meridian`).

<table>
<tr>
<td align="center"><img src="https://raw.githubusercontent.com/wiki/sriinnu/Runic/images/theme-liquidglass.jpg" width="240" alt="Glass, LiquidGlass skin"><br>Glass · LiquidGlass</td>
<td align="center"><img src="https://raw.githubusercontent.com/wiki/sriinnu/Runic/images/theme-atelier.jpg" width="240" alt="Atelier, daylight architectural studio skin"><br>Atelier · Light</td>
<td align="center"><img src="https://raw.githubusercontent.com/wiki/sriinnu/Runic/images/theme-atelier-dark.jpg" width="240" alt="Atelier, night elevation architectural studio skin"><br>Atelier · Dark</td>
</tr>
<tr>
<td align="center"><img src="https://raw.githubusercontent.com/wiki/sriinnu/Runic/images/theme-meridian.jpg" width="240" alt="Meridian, Grand Feu dark chronometer skin"><br>Meridian · Dark</td>
<td align="center"><img src="https://raw.githubusercontent.com/wiki/sriinnu/Runic/images/theme-meridian-light.jpg" width="240" alt="Meridian, Porcelain light chronometer skin"><br>Meridian · Light</td>
<td align="center"><img src="https://raw.githubusercontent.com/wiki/sriinnu/Runic/images/theme-relief.jpg" width="240" alt="Relief"><br>Relief</td>
</tr>
<tr>
<td align="center"><img src="https://raw.githubusercontent.com/wiki/sriinnu/Runic/images/theme-gazette.jpg" width="240" alt="Gazette, Morning Edition broadsheet skin"><br>Gazette · Light</td>
<td align="center"><img src="https://raw.githubusercontent.com/wiki/sriinnu/Runic/images/theme-gazette-dark.jpg" width="240" alt="Gazette, Evening Edition dark broadsheet skin"><br>Gazette · Dark</td>
<td align="center"><img src="https://raw.githubusercontent.com/wiki/sriinnu/Runic/images/theme-sumi.jpg" width="240" alt="Sumi"><br>Sumi</td>
</tr>
<tr>
<td align="center"><img src="https://raw.githubusercontent.com/wiki/sriinnu/Runic/images/theme-drafting.jpg" width="240" alt="Blueprint, Drafting skin"><br>Blueprint · Drafting</td>
<td align="center"><img src="https://raw.githubusercontent.com/wiki/sriinnu/Runic/images/theme-departures.jpg" width="240" alt="Departures"><br>Departures</td>
<td align="center"><img src="https://raw.githubusercontent.com/wiki/sriinnu/Runic/images/theme-flightdeck.jpg" width="240" alt="Flight deck"><br>Flight deck</td>
</tr>
</table>

Renders are from the demo seed, not real accounts.

## How a skin works

A skin is a type conforming to `RunicSkin` (`Sources/Runic/Skins/RunicSkin.swift`). It composes up to three **pages**:

- `providerPage`: the provider card (windows, balance, cost, insights).
- `frontPage`: the overview of every provider.
- `resetsPage`: windows counting down, and banked resets.

and supplies **chrome slots** the shared surfaces ask for: `panel`, `tabs`, `chip`, `actionRow`, `sectionHeader`, `note`, `footer`, `popoverChrome`, `panelInset`, `showsTabTray`, and `stageOverlay` for decoration over the whole popover.

Every slot returns `nil` for "use the standard rendering", so a skin implements only what it changes and no view in `Views/Menu/` ever branches on a theme id. A theme names its skin with `"skin"` under `style` in its JSON; the registry resolves it and falls back to the standard kit for an unknown id, so a hand-edited theme file can never blank the panel.

## Fonts

All bundled faces are SIL Open Font License, static weights only. Variable fonts silently fall back to the system face under `NSHostingView`, so they are never bundled. Faces are addressed by PostScript name (`Font.custom("ShipporiMincho-SemiBold", fixedSize:)`), and text that uses one carries `.skinFace()`, which clears the font design a monospaced font pick would otherwise push through the whole panel. Provenance for every file is in `Sources/Runic/Resources/Fonts/FONT_PROVENANCE.md`.

## Writing your own

You can add a theme as data: drop a JSON file in `~/Library/Application Support/Runic/Themes/` with `"skin": "standard"` (or any bundled skin) and your own colours. A new skin is code; see [[Contributing]].
