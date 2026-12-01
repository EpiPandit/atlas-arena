# Model reference

> **How changes here go live:** most of this page describes Python code in the `atlasarena-model-infra` repository. Changing it needs a developer to edit the code and deploy it (kind C). The exception is the settings a run can send, which the site controls through `JOB_SETTINGS` (kind B).

This page lists the model's parameters and formulae and points to where each one lives, so that you can tell a developer exactly what to change, or read the code yourself.

All file paths on this page are in the `atlasarena-model-infra` repository unless they start with `web_app/`.

## Where the parameters are

| Group | Where it is set | How to change it |
|---|---|---|
| Prevalence and carrying capacity per species and virus | The FOI parameters CSV on S3 | Replace the file. See [FOI parameters](foi-parameters.md). |
| Predictor and population rasters | S3, `data/Raw Rasters/` and `data/Population/` | Replace a file under the same name. See [S3 data](s3-data.md). |
| Settings sent with each run | `JOB_SETTINGS` in `web_app/src/libs/jobs.js` | Edit and deploy the site. See [Model runs](model-runs.md#changing-these-settings). |
| Defaults for settings that are not sent | `src/atlasarena/config.py` | Developer |
| Algorithm hyperparameters | `MODEL_PARAMS` in `src/atlasarena/sdm/models.py` | Developer |
| The list of predictors | `src/atlasarena/data/predictors.yaml` | Developer |
| The formulae themselves | The functions named below | Developer |
| Worker size, time limits, who may sign in | `infra/` | Developer |

## Settings that can be sent with a run

These are the settings a run request may carry. The site sends only the ones in `JOB_SETTINGS`; all the others take the default shown. To change one for every run from the site, add it to `JOB_SETTINGS` under the group shown. Defaults and limits are defined in `src/atlasarena/config.py`.

### `presence_config`: cleaning the uploaded points

| Setting | Default | Meaning |
|---|---|---|
| `dedup` | `per_pixel` | `per_pixel` keeps one point per map cell, `exact` removes identical coordinates only, `none` keeps everything |
| `min_points` | 20 | Fewer usable points than this fails the run |
| `warn_below` | 50 | Fewer than this adds a warning to the run's notes |
| `max_points` | 50,000 | More than this fails the run |

### `predictors`: inputs and area

| Setting | Default | Meaning |
|---|---|---|
| `layers` | all 25 | A list of predictor names to use, for example `["bio_1", "bio_12", "elev"]` |
| `scenarios` | `Current`, `SSP2`, `SSP5` | Must include `Current` |
| `clip_buffer_deg` | 0.1 | Margin added around the points' bounding box, in degrees (0 to 20) |
| `max_aoi_pixels` | 50,000,000 | Largest area allowed, in map cells. Roughly a continent. |

### `pseudo_absence`: background points

| Setting | Default | Site sends | Meaning |
|---|---|---|---|
| `n_replicates` | 100 | 2 | Number of pseudo-absence draws, each fitted separately. Maximum 200. |
| `min_distance_km` | 100 | 0 | Minimum distance from any presence point |
| `ratio` | 1.0 | | Pseudo-absences per presence point |
| `grid_res_deg` | 0.1 | | Size of the thinning grid, in degrees |
| `max_per_cell` | 5 | | Most pseudo-absences kept per thinning cell |
| `kde_bandwidth` | 1.0 | | Bandwidth of the density estimate in environmental space |
| `kde_quantile` | 0.75 | | Density quantile that defines the species' core environment |
| `hull` | `auto` | | `convex`, `none` or `auto` (convex hull, falling back to none if it cannot be built) |

### `sdm`: distribution model

| Setting | Default | Site sends | Meaning |
|---|---|---|---|
| `models` | `rf`, `et`, `xgb`, `lgbm` | `rf`, `et` | Algorithms to fit and average |
| `cv` | 5 | 2 | Cross-validation folds |
| `feature_selection_mode` | `per_replicate` | `none` | `per_replicate` runs recursive feature elimination for each replicate |
| `feature_selection_scoring` | `accuracy` | | Score used by feature elimination |
| `test_size` | 0.25 | | Share of points held out for testing |
| `min_success_frac` | 0.8 | | The run fails if a smaller share of replicates succeeds |
| `nodata_policy` | `mask` | | Cells missing any predictor are left as no-data |

### `foi`: force of infection

| Setting | Default | Meaning |
|---|---|---|
| `enabled` | `false` | The site sets this to `true` when at least one pathogen is ticked |
| `pathogens` | none | One entry per virus: name, prevalence as a proportion, `k_min`, `k_max`. Sent by the site from the CSV. |
| `beta` | 0.0227 | Contact rate |
| `susceptible_human_prop` | 1.0 | Share of the human population that is susceptible (above 0, up to 1) |
| `n_draws` | 100 | Monte Carlo draws per cell (1 to 10,000) |
| `hotspot_percentile` | 90 | Cells at or above this percentile of FOI are hotspots |

For example, to change the contact rate and the number of draws for every run from the site, the block in `web_app/src/libs/jobs.js` would become:

```js
const JOB_SETTINGS = {
  pseudo_absence: { n_replicates: 2, min_distance_km: 0 },
  sdm: { models: ['rf', 'et'], cv: 2, feature_selection_mode: 'none' },
  seed: 42,
  foi: { beta: 0.03, n_draws: 200 },
};
```

Ask a developer to make this particular change: the site builds the `foi` group separately in `submitJob`, so the two need to be merged in the code.

### Top level

| Setting | Default | Site sends | Meaning |
|---|---|---|---|
| `seed` | random | 42 | Random seed. Recorded in `job.json` either way. |

Three settings are accepted but currently have no effect: `foi.viruses`, `foi.hotspot_scope` and `predictors.catalog`.

## Settings fixed in the Python code

### Algorithm hyperparameters

In `MODEL_PARAMS`, `src/atlasarena/sdm/models.py`. These are the values used for the published results.

| Algorithm | Hyperparameters |
|---|---|
| Random forest (`rf`) | `max_depth=6`, `max_features="sqrt"`, `max_leaf_nodes=6`, `n_estimators=25` |
| Extra trees (`et`) | scikit-learn defaults |
| XGBoost (`xgb`) | `gamma=0.4`, `learning_rate=0.01`, `min_child_weight=3`, `n_estimators=500`, `tree_method="hist"` |
| LightGBM (`lgbm`) | LightGBM defaults |

### Feature elimination

In `FeatureSelectionSettings`, `src/atlasarena/sdm/settings.py`: `step=2` (predictors removed per round) and `min_features=2`.

### Predictors

`src/atlasarena/data/predictors.yaml` lists the 25 predictors, the file each one is read from for each scenario, and their order. The order is the order of the model's features and must be the same for every scenario. Future scenarios use the IPSL-CM6A-LR climate model for 2041 to 2060 (SSP2-4.5 and SSP5-8.5).

To add, remove or swap a predictor, a developer edits this file, uploads the rasters and deploys. The labels shown on the site are in `web_app/src/config/features.json` ([Site content](site-content.md#predictor-labels-in-the-metrics-panel)).

### Population rasters

Which file is used for which scenario is set by `ATLASARENA_FOI_POPULATION_KEYS` in `infra/stacks/atlasarena_stack.py`:

```text
Current = data/Population/gpw_v4_2000.tif
SSP2    = data/Population/ssp2_2050.tif
SSP5    = data/Population/ssp5_2050.tif
```

### Operational limits

| Limit | Value | Where |
|---|---|---|
| Worker size | 2 CPUs, 4 GB memory | `infra/stacks/atlasarena_stack.py` |
| Runs at the same time | 16 CPUs in total, so about 8 runs | `infra/stacks/atlasarena_stack.py` |
| A queued run is reported as `UNKNOWN` after | 10 minutes | `src/atlasarena/api/job_status.py` |
| A running run is reported as `UNKNOWN` after | 3 hours | `src/atlasarena/api/job_status.py` |
| Sign-in session length | 8 hours | `src/atlasarena/api/settings.py` |
| Log retention | 2 weeks | `infra/stacks/atlasarena_stack.py` |

## The calculations

Each step names the function that implements it. The whole sequence is in `run_sdm_job` in `src/atlasarena/pipeline.py`.

### 1. Cleaning the presence points

`load_presence` in `src/atlasarena/io/vector.py`.

- Coordinates are taken as EPSG:4326 (longitude, latitude). A GeoJSON file that declares any other projection is refused.
- Points outside ±180° longitude or ±90° latitude are dropped.
- A file whose coordinates look swapped (latitude before longitude) is refused.
- Exact duplicates are removed, then one point is kept per predictor grid cell.

### 2. Area of interest

`compute_aoi_grid` in `src/atlasarena/preprocessing/clip.py`. The bounding box of the points, expanded by `clip_buffer_deg` on each side, limited to the predictor grid and snapped outward to whole cells.

The default margin of 0.1° is about 11 km. With the model default `min_distance_km` of 100, most of a small area is then too close to a presence point to hold pseudo-absences. The site avoids this by sending `min_distance_km: 0`. Raising one without the other can leave too few candidate locations.

### 3. Pseudo-absence candidates

`build_candidate_pool` in `src/atlasarena/preprocessing/pseudo_absence.py`.

1. All cells in the area with complete predictor values are standardised and reduced to two principal components.
2. A kernel density estimate (bandwidth `kde_bandwidth`) is fitted to the presence points in that two-dimensional environmental space.
3. The density threshold is the `kde_quantile` quantile of the density at the presence points. Presence points above the threshold form the species' environmental core.
4. Candidates are the cells that fall **outside the convex hull** of that core. If a hull cannot be built, candidates are instead the cells whose density is below the threshold.
5. Candidates closer than `min_distance_km` to any presence point are removed.

### 4. Drawing one replicate

`sample_pa_replicate` in the same file.

- The target number of pseudo-absences is `number of presence points × ratio`.
- Candidates are shuffled, at most `max_per_cell` are kept per `grid_res_deg` cell so they are spread out, and the result is trimmed at random to the target.
- Presence points are labelled 1 and pseudo-absences 0.

### 5. Fitting and predicting

`fit_replicate` in `src/atlasarena/sdm/replicate.py`, with `src/atlasarena/sdm/features.py`, `metrics.py` and `predict.py`.

For each replicate and each algorithm:

1. Predictor values are read at every point.
2. The points are split into training and test sets (`test_size`), keeping the presence to absence balance.
3. Missing predictor values are filled with the training set's mean for that predictor.
4. If feature selection is on, recursive feature elimination with cross-validation chooses the predictors.
5. The model is fitted. Accuracy, precision, recall and AUC-ROC are recorded from cross-validation and from the test set.
6. The model predicts the probability of presence for every cell, in every scenario.

### 6. Combining

- **Across algorithms**, within a replicate: the unweighted mean of the algorithms' probabilities (`fit_replicate`).
- **Across replicates**: the mean of the replicates that succeeded (`EnsembleAccumulator` in `src/atlasarena/sdm/ensemble.py`). The run fails if fewer than `min_success_frac` of them succeeded.
- A cell missing any predictor in any scenario is no-data in every output.

This is what the "Combined" model means for a custom run.

### 7. Change between scenarios

`create_diff` in `src/atlasarena/sdm/ensemble.py`:

```text
difference = probability(future scenario) − probability(Current)
```

### Force of infection

`compute_foi` and `stochastic_ir_one_draw` in `src/atlasarena/foi/montecarlo.py`.

For each cell, with `p` the probability of presence from the distribution model:

```text
K    drawn uniformly from the whole numbers floor(K_min) … ceil(K_max)   rodent carrying capacity
N_r  ~ Binomial(K, p)                                                    rodents present
I_r  ~ Binomial(N_r, prevalence)                                         infected rodents
S_h  = susceptible_human_prop × human population

draw = beta × (S_h × I_r) / (S_h + I_r)        (0 where S_h + I_r = 0)

FOI  = mean of the draws over n_draws
```

- `prevalence` is a proportion here (the CSV's percentage divided by 100).
- `p` is treated as the probability that each individual the cell could hold is present. A cell with suitability 0.4 and capacity 50 holds about 20 rodents.
- A cell with no suitability value or no population value has no FOI. It is not treated as zero.
- Population is read from the population raster for the same scenario, resampled to the model grid by bilinear interpolation.
- One FOI raster is produced for each pathogen and each scenario.

### Hotspots

`hotspot_mask` in `src/atlasarena/foi/hotspots.py`.

```text
threshold = the hotspot_percentile-th percentile of FOI over the area's cells
hotspot   = 1 where FOI ≥ threshold, otherwise 0
```

The threshold is computed separately for each species, virus and scenario, within that run's own area. A hotspot therefore means "among the highest 10% for this run", not a fixed level of FOI, and hotspot maps from different runs are not directly comparable.

### Reproducibility

`src/atlasarena/seeds.py`. Every random step takes its seed from the run's single seed, so the same inputs and seed give the same outputs. Random forest and extra trees are exactly reproducible. XGBoost and LightGBM can differ slightly between machines.

### Not used by the live system

`src/atlasarena/aggregate/` contains code to combine species into a per-virus layer and to build global summary layers (virus diversity, total FOI). No run or page uses it at present.

## The precomputed Explore layers

The layers on the Explore Models tab were produced offline by the science team and uploaded as rasters. The site and the worker do not regenerate them, and nothing on this page changes them. A change to a parameter or a formula reaches those layers only when someone recomputes and uploads them ([Map layers](map-layers.md)).

The worker code was ported from the original research notebooks, which are kept in `notebooks/`. `docs/migration-parity.md` records, stage by stage, where the port matches the notebooks and where it deliberately differs, and `docs/predictor-layer-ordering.md` describes a predictor-ordering defect in the original notebooks that the port corrects.

## Open questions for the science team

The code does not state these, so this guide does not guess:

- **The units of `beta`** (0.0227). The code calls it the contact rate and notes that the published run used this value.
- **The units of the population rasters.** The formula uses the cell value as a number of people. The rasters are resampled to the model grid by bilinear interpolation, which preserves densities but not counts.
- **The area K refers to.** The code describes `K_min` and `K_max` as carrying capacity "per cell".

If you know the answers, add them here.

## Asking for a change

When asking a developer for a kind C change, give:

1. The parameter or formula, using the names on this page.
2. The file and function named here.
3. The new value or formula.
4. Whether it should apply to staging only for testing, or to production as well.

The developer's steps are in [Deploying](deploying.md#backend-changes-kind-c).
