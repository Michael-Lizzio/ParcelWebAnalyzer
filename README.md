# Parcel Web Analyzer

Parcel Web Analyzer is a geospatial web application for exploring residential areas based on the places and amenities that matter to you. It combines an uploaded parcel dataset with OpenStreetMap data to compare locations on an interactive map. The current prototype was developed using Seattle-area parcels; the longer-term goal is to help home seekers and real estate professionals find both the right location and the right home.

## What it does today

- Loads a parcel layer and displays its extent on a Mapbox map.
- Lets you draw an area of interest and retrieves nearby OpenStreetMap amenities through the Overpass API.
- Lets you set and prioritize proximity requirements, including amenities you want nearby or farther away.
- Scores and maps parcels based on those requirements, with counts available for inspection.
- Exports scored parcels as GeoJSON or a zipped Shapefile.

The backend uses Python, Flask, GeoPandas, and Shapely. The frontend uses JavaScript, Mapbox GL JS, and Mapbox Draw.

## Run locally

You need Python, a Mapbox access token, an internet connection, and a parcel dataset to upload. A parcel dataset is not included in the current repository. GeoPackage (`.gpkg`), GeoJSON, and zipped Shapefile uploads are supported. If using a Shapefile, include its companion files in the zip.

From the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r src/requirements.txt
export MAPBOX_TOKEN="your_mapbox_access_token"
python -m src.run
```

Open the local address printed by Flask, normally `http://127.0.0.1:5000/`. On Windows, activate the virtual environment with `.venv\Scripts\activate` and set `MAPBOX_TOKEN` using your shell's environment-variable syntax. You can also put `MAPBOX_TOKEN` in a local `.env` file; keep that file and any credentials out of version control.

This starts Flask's development server in debug mode and is intended for local development, not a production deployment. Uploaded data and requirements are saved under `src/data/parcels/` on the machine running the app.

## How to use it

1. Upload a parcel layer and draw an area within its extent.
2. Analyze the selection to load parcels and OpenStreetMap amenities.
3. Add and reorder requirement groups, choosing amenity types and distances.
4. Process the requirements to view scores and inspect parcels, then export the results if needed.

Requirements are weighted by priority. The scoring process counts matching amenities within a radius of each parcel, adds or subtracts counts according to the selected requirement, and normalizes scores across the selected parcels. A high score means a parcel matches the chosen proximity criteria; it does not establish that a home is available or suitable overall.

## Current limitations

- Distances use straight-line buffers, not routes along streets or actual travel times.
- Scoring currently uses a projection chosen for the Seattle area, so distances elsewhere may be inaccurate.
- Results depend on the completeness of OpenStreetMap and the parcel dataset supplied by the user. Large datasets may also be slow to process.
- Price, listing availability, flood risk, and other factors outside the selected proximity requirements are not currently part of the score.

## Plans

I want to build on the existing analysis with an AI-guided search experience that asks follow-up questions and helps people find areas that fit their preferences. Other potential work includes route-based distances, more geographic criteria, housing or apartment listings, saved searches, and subscription workflows for individuals and real estate professionals. These are plans, not features of the current prototype.

## License

MIT. See [LICENSE](LICENSE).
