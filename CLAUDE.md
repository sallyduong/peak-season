# Peak Season

Single-file web app (`index.html`, ~100 KB, no build step, no dependencies). Pick a contiguous-US state and a month; see what is in season as a weekly calendar.

## What it does
- Categories: Fruit, Vegetables (herbs included), Flowers (cut flowers only), and FYI (pollen, ticks, mosquitoes, daylight).
- Two layers: Local Season (green, by climate region) and Grocery Peak (light blue, national).
- Phases: Starting, Peak, Winding down. The legend doubles as a filter, and the calendar header has the same filter.
- Top card: watercolor basket (produce only) plus a jar of in-season cut flowers. Both react to the cursor.
- "Peaking now" feed above the calendar. FYI tiles: pollen/ticks/mosquitoes combined, and a daylight tile with a month chart.
- Calendar: Daylight row first, then Fruit, Vegetables, Flowers, then the FYI rows. Shows last week, this week and the next 2 weeks, or a full month when a later month is picked. Fruit, Vegetables and Flowers sections collapse.
- A later month drives everything: basket, jar, "Peaking" feed, FYI tiles and calendar. It shows anything in season at any point in that month.

## Code map (all in index.html)
- `ITEMS`: produce with `g` (grocery month range) and `r` (per-region local ranges). Flowers are generated from `FLOWERS` plus `FL_SHIFT`.
- 10 climate regions map from 48 states. `phaseAt` returns 0 out, 1 starting, 2 peak, 3 winding down.
- Icons: `ICONS` (produce), `HEAD` and `FL_ART` (flower heads), `bouquetArt`, `BASKET`. Shared SVG filters `WC_FILTER` and `CR_FILTER`.
- FYI: `FYI_WIN`, `fyiLevel`, `fyiNextStart`. Daylight is calculated with NOAA formulas in `sunDay`, using one point per state in `GEO`.
- Rendering: `render()`, `renderBasket`, `renderBouquet`, `renderFeed`. Cursor repel is the `.m` groups plus the pointer handlers in `start()`.

## Caveats
- All season, pollen, tick and mosquito data are unverified regional estimates written from general knowledge. The page says so. Replacing them with extension-office sources is a good next step.
- Daylight can be off by a few minutes in large states.
- The Local/Grocery chips and phase filters do not affect FYI rows.

## Design
Midnight forest background (`#0F1F17`), flat dark green cards, white crayon basket lines, watercolor icons.

## Testing notes
Playwright with system Chrome (`--no-sandbox`), fake the date with `page.clock.install`, and wait 4s or more because CSS animations run in real time.
