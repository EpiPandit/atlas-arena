# Troubleshooting

Find the symptom, then follow the checks in order.

## My change is not showing

| What you changed | Check |
|---|---|
| FOI parameters CSV | Reload the page. Open the [public address of the CSV](https://atlasarena-data.s3.us-west-2.amazonaws.com/data/FOI/FOI_params_processed.csv) to confirm S3 has your version. Check the file name and folder are exactly `data/FOI/FOI_params_processed.csv`. |
| A map layer replaced under the same name | Browsers keep layers for up to an hour. Wait, or hard reload (Ctrl+Shift+R, Cmd+Shift+R on a Mac). |
| A new map layer | It needs a `layers` entry in the catalog, and that change needs to be deployed. |
| Catalog, page text or labels | Check the **Actions** tab on GitHub: did the run for your branch finish with a green tick? Are you looking at the right site? A merge into `staging` changes staging only. |
| Something on production | Has `staging` been merged into `main`? See [Deploying](deploying.md#releasing-to-production). |

## The site is blank or shows an error after a catalog change

A layer in `catalog.json` refers to a virus, species, time frame or model key that is not defined. This stops every page, not only Explore.

1. **If it is on staging:** open your pull request's **Files changed** tab and check every `virus`, `species`, `time_frame` and `model` value in the layers you added against the keys in those blocks. Look for typos, capitals and a missing entry. Fix it with a new edit and merge.
2. **If you cannot find it quickly, or it is on production:** revert the pull request ([Deploying](deploying.md#undoing-a-website-change)) to restore the site, then investigate.

If instead the deploy failed with a red cross in the **Actions** tab, the site was not changed at all. The usual cause is invalid JSON: a missing or extra comma, or a missing quotation mark. Open the failed run to see the line number.

## A virus or species is missing from the Explore lists

- It appears only if at least one of its layers is enabled. Check its layers do not all have `"enabled": false`.
- Check the layers' `virus` and `species` values match its key exactly.
- A species appears in the species list only for viruses it has layers for. Select that virus, or "All (combined)".

## A virus or species is missing from the Run Models tab

That tab is driven by the FOI parameters CSV, not the catalog.

- Is there at least one row for it in the CSV?
- Is `Species` blank or `unknown` on its rows? Those rows are ignored.
- Is `Virus` blank? Those rows are ignored.
- Does a value on the row contain a comma? That shifts the columns. See [FOI parameters](foi-parameters.md#rules-for-a-valid-file).

## The same virus is listed twice on the Run Models tab

Two spellings exist in the CSV, for example a different capital letter or a trailing space. Make them identical.

## The Run Models tab asks for a value I thought was in the CSV

- **Prevalence:** every row for that species and virus has `NA` or a blank prevalence.
- **K:** the **first** row for that species has `NA` or a blank in `K_min` or `K_max`. The site reads K from the first row only.

## "Couldn't load species list" on the Run Models tab

The site could not download the CSV. Open the [public address of the CSV](https://atlasarena-data.s3.us-west-2.amazonaws.com/data/FOI/FOI_params_processed.csv):

- **Access Denied or Not Found:** the file is missing or was uploaded under a different name or folder. Upload it again to `data/FOI/FOI_params_processed.csv`.
- **It opens:** reload the site. If the error stays, ask a developer to check the bucket's sharing (CORS) settings.

## A layer does not draw

1. Open `https://atlasarena-data.s3.us-west-2.amazonaws.com/cogs/<path>` using the layer's `path` from the catalog. Access Denied means the file is not there under that exact name. Names are case-sensitive.
2. Check the file is a Cloud Optimized GeoTIFF in EPSG:4326 with one band ([Map layers](map-layers.md#check-the-result)).
3. Check its values. Cells equal to 0 are transparent for probability and FOI layers. A layer whose values are all far below its range looks almost invisible.

## A layer is drawn in one solid dark colour

Its values are above the range. For FOI layers, raise the virus's `foi_range` in the catalog. If no-data cells are drawn as a solid block, the raster's no-data value was not converted to NaN ([Map layers](map-layers.md#converting-a-raster-to-a-cog)).

## An FOI layer looks pale or empty

The virus's `foi_range` maximum is too high for the values in the raster, or the virus has no `foi_range` and the default of 0 to 0.05 does not suit it. Adjust it in the [catalog](catalog.md#change-the-foi-legend-range-for-a-virus).

## "Show Delta" is missing or does nothing

- Only species with `difference` layers have a delta. Today those are the six original Junin, Machupo and Guanarito species.
- If it stopped working after a time frame was renamed, see [Names the code depends on](catalog.md#names-the-code-depends-on).

## "About the virus" is greyed out

No Markdown file with `layout: virus` has a `name` exactly equal to the virus's name in the catalog. See [Site content](site-content.md#virus-species-and-publication-pages).

## Sign-in fails

| Message | Cause |
|---|---|
| "This Google account is not on the AtlasArena allowlist." | Sign-in is restricted and this account is not allowed. See [Deploying](deploying.md#who-can-sign-in-and-run-models). |
| Sign-in is refused straight away, or returns to the wrong place | The site's address is not in `allowed_return_origins` for that environment. A developer must add it and deploy the backend. |
| No sign-in button at all | The site was built without an API address. Check the repository variables in [Deploying](deploying.md#repository-settings-the-deploy-needs). |

A session lasts 8 hours, after which the user signs in again.

## A run fails

The site shows the worker's error message. Common ones:

| Message contains | Meaning | What to do |
|---|---|---|
| `Only N usable presence points after cleaning` | After removing invalid points and keeping one per map cell, fewer than 20 remain | Upload more points, spread over more cells |
| `Coordinates look transposed` | Latitude and longitude are swapped | Write coordinates as longitude, then latitude |
| `only EPSG:4326 / CRS84 is accepted` | The file declares a different projection | Reproject the points to EPSG:4326 before uploading |
| `Only Point/MultiPoint geometries are supported` | The file contains lines or polygons | Export points only |
| `AOITooLarge` | The points span an area of more than 50 million cells | Split the data by region, or ask a developer about the limit |
| `AOITooSmall` | The points cover too small an area to model | Use points spread over a wider area |
| `Candidate pool is empty` | No location qualifies as a pseudo-absence | Usually an area too small for the distance setting. See [Model reference](model-reference.md#2-area-of-interest). |
| `TooManyFailedReplicates` | Too many replicates failed, often because a training split contained only presences or only absences | Upload more points |
| `MissingLayer`, or an error naming a `.tif` file | A predictor or population raster is missing from the data bucket or cannot be read | Check `data/Raw Rasters/` and `data/Population/` ([S3 data](s3-data.md)) |
| A message about `prevalence`, `k_min` or `k_max` when submitting | A value from the CSV is out of range | Fix the CSV ([FOI parameters](foi-parameters.md#rules-for-a-valid-file)) |

For anything else, read the worker log ([Model runs](model-runs.md#investigating-a-failed-run)).

## A run shows as failed, but the results exist

A run with no status update for more than three hours is reported as `UNKNOWN`, which the site shows as failed and stops checking. If the worker then finishes, the results are still written. Open the run's link again later (`…/explore#job=<job id>`): if the results exist, they load.

This only happens with settings much heavier than the site's defaults.

## A run stays "Queued"

Runs wait for a free worker. About eight can run at once. A run still queued after ten minutes is reported as failed; submit it again. If it keeps happening, ask a developer to check AWS Batch.

## "Results not available yet" on a shared link

The run has not finished, the job id in the link is wrong, or the link was made on the other site. A run submitted on staging can only be opened on staging, and likewise for production.

## Previous jobs have disappeared

The "Previous jobs" list is stored in the browser, per account, and holds the latest 50. It is not shared between browsers or computers, and clearing the browser's site data removes it. The runs themselves still exist; anyone who kept a link can open them.

---

## Known limitations

These were found while writing this guide. They are how the system behaves today, not mistakes you have made.

**Explore page**

- The lists of viruses, species, scenarios and algorithms are always alphabetical. Their order cannot be configured.
- The starting climate scenario is always "Current" and cannot be configured.
- The species distribution legend always shows the tick labels 0, 0.5, 1 (or -1, 0, 1 for delta), whatever range is set in the catalog.
- The legend's colour bar blends only the lightest and darkest colours of a ramp, while the map uses all five, so the two match only approximately.
- Only Junin, Machupo and Guanarito have an "About the virus" write-up.
- The pop-up help texts for the virus, species and model filters are placeholders.

**Run Models**

- The "Model" list on the form has no effect. Runs always use the algorithms in `JOB_SETTINGS`.
- The site runs fast settings (2 replicates, 2 algorithms), not the published method. See [Model runs](model-runs.md#the-settings-the-site-sends).
- A run's status changes only at the start and the end. There is no progress indicator.
- The site reads K from the first CSV row of a species; the worker's fallback reader averages it. See [FOI parameters](foi-parameters.md#two-readers-one-difference).
- There is no check of the CSV before upload. A malformed file takes effect at once on both sites.

**Content**

- The `sub_title` in `home.md` is not displayed.
- `data.md` is not shown on any page.
- The team members' LinkedIn and Twitter links are generic placeholders.

**Backend**

- The run settings `foi.viruses`, `foi.hotspot_scope` and `predictors.catalog` are accepted but ignored.
- The code that aggregates species into per-virus and global layers is not used by any run.
- Job results are kept indefinitely. Nothing deletes old runs.
- The units of `beta` and of the population rasters are not stated in the code. See [Model reference](model-reference.md#open-questions-for-the-science-team).

**Operations**

- Staging and production share one data bucket, so S3 changes cannot be previewed on staging first.
- The backend is deployed by hand. There is no automatic deploy for `atlasarena-model-infra`.
- Production has not yet been released through the current deploy workflow. See [Deploying](deploying.md#releasing-to-production).

**Documentation in `atlasarena-model-infra`**

Some statements in that repository's own documents are out of date. Where they disagree with this guide, this guide reflects the code:

- Its `README.md` uses the bucket names `s3://atlasarena` and `s3://atlasarena-results`. The live buckets are `atlasarena-data` and `atlasarena-<env>-jobs`.
- It says the CSV fallback will be removed "once the web app sends pathogens". The web app already sends them.
- It gives FOI output names as `…_FOI_<scenario>`. The files are written in lowercase: `…_foi_current.tif`.
- Its list of output files omits `metrics_summary.csv`, `feature_importances_summary.csv` and the difference rasters.
- `docs/api-design.md` says one image serves the worker and the API. They are now separate.
