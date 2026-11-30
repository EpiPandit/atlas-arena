# AtlasArena admin guide

This guide is for the scientists and site admins who look after AtlasArena. It explains what you can change, where each thing lives, and the exact steps to change it, without needing a developer for most tasks.

If you have a specific task in mind, start with the [FAQ](faq.md).

## The one thing to know first

Every change falls into one of three kinds. Which kind it is decides how you make it and how long it takes to show up.

| Kind | How you make the change | Goes live | Who can do it |
|---|---|---|---|
| **A. S3 only** | Upload or replace a file in the `atlasarena-data` bucket | Immediately, on the next page load or the next model run | Anyone with write access to the bucket |
| **B. Edit and deploy** | Edit a file in this repository on GitHub and merge it | A few minutes after merging: first on staging, then on production | Anyone with write access to this repository |
| **C. Developer** | Change Python or infrastructure code in `atlasarena-model-infra`, then deploy from a computer with Docker and AWS access | After a manual deploy | A developer |

## What can I change, and how?

| I want to change… | Kind | Where it lives | Guide |
|---|---|---|---|
| Prevalence or carrying capacity (K) for a species and virus | A | `data/FOI/FOI_params_processed.csv` in the data bucket | [FOI parameters](foi-parameters.md) |
| Which species and viruses the **Run Models** tab offers | A | The same CSV | [FOI parameters](foi-parameters.md) |
| A predictor or population raster used by model runs | A | `data/Raw Rasters/`, `data/Population/` in the data bucket | [S3 data](s3-data.md) |
| The raster file behind a map layer | A, then B if it is a new layer | `cogs/` in the data bucket | [Map layers](map-layers.md) |
| Which viruses, species and layers the **Explore** tab shows | B | `web_app/src/config/catalog.json` | [Catalog](catalog.md) |
| What the Explore tab shows when it first loads | B | `defaults` block in `catalog.json` | [Catalog](catalog.md) |
| A layer's colour, or the FOI legend range for a virus | B | `catalog.json` | [Catalog](catalog.md) |
| Text on the Home, About, Methodology and Resources pages | B | `web_app/public/markdown/` | [Site content](site-content.md) |
| Labels, button text, team members, partner logos | B | `web_app/src/config/constants/` | [Site content](site-content.md) |
| Labels and units for predictors in the model metrics panel | B | `web_app/src/config/features.json` | [Site content](site-content.md) |
| Replicates, algorithms and other settings sent with each custom run | B | `JOB_SETTINGS` in `web_app/src/libs/jobs.js` | [Model runs](model-runs.md) |
| Model hyperparameters, the FOI formula, the contact rate (beta), the predictor list | C | Python code in `atlasarena-model-infra` | [Model reference](model-reference.md) |
| Who may sign in and run models | C | `infra/app.py` in `atlasarena-model-infra` | [Deploying](deploying.md) |

There is no admin screen in the site itself. Everything is changed through S3 or GitHub.

## How the system fits together

```text
                        ┌────────────────────────────────────────────┐
                        │  atlasarena-data  (shared S3 bucket)       │
                        │  data/FOI/FOI_params_processed.csv  public │
                        │  cogs/                              public │
                        │  data/Raw Rasters/, data/Population/       │
                        └───────────┬───────────────────┬────────────┘
                 reads CSV and COGs │                   │ reads predictors
                                    │                   │ and population
┌──────────────────────┐            │        ┌──────────┴───────────┐
│  The website         │────────────┘        │  Model worker        │
│  (this repository)   │   submit a run      │  (atlasarena-model-  │
│  catalog.json,       │────────────────────▶│   infra, AWS Batch)  │
│  Markdown, constants │        API          └──────────┬───────────┘
└──────────┬───────────┘                                │ writes results
           │ reads finished results                     ▼
           │                              ┌──────────────────────────┐
           └─────────────────────────────▶│ atlasarena-<env>-jobs    │
                                          │ jobs/<job id>/…   public │
                                          └──────────────────────────┘
```

- **The website** is a static site built from this repository. It has two tabs on the Explore page: **Explore Models** shows precomputed map layers, and **Run Models** lets a signed-in user upload presence points and run the models.
- **The data bucket** (`atlasarena-data`) holds everything that is the same for every environment: the FOI parameters, the precomputed map layers and the model inputs.
- **The model worker** runs only when someone submits a run from the Run Models tab. Uploading a file to S3 never triggers a model run.
- **The jobs bucket** holds the results of each custom run. There is one per environment.

### Environments

| Website | Address | Backend | Jobs bucket |
|---|---|---|---|
| Staging | `https://d1liif11zpcab8.cloudfront.net` | dev (`AtlasArenaDevStack`) | `atlasarena-dev-jobs` |
| Production | `https://atlas-arena.org` | prod (`AtlasArenaProdStack`) | `atlasarena-prod-jobs` |

Both websites read the **same** data bucket. A kind A change (an S3 upload) therefore reaches staging and production at the same moment, with no preview step. Kind B changes reach staging first, so you can check them before releasing to production.

## Pages in this guide

| Page | What it covers |
|---|---|
| [FAQ](faq.md) | Short answers to common "how do I…" questions |
| [S3 data](s3-data.md) | Every bucket and folder, what you may add or replace, how to upload and how to undo |
| [FOI parameters](foi-parameters.md) | The parameters CSV: columns, rules and worked examples |
| [Catalog](catalog.md) | `catalog.json`: viruses, species, layers, colours and Explore defaults |
| [Map layers](map-layers.md) | Preparing and uploading raster layers |
| [Site content](site-content.md) | Page text, labels, team and logos |
| [Model runs](model-runs.md) | What a custom run does, its settings and its output files |
| [Model reference](model-reference.md) | Parameters and formulae, with pointers into the Python code |
| [Deploying](deploying.md) | How a change gets to staging and production, and the access you need |
| [Troubleshooting](troubleshooting.md) | Common problems, and known limitations |
| [Command-line appendix](cli-appendix.md) | `aws` and `git` equivalents for the console steps |

## Access you need

| To do this | You need |
|---|---|
| Kind A changes | An AWS login with permission to upload to the `atlasarena-data` bucket |
| Kind B changes | Write access to this GitHub repository |
| Read the logs of a failed model run | An AWS login with access to CloudWatch Logs |
| Kind C changes | A developer with AWS deploy rights and Docker |

See [Deploying](deploying.md) for details.
