# S3 data

> **How changes here go live:** immediately. Files in the data bucket are read directly by the website and by the model worker. There is no deploy step and **no staging preview**: staging and production share this bucket.

This page describes every bucket and folder, what you may change in each, and how to upload, check and undo a change using the AWS console.

## The buckets

| Bucket | What it holds | Who writes to it |
|---|---|---|
| `atlasarena-data` | Shared inputs: FOI parameters, map layers, model inputs | **You** |
| `atlasarena-dev-jobs` | Results of custom runs submitted from staging | The system only |
| `atlasarena-prod-jobs` | Results of custom runs submitted from production | The system only |

All three are in the `us-west-2` (Oregon) region. You only ever upload to `atlasarena-data`.

## What is in `atlasarena-data`

| Folder or file | Public? | Read by | You may… |
|---|---|---|---|
| `data/FOI/FOI_params_processed.csv` | Yes | The Run Models tab | Replace it at any time. See [FOI parameters](foi-parameters.md). |
| `cogs/` | Yes | The Explore tab | Add new files freely. Replace or delete with care (see below). See [Map layers](map-layers.md). |
| `data/Raw Rasters/Current/`, `SSP2/`, `SSP5/` | No | The model worker | Replace a file **under the same name**. Adding or renaming needs a developer. |
| `data/Population/` | No | The model worker (FOI) | Replace a file **under the same name**. |
| `data/Presence_data/` | No | Nothing automatic | Add, replace or delete freely. These are reference files for people to download. |
| `data/Processed/`, `data/PA_data/`, `data/FOI/_aligned_inputs/` | No | Nothing in the live system | Leave alone. These are outputs of the original research notebooks, kept for comparison. |

Only two things in this bucket are public: the FOI CSV and everything under `cogs/`. A file uploaded anywhere else cannot be read by the website.

### `data/FOI/FOI_params_processed.csv`

The species, virus, prevalence and carrying-capacity table. The Run Models tab downloads it each time the page loads and uses it to build the species list, the pathogen checkboxes and the values sent with each run.

- The file name and location are fixed. A file with a different name is ignored.
- A replaced file is picked up the next time someone loads or reloads the page.
- Results of runs that already finished do not change. Only new runs use the new values.

Full details and examples: [FOI parameters](foi-parameters.md).

### `cogs/`

The precomputed map layers shown on the Explore tab. Each file is a Cloud Optimized GeoTIFF. The layout today is:

| Location | Contents | Example |
|---|---|---|
| `cogs/sdm/` | Species distribution layers | `sdm/necromys_lasiurus_ssp2.tif` |
| `cogs/foi/` | Force of infection layers | `foi/apodemus_agrarius__orthohantavirus_seoulense_ssp5.tif` |
| `cogs/` (top level) | The original Junin, Machupo and Guanarito layers, including per-algorithm and delta layers | `j_cm_s5_lgbm_pp.tif` |

A file here does nothing on its own. It appears on the map only when a `layers` entry in `catalog.json` points at it. See [Catalog](catalog.md).

**Be careful replacing or deleting.**

