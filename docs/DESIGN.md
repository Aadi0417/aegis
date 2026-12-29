# AEGIS · Citizen warning reader

Phase 0 design specification | Contract v1 | SDG 13

A resident should be able to identify who issued a message, where and when it applies, and what the issuer says to do. Keep that message in view while the resident changes a shift or explores an exercise area. No account required.

The challenge PDF governs judging. Use PRD §§8–11 for content and behavior, with the new M01–M12 ownership split. These are planned interfaces. See [integration handoff](design/HANDOFF.md) and [checkpoint](design/PROGRESS.md).

## Reading order and identity

Use a compact AEGIS wordmark beside a thin polygon outline with a single location dot. Repeat that outline for selection on the map. Reserve filled triangles and exclamation marks for issuer-defined attention and severe states. Pair each with verbatim text. Unknown gets an outlined circle. Never translate severity into a score or rank different agencies by color.

1. Skip link, place selector and language switch. Keep mode visible through scrolling and on sheets.
2. Mode strip with clock and connection status. Drill has an explicit Exit. Saved copies retain their original mode.
3. Heading, issuer, verbatim severity and instructions, validity, named area, revision and source link when available. Render inert text in its original language.
4. PERSONAL CONTEXT separates local findings from the source. Show area, timing and reasons in that order. Link to preparation and the source record.
5. Keep navigation clear of content and device safe areas. Move focus to the new heading on route changes.

## Tokens

Use CSS custom properties under :root, mapped to Tailwind utilities by A. Values below are defaults at 16px root. Use rem for type and spacing.

|Property|Value|Use|
|---|---|---|
|--canvas / --surface|#F5F7F6 / #FFFFFF|Page and reading surface|
|--ink / --muted|#172B32 / #435961|Body and metadata on light backgrounds|
|--brand|#103B46|Underlined links, map outlines, white-on-teal primary action|
|--danger|#B42318|Source-defined severe marker or invalid input on white|
|--exercise / --exercise-ink|#FFF1CB / #604100|Striped drill ribbon and label|
|--edge / --rule|#687C80 / #D8E1DF|Control boundaries and decorative separators|
|--focus|#005FCC|3px outer ring with 2px white gap on light surfaces, white ring on dark|
|--space-1 through --space-8|4px × index|8px icon gap, 16px fields, 24px sections, 32px desktop gutters|
|--radius-control / --radius-sheet|8px / 16px|Inputs and sheet top corners|
|--transition|140ms ease-out|Disclosure and sheet entry only|

Use system-ui with locally available Inter and Noto Sans Telugu, then sans-serif. Page title 28/36 bold, section 22/32 semibold, body 18/28 regular, labels 16/24 semibold, metadata 14/22. For Telugu use at least 1.6 line height. Use tabular numerals for time. Allow instructions, labels and buttons to wrap. Icons use a 24px view box, 2px strokes and adjacent labels. Hide redundant icons from assistive technology.

## Layout

|Viewport|Composition|
|---|---|
|320–767px|16px gutters, one column, full-width primary action. Four bottom links Home, Map, Prepare, Settings. Reserve actual nav height plus safe inset. Map 40dvh with 240px minimum, area list below. Stack comparisons on one time scale.|
|768–1023px|24px gutters, top navigation, collapsible 280px area list beside the map. Collapse to stacked view when text needs more room. Two comparison columns where each has 320px.|
|1024px and up|Centered 1280px maximum, 32px gutters, 24px gap. Reading pane 5/12 and map 7/12 on detail, with shared selection. Other reading pages cap at 68ch. Drill uses a shared bulletin above equal columns.|

Use flat sections and thin rules. Keep one primary action per task. At 200% zoom reflow by available width. Switch fixed navigation to normal flow when height is constrained. All actions have at least 44×44px hit areas. Disable animation for reduced motion. Never flash or auto-pan.

## Route plan

