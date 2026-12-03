# Changelog

## Versioning policy

JS (`package.json`) and Dart (`flutter/pubspec.yaml`) share one version and one git tag (`vX.Y.Z`).

| change | bump |
|---|---|
| Add, remove or rename an enum value (state, kind, pattern, banner): exhaustive Dart `switch` and TS `never` checks stop compiling | major |
| Remove or rename a prop or export; change what `size` means | major |
| Change pixels (any fixture diff, reviewed in the PR) | minor |
| Fix that does not change any fixture | patch |

Apps that cache rasterised pins must include the package version in their image key, so a pixel change never reuses a stale image.

## 1.3.0

- Pixels: `closed` pins are fully opaque (`#E0B450` @ 1.00, was 0.50). At half opacity the map showed through the pin and it was hard to read. `planned` and `maintenance` stay muted.

## 1.2.1

- Export: per-state pin colours, `STATE_COLORS` (JS, frozen `{ fill, opacity }` per state) and `pinStateColors` (Dart), for things drawn beside the pin such as zoomed-out map dots. Derived from the drawing tables, so they always match the artwork. No fixture changes.

## 1.2.0

- Pixels: available pins use the logo green `#0B5A15` (from `images/new_logo.png`), was `#70AD47`.
- Pixels: collection points use the same green (was purple `#7C4DAF`); the house icon is the only difference from a station.

## 1.1.0

- Pixels: status badges move to the upper-right shoulder, clear of the logo arrowhead.
  - `closed`: the clock is replaced by a bare **Zz** (no disc), larger, dark strokes with a white halo.
  - `maintenance`: the X disc is larger (r16, was r10).
  - Closed and maintenance now differ by shape (open glyph vs disc), not only by colour.
- Fix: the canvas grows on whichever side the badge sits (it assumed the left side).

- Security: frame colours are copied with a plain index loop over the first 3 entries. Each caller field is read once, and no methods are called on caller objects, so an overridden `filter`/`slice` or a getter can no longer smuggle markup into the SVG.
- Pixels: colours after the 3rd entry are no longer considered, even when earlier entries are invalid (fixture `invalid-colours`).
- Docs: the README examples use an own-entry status map, put the DPR in the key, and cache in-flight installs per key with removal on failure. Enum additions are now classed as major.

## 1.0.0

Breaking: the package is now pure presentation. Props go in and artwork comes out. The app decides everything else.

- **Removed** (now the app's job): `resolvePin`, status fallbacks (unknown state now throws instead of drawing as available), `pinImageKey`, `pinZ`, `pinDataUrl`, `PinSpec`/`fromJson`/`pinSvgFromJson`, `VIEWBOX`, `DEFAULTS`, and the `frameWidth`/`bannerPosition`/`bannerScale`/`badgePosition`/`badgeRadius` options. Banner rules are also gone: SOON is no longer forced onto planned pins, and NEW/PROMO are no longer blocked on other states.
- **API:** `pinSvg({state, kind, frame?, banner?, size?})`; React `<MapPin … aria-label? />`; Dart `pinSvg(...)`, `MapPin(...)`, `pinPng(..., pixelRatio)`. All enums are typed, and banner values are lowercase.
- **Size:** `size` is the height of an unframed pin, from pole tip to head tip. The default is 34, which makes the head 1.15× the shipped `ucoflag.png`. The canvas is cropped to the artwork, and its bottom edge is the pole tip.
- **Artwork:**
  - The partner frame is 7u wide. Stripes are drawn as dashed bands, so the SVG has no `clipPath` and no ids.
  - Maintenance keeps the kind icon and shows an X badge.
  - The clock badge strokes are thicker (2.5u).
  - The closed fill is muted to `#E0B450` @ 0.50.
  - Banners are drawn as vector strokes with no font dependency. They sit low and leave the pole tip visible.
- **Safety:** only `#RRGGBB` colours are drawn. Enum lookups use own properties only. NaN size throws; other sizes are clamped to 8..512. Exported constants are frozen.
- **Flutter:** `pinPng` follows `size × pixelRatio` and disposes of the picture and image on every path.
- **Tests:** the committed fixtures are the oracle (`node verify.mjs`; `--update` to accept). There is a Dart byte-parity test, a PNG-dimension test, and CI.

## 0.1.0

Initial package.