- Never delete or rename a file that `catalog.json` still points at. That layer will silently stop drawing on both sites.
- Replacing a file under the same name works, but browsers may keep showing the old version for up to an hour (see [Caching](#caching)).
- The safest way to update a layer is to upload it under a **new name** and then change the `path` in the catalog. That way staging can show the new layer while production still shows the old one.

### `data/Raw Rasters/`

The 25 predictor layers used by every custom model run, in three folders: `Current`, `SSP2` and `SSP5`. Each folder holds the same 25 variables:

- `bio_1` to `bio_19`: WorldClim 2.1 bioclimatic variables at 2.5 arc-minutes
- `elev`: elevation
- `lu_crop`, `lu_othr`, `lu_past`, `lu_secd`, `lu_urbn`: land use

The exact file name expected for each one is fixed in `src/atlasarena/data/predictors.yaml` in the `atlasarena-model-infra` repository. For example, `bio_1` is `Current/wc2.1_2.5m_bio_1.tif` for current conditions.

- You may replace a file with a new version **if it keeps the same name and the same grid** (same extent, resolution and projection as the others). The next model run uses it.
- All 25 layers in all three scenarios must share one pixel grid. A file on a different grid, or a missing file, makes every model run fail.
- Adding a predictor, removing one or renaming a file is a kind C change: `predictors.yaml` is built into the worker. See [Model reference](model-reference.md).
- After replacing any file here, ask a developer to run the catalog check in the [command-line appendix](cli-appendix.md). It confirms every file exists and shares one grid.

### `data/Population/`

Human population rasters used to compute force of infection:

| File | Used for scenario |
|---|---|
| `gpw_v4_2000.tif` | Current |
| `ssp2_2050.tif` | SSP2 |
| `ssp5_2050.tif` | SSP5 |

- You may replace a file under the same name. The next model run uses it.
- If the Current file is missing, runs that include force of infection are rejected. If a future-scenario file is missing, FOI for that scenario is skipped and the rest of the run continues.
- Using different file names needs a developer (the names are set in `infra/stacks/atlasarena_stack.py`).

The worker resamples these onto the model grid by bilinear interpolation. The code does not state the units it expects; see the open questions in [Model reference](model-reference.md#open-questions-for-the-science-team).

### `data/Presence_data/`

Reference presence files, one per species, named like `apodemus_flavicollis_(melchior_1834)_presence.geojson`. Nothing reads these automatically. They are there for people to download and upload through the Run Models tab. You can add, replace or remove them freely.

## What is in the jobs buckets

You never upload here, but it helps to know the layout when checking a run. Each run gets a 12-character id such as `3f9a1c0b7e2d`.

| Location | Public? | Contents |
|---|---|---|
| `jobs/<job id>/` | Yes | The run's rasters, statistics and `result.json` |
| `_control/<job id>/presence.geojson` | Yes | The points the user uploaded |
| `_control/<job id>/status.json` | No | Status, error message and the submitter's email |
| `_control/<job id>/request.json` | No | The full request, including settings |

Nothing is ever deleted automatically. Anyone who has a job id can read that job's results and uploaded points, without signing in. See [Model runs](model-runs.md) for the files in each job folder.

## How to upload or replace a file

1. Sign in to the [AWS console](https://console.aws.amazon.com/) and open **S3**.
2. Open the `atlasarena-data` bucket and browse to the folder (for example `data` then `FOI`).
3. Before replacing a file, **download the current one** as a backup: tick it and choose **Download**.
4. Choose **Upload**, then **Add files**, and pick your file. The file name on your computer becomes the name in S3, so rename it first if needed. Names are case-sensitive.
5. For map layers in `cogs/` only, expand **Properties** at the bottom of the upload screen and set the metadata described in [Map layers](map-layers.md#upload-settings).
6. Choose **Upload** and wait for the green "Upload succeeded" banner.

Do not change the **Permissions** settings during upload. Public access is controlled by the bucket's policy, not per file.

## How to check a change worked

- **FOI CSV:** open the site, go to Explore, then Run Models, and reload the page. Check the species list and pathogen checkboxes. You can also open `https://atlasarena-data.s3.us-west-2.amazonaws.com/data/FOI/FOI_params_processed.csv` in a browser to see exactly what the site receives.
- **Map layers:** a public layer can be opened directly at `https://atlasarena-data.s3.us-west-2.amazonaws.com/cogs/<path>`. If the browser offers a download, the file is in place and public.
- **Predictors and population:** submit a small test run from the staging site.

## How to undo a change

The data bucket keeps every previous version of every file.

1. In the S3 console, browse to the folder and turn on the **Show versions** switch above the file list.
2. Find the file. Each upload appears as a separate row with its date. The top row is the current version.
3. Tick the version you want back and choose **Download**.
4. Turn **Show versions** off and upload the downloaded file again under the correct name.

Uploading the old copy again is the safest way to roll back, because it never removes anything.

## Caching

| File | How quickly a replacement shows |
|---|---|
| FOI CSV | On the next page load. The site always checks for a newer copy. |
| Map layers in `cogs/` | Up to the **Cache-Control** time set when the file was uploaded, normally one hour. A new file under a new name shows as soon as the catalog points at it. |
| Predictors and population | On the next model run. |

If a replaced map layer still looks old, wait an hour or do a hard reload (Ctrl+Shift+R, or Cmd+Shift+R on a Mac).

## Things that do not happen automatically

- **Uploading a file never starts a model run.** Models run only when someone uses the Run Models tab.
- **The precomputed Explore layers are never recalculated.** Changing the FOI CSV or a predictor does not update the layers in `cogs/`. To change those, produce new rasters and upload them.
- **Finished custom runs are never recalculated.** To see the effect of new inputs, submit a new run.
