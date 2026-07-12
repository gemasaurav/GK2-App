# (GK)² — Geographical Knowledge for Kids

An interactive geography web app for ages 12–17: a rotating globe landing screen,
a searchable World Atlas (40 countries with flags, real maps, national symbols,
leaders, and tourist highlights), and an India Spotlight covering all 28 states
and 8 union territories.

## Live demo
Enable **GitHub Pages** (see steps below) and this section will link to:
`https://YOUR-USERNAME.github.io/REPO-NAME/`

## Run it locally
Just open `index.html` in any modern browser. An internet connection is needed
for two things: Google Fonts, and the world map data (loaded from a public CDN)
used for the "Position in the World" and "Country Outline" maps.

## Credits
- Design & Developed by **100,000,000,000**
- Concept given by **Kumar Gaurav**

## Notes for future editing
- All country data lives in the `COUNTRIES` array near the top of the `<script>` block in `index.html`.
- All India state/UT data lives in the `INDIA_STATES` array.
- Flags load from a public flag CDN by ISO country code.
- World/country maps render at runtime using d3-geo + topojson + world-atlas boundary data (CDN).
