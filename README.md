# osint-notebooks

Notebooks and scripts for open-source research: environmental crime, maritime activity and supply chains. The repository holds code and methodology only — no datasets, no personal data and no credentials.

**Reading versions.** GitHub shows notebooks as static pages and drops interactive maps. The same notebooks without the code, with working maps, are at [gubanov-research.github.io/osint-notebooks](https://gubanov-research.github.io/osint-notebooks/). They are built from the saved notebooks with nbconvert into `docs/`.

## Contents

| Notebook | What it does |
|---|---|
| `00_env_check.ipynb` | Checks the Python environment (geospatial stack) and access to Google Earth Engine |
| `03_ndvi_kumtor.ipynb` | Summer NDVI around the Kumtor gold mine (Kyrgyzstan), 2018–2026: Sentinel-2 L2A/L1C and Landsat 8/9, cloud and snow masking, near-mine vs control ring, change maps, change by distance, timelapse |
| `04_gfw_events.ipynb` | One year of a vessel's activity from the Global Fishing Watch API: all GFW identities linked to an IMO number, fishing, encounter, loitering, port-visit and AIS-gap events, event table, timeline, static and interactive maps, cross-check with GFW vessel insights. Run for a squid jigger on the Combined IUU Vessel List (IMO 8524973), December 2025 – November 2026 |

Notebooks write figures and cached tables to `outputs/` next to them; that folder is not tracked.

## Environment

Conda environment from [conda-forge](https://conda-forge.org/):

```
conda create -n osint -c conda-forge python=3.12 pandas geopandas shapely rasterio folium geemap earthengine-api matplotlib cartopy jupyterlab requests httpx pyarrow openpyxl
conda activate osint
earthengine authenticate
```

Earth Engine also needs a Google Cloud project registered for Earth Engine. Notebooks read its ID from the `EE_PROJECT` environment variable, which is set outside the repository:

```
conda env config vars set EE_PROJECT=<project-id> -n osint
```

(for a Jupyter kernel started without conda activation, add `EE_PROJECT` to the `env` block of its `kernel.json`).

The Global Fishing Watch API needs a free account and an access token ([GFW APIs](https://globalfishingwatch.org/our-apis/)). Notebooks read it from the `GFW_API_ACCESS_TOKEN` environment variable or from a `GFW_API_ACCESS_TOKEN=...` line in a `.env` file next to them; `.env` is ignored by git. GFW data are licensed CC BY-NC 4.0.

## Data and credentials

Raw data, exports and anything about people stay outside this repository (see `.gitignore`). API tokens are read from environment variables, never committed. Notebook outputs contain no local file paths.
