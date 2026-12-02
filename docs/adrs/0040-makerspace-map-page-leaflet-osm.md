# 0040: Makerspace page in its own folder, with Leaflet and live OpenStreetMap tiles

Status: **Accepted** (2026-12-02).

## Context
Idea 0006 produced a wide table of makerspaces with CNC routers. The user asked for a local HTML page
with list and OpenStreetMap map side by side plus filters, "like in Triathlonium", in its own folder.

## Decision
- New folder `makerspaces/`, independent of the 3D viewer and the build model.
- Leaflet 1.9.4 (the version Triathlonium uses) is **copied into the folder**; no npm, no CDN.
- Data is a plain script (`daten.js`, loaded with `<script src>`), because `fetch` fails on `file://`.
- Tiles come live from `tile.openstreetmap.org` with visible attribution and no prefetching.
- No static fallback image (unlike Triathlonium): without tiles the list and the pins still work.

## Consequences
- OSM tiles need internet, and OSM may refuse requests without a referrer, which is what `file://`
  sends. The page must then point to `python3 -m http.server`.
- The data exists twice: `daten.js` and the dated table in `Einkaufsliste.md`. Change both together.
