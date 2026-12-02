# Plant Flowering Web GIS

An interactive web map for exploring mapped parcels and their expected plant flowering periods. The project combines parcel geometries from a shapefile with species and flowering information from an Excel workbook.

## Live demo

[Open the GitHub Pages map](https://mohamedchandoul71-blip.github.io/plant-flowering-web-gis/)

The Pages workflow builds the map data from the source spreadsheet and shapefile before publishing the static site.

## Features

- Interactive map built with [Leaflet](https://leafletjs.com/) and [OpenStreetMap](https://www.openstreetmap.org/).
- Date filtering based on the selected month.
- Plant/species filtering.
- Plant-specific map colours and a generated legend.
- Parcel popups with available species and flowering information.
- Optional distance filter around the map centre or a point selected on the map.
- Build-time data audit for parcel-ID matching and area calculations.

## Data pipeline

`build_data.js` reads the Excel workbook and shapefile, normalizes parcel identifiers, joins flowering attributes to spatial features, and writes:

- `parcels.json` — GeoJSON consumed by the browser map.
- `data-audit.json` — summary diagnostics, including unmatched and duplicate parcel IDs.

The generated files are build outputs and are not required to be committed to the source repository when using the included GitHub Pages workflow.

## Run locally

### Requirements

- Node.js 18 or newer
- npm
- The source Excel workbook and complete shapefile sidecar files
- Internet access for Leaflet and OpenStreetMap assets

### Steps

```bash
git clone https://github.com/mohamedchandoul71-blip/plant-flowering-web-gis.git
cd plant-flowering-web-gis
npm install
npm run build-data
npm start
```

Then open [http://localhost:3000](http://localhost:3000).

Do not open `index.html` directly through a `file://` URL: the page fetches the generated `parcels.json` file over HTTP.

## Source data files

Keep these source files in the repository root:

- `base de données.xlsx`
- `Localisation1.shp`
- `Localisation1.shx`
- `Localisation1.dbf`
- `Localisation1.prj` (recommended)
- Other shapefile sidecar files, if supplied

The builder uses the worksheet named `flori` when available; otherwise it uses the first worksheet. It recognizes common variants of parcel-ID, species, dominant-species, and flowering-period column names. If the source workbook uses different headings, review the aliases in `build_data.js`.

## Important interpretation notes

- The date selector filters by **month**, not by exact daily flowering observations.
- Flowering periods represent information in the source spreadsheet; they are not live field observations.
- The radius filter uses the centre of each feature's bounding box as an approximation. It does not test whether a parcel polygon intersects the radius circle.
- Multiple map features can share one parcel ID, so feature count and unique parcel count may differ.
- When source area is missing or zero, the builder estimates area from polygon geometry and marks the value as geometry-derived. Validate estimates before using them for operational decisions.
- Review `data-audit.json` after each data build, especially unmatched IDs, duplicate spreadsheet IDs, and estimated areas.

## Deployment

The workflow in `.github/workflows/deploy-pages.yml` runs on pushes to `main` and manual dispatch. It installs dependencies, generates and validates the GeoJSON and audit report, then publishes the static map to GitHub Pages.

For a Node.js server deployment, run `npm install`, `npm run build-data`, and `npm start`. The Express server exposes the map, generated data, audit report, and health endpoint; it does not serve the source workbook or shapefile files.

## Technologies

- JavaScript (Node.js)
- Express
- Leaflet
- OpenStreetMap
- Shapefile
- SheetJS (`xlsx`)
- GitHub Actions and GitHub Pages

## Author

**Mohamed Chandoul** · [GitHub](https://github.com/mohamedchandoul71-blip) · [LinkedIn](https://www.linkedin.com/in/mohamed-chandoul-1a3a5832a/)
