# 1910 Domesday map viewer

A static web page that shows a 1910 Valuation Office record plan over today's map (OpenStreetMap or Esri satellite imagery), with fade and swipe comparison and an alignment mode for adding control points. Part of the research project "Long-term land value growth: From 1910 Domesday to today" (Thies Lindenthal, Department of Land Economy, University of Cambridge).

## Files

- `index.html`: the page. Leaflet 1.9.4 is loaded from cdnjs; there is no build step.
- `georef.json`: the sheet's metadata, control points (scan pixel ↔ latitude/longitude) and the neat-line used to hide the sheet margins. Pixel coordinates refer to the full-resolution scan (`pixel_width` × `pixel_height`), whatever the size of the image actually served.
- `georef.json` → `sheets`: further plans shown above the main one, here the 1:1250 quarter sheets IR 127/2/529–534. Each is a photograph rectified to its neat-line (north up), placed by the lat/lng of three corners (`nw`, `ne`, `sw`). The corners come from the XLVII.3 alignment: XLVII.3 NW and SW are quarters of its neat-line; XLVII.2 is the same sheet shifted one sheet width west, so its placement is provisional until it has control points of its own. The images sit in `sheets/` (not committed).
- The scan image is **not** in this repository. `georef.json` names it in `"image"`, either as a path next to the page or as a full URL (e.g. a Dropbox link ending in `raw=1`). Taking the image down takes the plan off the page without touching the repository.

## Using it

Open `index.html` directly, or serve the folder (`python3 -m http.server`) to have the page read `georef.json`. Opened from disk, it falls back to the copy of the georeference embedded in `index.html` (`DEFAULT_GEOREF`); keep the two in sync.

As a submodule of a website:

```
git submodule add git@github.com:thies/domesday-1910-viewer.git maps/domesday-1910
```

## Alignment

"Align plan…" splits the screen: click a feature on the scan, then the same feature on today's map. Three pairs fix the position, more give an error estimate. Pairs are kept in the browser until "Download georef.json"; commit the downloaded file here to publish them. Edits saved in a browser are dropped once a newer `georef.json` is published.

## Credits

Plan: The National Archives, IR 127/2/314 (OS 25-inch Cambridgeshire Sheet XLVII.3, 2nd edition 1903). Street map © OpenStreetMap contributors. Imagery © Esri, Maxar, Earthstar Geographics and the GIS User Community.
