# Custom model runs

> **How changes here go live:** the settings the site sends with each run are in this repository (edit and deploy). The model itself is in `atlasarena-model-infra` (developer). The parameter table is on S3 (immediate).

This page explains what happens when someone uses the **Run Models** tab, which settings are used, what comes out, and how to investigate a run.

## What a user does

1. **Signs in** with Google. Running models, following a run and the list of previous jobs all need sign-in. Everything else on the site is public.
2. **Uploads presence points** for one species as a GeoJSON file.
3. **Confirms the species.** The site tries to detect it from the file (see [FOI parameters](foi-parameters.md#automatic-species-detection)).
4. **Chooses pathogens.** The viruses listed for that species in the FOI parameters CSV are offered. If the CSV has no prevalence or no K for one of them, the user types a value.
5. **Runs the model.** The run happens on the server, so the user can close the browser and come back.

When the run finishes the results appear on the map, with a model metrics panel and a download button. The page address then contains the job id (`#job=3f9a1c0b7e2d`), and **anyone with that link can view the results without signing in**.

### Rules for the uploaded file

| Rule | Checked by |
|---|---|
| A GeoJSON `FeatureCollection` | The site, before upload |
| Every feature is a `Point` or `MultiPoint` | The site |
| At least 20 features | The site |
| Coordinates are longitude then latitude, in EPSG:4326 | The worker |
| At least 20 points remain after cleaning | The worker |
| No more than 50,000 points | The worker |

The worker cleans the points before modelling: it drops points outside valid longitude and latitude, and keeps **one point per map cell** (about 4.6 km at the equator). A file with 25 points clustered in a few cells can therefore fail with "too few points" even though it passed the site's check.

Problems found by the worker show as a **failed run**, not as an error on upload.

## The settings the site sends

The site sends the same fixed settings with every run. They are in `JOB_SETTINGS` in `web_app/src/libs/jobs.js`:

```js
const JOB_SETTINGS = {
  pseudo_absence: { n_replicates: 2, min_distance_km: 0 },
  sdm: { models: ['rf', 'et'], cv: 2, feature_selection_mode: 'none' },
  seed: 42,
};
```

These are deliberately **fast settings**, so that a run finishes in a few minutes. They are much lighter than the model's own defaults, which reproduce the published method and take hours:

| Setting | Sent by the site | Model default | Meaning |
|---|---|---|---|
| `n_replicates` | 2 | 100 | Pseudo-absence replicates, each a separate model fit |
| `min_distance_km` | 0 | 100 | Minimum distance of a pseudo-absence from any presence point |
| `models` | `rf`, `et` | `rf`, `et`, `xgb`, `lgbm` | Algorithms: random forest, extra trees, XGBoost, LightGBM |
| `cv` | 2 | 5 | Cross-validation folds |
| `feature_selection_mode` | `none` | `per_replicate` | Whether to select predictors by recursive feature elimination |
| `seed` | 42 | random | Random seed. A fixed seed means the same upload gives the same result. |

Everything not listed is left at the model default. See [Model reference](model-reference.md) for the full list.

**Results from the Run Models tab are therefore quick estimates, not equivalent to the precomputed layers on the Explore Models tab.**

### Changing these settings

Edit `JOB_SETTINGS` in `web_app/src/libs/jobs.js` on GitHub and merge (kind B). For example, for ten replicates and all four algorithms:

```js
const JOB_SETTINGS = {
  pseudo_absence: { n_replicates: 10, min_distance_km: 0 },
  sdm: { models: ['rf', 'et', 'xgb', 'lgbm'], cv: 2, feature_selection_mode: 'none' },
  seed: 42,
};
```

Before raising them, bear in mind:

- **Run time grows quickly.** Time scales with replicates × algorithms, and feature selection multiplies it again.
- **A run that takes more than three hours is reported as failed** on the site, even if it later finishes. See [Troubleshooting](troubleshooting.md#a-run-shows-as-failed-but-the-results-exist).
- The worker has 2 CPUs and 4 GB of memory. Larger jobs may need more, which is a developer change.
- If you add `xgb` or `lgbm`, also add friendly names for them to `METRICS_MODEL_NAMES` in `web_app/src/config/constants/constants.explore.js`, otherwise the metrics panel shows the raw codes.
- To add other settings, use the names in [Model reference](model-reference.md#settings-that-can-be-sent-with-a-run). An unknown name makes every run fail.

Test on staging with a real presence file before releasing.

### The "Model" list on the form

Step 4 of the Run Models form has a "Model" list. **It has no effect at present.** Whatever is chosen, the run uses the algorithms in `JOB_SETTINGS`.

### Force of infection values

For each pathogen the user ticks, the site sends the virus name, the mean prevalence as a proportion, and the K range, all taken from the FOI parameters CSV or typed by the user. If no pathogen is ticked, force of infection is not computed. See [FOI parameters](foi-parameters.md).

## What the worker does

1. Reads and cleans the presence points.
2. Works out the area of interest: the bounding box of the points plus a 0.1° margin.
3. Reads the 25 predictor layers for Current, SSP2 and SSP5 over that area from `data/Raw Rasters/`.
4. Builds a pool of candidate pseudo-absence locations.
5. For each replicate: draws pseudo-absences, trains each algorithm, and predicts probability of presence for every cell in each scenario.
6. Averages the predictions across algorithms and replicates.
7. Writes the distribution rasters and the difference rasters (future minus current).
8. If pathogens were sent: reads the population rasters and computes force of infection and hotspots for each pathogen and scenario.
9. Writes `result.json` last. Its presence means the run succeeded.

The calculations are described in [Model reference](model-reference.md).

## Run statuses

| Status | Meaning | Shown on the site as |
|---|---|---|
| `SUBMITTED` | Accepted, waiting for a worker | Queued |
| `RUNNING` | The worker has started | Running |
| `SUCCEEDED` | Finished; results are available | Ready |
| `FAILED` | The worker stopped with an error | Failed |
| `UNKNOWN` | No update for too long: 10 minutes while queued, or 3 hours while running | Failed |

The status changes only at the start and the end of a run. There is no progress percentage.

## Output files

Each run writes to `jobs/<job id>/` in the environment's jobs bucket (`atlasarena-dev-jobs` for staging, `atlasarena-prod-jobs` for production). `<species>` is the species name in lowercase with underscores.

| File | Contents |
|---|---|
| `<species>_Current.tif`, `<species>_SSP2.tif`, `<species>_SSP5.tif` | Probability of presence, 0 to 1 |
| `<species>_diff_SSP2_minus_current.tif`, `<species>_diff_SSP5_minus_current.tif` | Change in probability, future minus current |
| `<species>__<virus>_foi_<scenario>.tif` | Force of infection for one pathogen and scenario |
| `<species>__<virus>_hotspots_<scenario>.tif` | Hotspot mask: 1 where FOI is in the top 10% of the area, 0 elsewhere, 255 for no data |
| `metrics.csv` | Accuracy, precision, recall and AUC-ROC for every algorithm and replicate, for cross-validation and the held-out test set |
| `metrics_summary.csv` | The mean and standard deviation of those metrics per algorithm |
| `feature_importances_summary.csv` | Mean and standard deviation of each predictor's importance, per algorithm |
| `job.json` | The full record of the run: every setting, the seed and the software version. Enough to reproduce it. |
| `result.json` | List of rasters, point and replicate counts, and notes |

The rasters are 32-bit float Cloud Optimized GeoTIFFs with -9999 as no-data. The hotspot rasters are downloaded with the results but not drawn on the map.

The **Download results** button gives a zip of all the rasters and the three CSV files.

### Reading `result.json`

Open `https://atlasarena-prod-jobs.s3.us-west-2.amazonaws.com/jobs/<job id>/result.json` (or `atlasarena-dev-jobs` for staging) in a browser. Useful fields:

| Field | Meaning |
|---|---|
| `n_presence` | Points used after cleaning |
| `n_replicates_completed`, `n_replicates_attempted` | How many replicates succeeded |
| `candidate_pool_size` | Size of the pseudo-absence candidate pool |
| `failures` | Replicates that failed, with reasons |
| `notes` | A plain-language log: how many points were dropped and why, the size of the area, and any force of infection inputs that were skipped |

## Investigating a failed run

1. **Read the error on the site.** A failed run shows the error message from the worker, such as `InvalidPresence: Only 12 usable presence points after cleaning (25 submitted); at least 20 are required.`
2. **Check the common causes** in [Troubleshooting](troubleshooting.md#a-run-fails).
3. **Read the logs** if the message is not enough. In the AWS console, open **CloudWatch**, then **Log groups**, and choose `/atlasarena-prod/worker` (or `/atlasarena-dev/worker`). Logs are kept for two weeks. Search for the job id.

## Re-running

Results of a finished run never change. To use new inputs or settings, submit a new run, which gets a new job id.

- After changing the **FOI CSV**: reload the page and submit again.
- After replacing a **predictor or population raster** under the same name: submit again.
- After changing **`JOB_SETTINGS`**: wait for the deploy, reload and submit again.

With the same upload, the same inputs and the same seed, a run gives the same result.

## Related

- [FOI parameters](foi-parameters.md)
- [Model reference](model-reference.md)
- [Troubleshooting](troubleshooting.md)