|Path|Content and action|
|---|---|
|/|Place, check status, provider priority or latest issue, validity, relevance, Open bulletin. Separate links to Alerts, Start drill and Weather.|
|/places|Search Khammam (tg-khm), Hyderabad (tg-hyd), Visakhapatnam (ap-vtz). Confirm manually or request GPS on tap. Denial keeps search usable. Unsupported places offer the official portal and a new search.|
|/alerts|Active and upcoming before archive. Filter by hazard and status. Include issuer and time on every row. Retain conflicting sources separately.|
|/alerts/:id|Show the selected source in its mode and region, preparation link, map, history and changes. Resolve by scoped identity. Require reselection if ambiguous.|
|/map|Mode watermark, timestamp, north, scale, precision, legend, layer toggles, zoom and reset. Selecting a shape or list entry opens the same detail.|
|/weather|MODEL FORECAST on a separate page. Approximate reference point, provider, grid scale, retrieval time, hourly temperature °C, humidity % and precipitation mm with definitions. Table precedes optional plot. Null means unavailable.|
|/prepare|Source instructions first, reviewed tasks with local checkboxes and Clear. Keep Read separate from completion and optional consent.|
|/settings|Language, text size, optional circumstances, edit/reset, Remember on this device off by default, confirm deletion. Speech only when supported and enabled.|
|/drill|SIMULATED DRILL, frozen time, Exit, hazard selector, bulletin, comparison, Why and Reset. Exit clears exercise state and returns home.|
|/coordinator · P1|Protected entry, exercise revision, refresh time, aggregates. Suppress all counts below five.|
|/replay · P2|HISTORICAL REPLAY, archive attribution, dated playback, text positions. Pause at gaps. No acknowledgement.|

Keep gated routes out of P0 navigation. Clear selection, layers, timers and pending reads on mode changes. Ignore late responses from previous scopes. Only show OFFICIAL BULLETIN for verified records. Never place weather behind an exercise or replay.

## The comparison

Freeze 10 May 2026 at 12:30 IST. Show Khammam, AEGIS exercise, Exercise A, revision 1 and the original instruction once above both people. Draw a shared 12:00–18:00 IST axis with the 12:00–16:00 window outlined. Hatch the intersection and print the minutes in text.

|Preset|Shift IST|Visible result|
|---|---|---|
|A|13:00–15:00|120 min overlap · entire shift|
|B|16:00–18:00|0 min overlap · shift starts when the window ends|

Use the same fixture point and cooling answer for both. Offer labelled time inputs beside draggable handles. Calculate on full timestamps with an exclusive end. Missing shift shows unknown, reversed endpoints show an inline error. Toggle limited cooling to change only the self-reported reason. Zero describes only this shift. Reset restores both presets and clock. Keep the source immutable.

For Hyderabad flood, use Inside, Edge and Outside pin presets plus ground floor. At an edge or when accuracy straddles it, say uncertain. Never infer depth. For Visakhapatnam cyclone, switch revision 1 to 2 at [83.35,17.7]. Show inside then outside, announce the revision and clear Read. Compare both people against the same selected revision. Never infer wind radius or safety.

Draw only supplied geometry over a local grid, then selection outline, device-local point and focus ring. Convert longitude-first GeoJSON at the Leaflet boundary. Fit only on explicit selection. With no polygon show named scope and list. Manual place alone gives area-level context. Keep exact points and profiles out of requests, URLs, logs and analytics.

## Evidence for review

Test keyboard-only use, Telugu wrapping, screen-reader order, 320px and 200% zoom. Record comprehension and time with actual sample size. Target 80% finding the action within 20 seconds. Measure 30 switches for p95 under 200ms, cold versus warm bytes and requests, cached launch under two seconds. Defer map loading until requested. These are targets.

For the three-minute walkthrough show the source and shift comparison by 1:15, flood and cyclone by 1:40, Telugu and saved reload by 2:00, network privacy by 2:25, then measured results, region expansion and limitations. Keep a labelled recording of the tested release as backup.
