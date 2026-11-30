# FAQ

Short answers to common tasks. Each links to the full instructions.

Changes are one of three kinds ([overview](README.md#the-one-thing-to-know-first)):

- **A. S3 only:** upload a file; live immediately on both sites.
- **B. Edit and deploy:** edit a file on GitHub and merge; live on staging in minutes, on production after a release.
- **C. Developer:** needs a code change and a manual deploy.

## Explore page

### How do I set which viruses and species show when the Explore page first loads?

**Kind B.** Edit the `defaults` block at the end of `web_app/src/config/catalog.json`.

```json
"defaults": {
  "virus": "junin_virus",
  "species": ["calomys_musculinus", "calomys_laucha"],
  "model": "combined",
  "show_sdm": true,
  "show_foi": true
}
```

Use keys, not display names. `"virus": null` means "All (combined)". An empty species list `[]` selects every species of that virus. The starting climate scenario is always "Current". [Details](catalog.md#defaults)

### How do I add a new virus to the Explore page?

**Kind A then B.**

1. Upload its raster layers to `cogs/` in the data bucket. [Map layers](map-layers.md)
2. In `catalog.json`, add the virus to `viruses` and add one `layers` entry per raster. [Catalog](catalog.md#add-a-virus)

The virus appears once it has at least one enabled layer.

### How do I add a new species?

The same as a virus: upload its rasters, add it to `species` in `catalog.json`, and add its `layers` entries. If it has no associated virus, use `"virus": "unassigned"`. [Catalog](catalog.md#add-a-species)

### How do I hide or remove a virus, a species or a single layer?

**Kind B.** Add `"enabled": false` to the layer entries you want hidden. A virus or species disappears from the lists once none of its layers is enabled. [Catalog](catalog.md#hide-a-layer-a-species-or-a-virus)

### How do I rename a virus or species?

**Kind B.** Change its `name` in `catalog.json`, not its key. For a virus with an "About the virus" write-up, change the `name` in its Markdown file to match exactly. [Catalog](catalog.md#rename-a-virus-or-a-species)

### How do I change the order of the viruses or species in the lists?

You cannot. The lists are always alphabetical by display name.

### How do I upload a new map layer?

**Kind A then B.** Convert it to a Cloud Optimized GeoTIFF in EPSG:4326 with NaN as no-data, upload it under `cogs/`, then add a `layers` entry in `catalog.json`. [Map layers](map-layers.md)

### How do I update an existing map layer?

Upload the new file under a **new name** and change the layer's `path` in the catalog. This lets you check it on staging first. Replacing a file under the same name also works but changes both sites at once and can take an hour to show. [Map layers](map-layers.md#replacing-or-removing-a-layer)

### How do I change a layer's colour?

**Kind B.** Set `color` on the species (for distribution layers) or the virus (for FOI layers) in `catalog.json`. Allowed values: `default`, `red`, `orange`, `yellow`, `green`, `teal`, `blue`, `cyan`, `purple`, `pink`. [Catalog](catalog.md#colour-names)

### How do I change the FOI legend range for a virus?

**Kind B.** Set `foi_range` on the virus in `catalog.json`, for example `"foi_range": [0, 0.25]`. [Catalog](catalog.md#change-the-foi-legend-range-for-a-virus)

### How do I add an "About the virus" write-up?

**Kind B.** Add a Markdown file to `web_app/public/markdown/` with `layout: virus` and a `name` exactly equal to the virus's name in the catalog. [Site content](site-content.md#virus-species-and-publication-pages)

## Run Models tab

### How do I change the prevalence or carrying capacity (K) for a species?

**Kind A.** Edit `data/FOI/FOI_params_processed.csv` and upload it to the data bucket. Prevalence is in percent. Change K on every row of the species. [FOI parameters](foi-parameters.md)

### How do I add a new study's prevalence?

**Kind A.** Add one row to the CSV with the same species and virus spelling. The site uses the mean of all rows for that pair. [FOI parameters](foi-parameters.md#add-a-new-study-for-an-existing-species-and-virus)

### How do I add a virus or species to the Run Models tab?

**Kind A.** Add rows to the CSV. A species appears once it has a row; a virus appears as a pathogen for each species it has a row with. [FOI parameters](foi-parameters.md#worked-examples)

To give the new virus its own name, colour and legend range in results, also add it to `viruses` in `catalog.json`. [Details](foi-parameters.md#making-the-new-virus-look-right-in-results)

### Do I need to re-run anything after changing the CSV?

No. Nothing runs automatically. New runs use the new values; finished runs and the precomputed Explore layers do not change.

### How do I change how many replicates or which algorithms a custom run uses?

**Kind B.** Edit `JOB_SETTINGS` in `web_app/src/libs/jobs.js`. The site currently sends fast settings: 2 replicates, random forest and extra trees, 2 cross-validation folds, no feature selection. Heavier settings make runs much slower. [Model runs](model-runs.md#changing-these-settings)

### Why does the "Model" list on the Run Models form make no difference?

It is not connected to the run at present. Runs always use the algorithms in `JOB_SETTINGS`. [Model runs](model-runs.md#the-model-list-on-the-form)

### How do I find out why a run failed?

The site shows the worker's error message. Compare it with the [list of common errors](troubleshooting.md#a-run-fails). For more detail, read the worker log in CloudWatch. [Model runs](model-runs.md#investigating-a-failed-run)

### Where are a run's results stored?

In the jobs bucket for that site, under `jobs/<job id>/`: `atlasarena-prod-jobs` for production and `atlasarena-dev-jobs` for staging. They are kept indefinitely and are public to anyone with the job id. [Model runs](model-runs.md#output-files)

## The model

### How do I change model hyperparameters?

**Kind C.** They are in `MODEL_PARAMS` in `src/atlasarena/sdm/models.py` in `atlasarena-model-infra`. A developer edits and deploys. [Model reference](model-reference.md#algorithm-hyperparameters)

### How do I change the FOI formula?

**Kind C.** It is in `compute_foi` in `src/atlasarena/foi/montecarlo.py`. [Model reference](model-reference.md#force-of-infection)

### How do I change the contact rate (beta)?

The default, 0.0227, is `BETA_DEFAULT` in `src/atlasarena/foi/settings.py` (**kind C**). It can also be sent with each run from the site, which needs a small code change in `web_app/src/libs/jobs.js`. [Model reference](model-reference.md#foi-force-of-infection)

### How do I replace a predictor or population raster?

**Kind A**, if the file keeps the same name and grid: upload it over the old one in `data/Raw Rasters/` or `data/Population/`. New runs use it. Adding, removing or renaming a predictor is **kind C**. [S3 data](s3-data.md#dataraw-rasters)

### Do the Explore layers update when I change a parameter?

No. They are precomputed files. To change them, recompute the rasters and upload them. [Model reference](model-reference.md#the-precomputed-explore-layers)

## Site text

### How do I change the text on the Home, About, Methodology or Resources pages?

**Kind B.** Edit the matching Markdown file in `web_app/public/markdown/` (`home.md`, `about.md`, `methodology.md`, `resources.md`). [Site content](site-content.md#markdown-pages)

### How do I change a label, button or hint on the Explore page?

**Kind B.** Edit the text in `web_app/src/config/constants/constants.explore.js`. [Site content](site-content.md#labels-and-short-text)

### How do I add or change a team member?

**Kind B.** Edit `TEAM` in `web_app/src/config/constants/constants.about.js`, and upload a photo to `web_app/public/assets/img/`. [Site content](site-content.md#team-members)

### How do I add a publication to the Resources page?

**Kind B.** Add a Markdown file with `layout: publications` to `web_app/public/markdown/`. [Site content](site-content.md#virus-species-and-publication-pages)

### How do I change the labels or units of predictors in the model metrics panel?

**Kind B.** Edit `web_app/src/config/features.json`. [Site content](site-content.md#predictor-labels-in-the-metrics-panel)

## Publishing and access

### What is the difference between staging and production?

Staging (`https://d1liif11zpcab8.cloudfront.net`) is the preview site, built from the `staging` branch. Production (`https://atlas-arena.org`) is the public site, built from `main`. They share the data bucket, so S3 changes reach both at once. [Deploying](deploying.md#the-two-sites)

### How do I preview a change before it reaches production?

Kind B changes: merge into `staging` and look at the staging site. Kind A changes cannot be previewed, because both sites read the same files; for map layers, upload under a new name and point only staging's catalog at it. [Deploying](deploying.md#website-changes-kind-b)

### How do I release staging to production?

Open a pull request from `staging` into `main` and merge it. [Deploying](deploying.md#releasing-to-production)

### Why isn't my change showing up?

See the [checklist](troubleshooting.md#my-change-is-not-showing). The usual reasons: the deploy has not finished, you are looking at the other site, or a replaced map layer is still cached by the browser.

### How do I undo a bad change?

- **S3 file:** restore the previous version. [S3 data](s3-data.md#how-to-undo-a-change)
- **Website change:** revert the pull request on GitHub. [Deploying](deploying.md#undoing-a-website-change)

### The site is broken after I edited the catalog. What do I do?

Revert the pull request to restore the site, then find the layer that refers to a key that does not exist. [Troubleshooting](troubleshooting.md#the-site-is-blank-or-shows-an-error-after-a-catalog-change)

### Who can sign in and run models, and how do I change that?

At present anyone with a Google account. Restricting it to named people or organisations is **kind C**: a setting in `infra/app.py` in `atlasarena-model-infra`. [Deploying](deploying.md#who-can-sign-in-and-run-models)

### What access do I need?

An AWS login that can upload to `atlasarena-data` for kind A changes, and write access to this GitHub repository for kind B. [Deploying](deploying.md#access-summary)
