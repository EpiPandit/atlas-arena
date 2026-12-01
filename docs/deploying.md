# Deploying

This page explains how each kind of change reaches the live sites, and the access each one needs.

| Kind | Example | How it goes live |
|---|---|---|
| A. S3 only | FOI parameters CSV | Immediately on upload. Nothing on this page applies. See [S3 data](s3-data.md). |
| B. Edit and deploy | Catalog, page text, run settings | Merge into `staging`, check, then merge into `main`. |
| C. Developer | Model code, infrastructure | A manual deploy from a developer's computer. |

## The two sites

| Site | Address | Deployed from branch | Uses backend |
|---|---|---|---|
| Staging | `https://d1liif11zpcab8.cloudfront.net` | `staging` | dev |
| Production | `https://atlas-arena.org` | `main` | prod |

`staging` is the repository's default branch. Every change goes there first.

Both sites read the same data bucket, so they always show the same FOI parameters and can load the same map layers. They differ only in the site's own files (catalog, text, code) and in where custom runs are executed and stored.

## Website changes (kind B)

### 1. Edit and open a pull request

1. In the repository on GitHub, open the file and choose the pencil icon (**Edit this file**).
2. Make the change.
3. Choose **Commit changes**, describe the change, select **Create a new branch and start a pull request**, and confirm.
4. Check the **Files changed** tab shows only what you meant to change.

To change several files together, make the first edit as above, then switch to your new branch using the branch menu at the top left of the file list, and edit the other files on that same branch.

### 2. Merge into `staging`

Merge the pull request. This starts the deploy automatically.

1. Open the **Actions** tab. A run named "Build and Publish Arena Site" appears for the `staging` branch.
2. Wait for the green tick, usually a few minutes. A red cross means the build failed and the site was **not** changed; open the run to read the error.
3. Open the staging site and check your change. Reload the page if you had it open.

### 3. Check staging

At minimum:

- The home page loads.
- The Explore page loads and draws a layer.
- The thing you changed looks right.

After a catalog change, pay particular attention to the first two: a catalog mistake can stop every page loading. See [Troubleshooting](troubleshooting.md#the-site-is-blank-or-shows-an-error-after-a-catalog-change).

### Releasing to production

1. On GitHub, open **Pull requests** and choose **New pull request**.
2. Set **base** to `main` and **compare** to `staging`.
3. Review the list of changes. It includes everything merged into `staging` since the last release, not only your own change.
4. Create and merge the pull request.
5. Watch the **Actions** tab for the `main` run, then check the production site.

> **First release through this process.** At the time of writing, `main` is far behind `staging` and production has not yet been deployed by the current workflow. The first release will therefore publish a large set of changes at once, and it depends on the production settings below being in place. Have a developer do that first release.

### Undoing a website change

1. Open the merged pull request on GitHub and choose **Revert**. This creates a new pull request that undoes it.
2. Merge that into `staging`, check, and release to production as above.

### What the deploy does

The workflow is `.github/workflows/deploy.yaml`. On each push to `staging` or `main` it:

1. builds the site,
2. checks that every required setting is present, and stops if one is missing,
3. uploads the built files to that site's S3 bucket,
4. clears the CloudFront cache so the new version is served straight away.

Only one deploy per site runs at a time. If you merge twice in quick succession, the earlier run is cancelled and the later one deploys both changes.

### Repository settings the deploy needs

These are under **Settings**, **Secrets and variables**, **Actions**. They are set up once and rarely change.

| Name | Kind | Used for |
|---|---|---|
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | secret | Both sites |
| `ARENA_S3_BUCKET` | secret | Production site bucket |
| `CLOUDFRONT_DISTRIBUTION_ID` | secret | Production distribution |
| `ATLASARENA_API_URL` | variable | Production: address of the prod API |
| `ATLASARENA_JOBS_URL` | variable | Production: address of the prod jobs bucket |
| `ATLASARENA_DATA_URL` | variable | Production: address of the data bucket |
| `STAGING_ATLASARENA_API_URL` | variable | Staging: address of the dev API |
| `STAGING_ATLASARENA_JOBS_URL` | variable | Staging: address of the dev jobs bucket |
| `STAGING_ATLASARENA_DATA_URL` | variable | Staging: address of the data bucket |
| `STAGING_ARENA_S3_BUCKET` | variable | Staging site bucket |
| `STAGING_CLOUDFRONT_DISTRIBUTION_ID` | variable | Staging distribution |

Each address must end in `/`. The API and jobs addresses for a site must come from the same backend environment. The values are outputs of the backend stacks in `atlasarena-model-infra`.

Changing one of these takes effect on the next deploy, not immediately. To apply it straight away, open the latest run for that branch in the **Actions** tab and choose **Re-run all jobs**.

## Backend changes (kind C)

Changes to the model, the API or the infrastructure are made in the `atlasarena-model-infra` repository and deployed **by hand**. Merging there runs the automated tests only; it does not deploy anything.

A developer needs:

- AWS credentials for the project account with rights to deploy
- Docker running
- Node.js and `uv`

From the `infra/` folder of `atlasarena-model-infra`:

```shell
uv sync && npm install      # first time only

npm run diff:dev            # preview the change to the dev backend
npm run deploy:dev          # deploy to dev (used by staging)

npm run diff:prod           # preview the change to the prod backend
npm run deploy:prod         # deploy to prod (used by production)
```

Deploy to dev first, test with a run from the staging site, then deploy to prod. The full instructions are in `infra/README.md` in that repository.

### What needs a backend deploy

- Any change to the Python code: formulae, hyperparameters, defaults, validation
- The predictor list (`src/atlasarena/data/predictors.yaml`)
- The population raster file names, or the fallback FOI parameters location
- Worker size and capacity
- Sign-in rules and the list of site addresses allowed to sign in
- Replacing the Google sign-in secret

### What does not

- The contents of the FOI parameters CSV
- A predictor or population raster replaced under the same name
- Map layers in `cogs/`
- Anything in this repository

## Who can sign in and run models

Sign-in uses Google accounts and is controlled per environment by the `DEV` and `PROD` blocks in `infra/app.py` in `atlasarena-model-infra`.

| Setting | Meaning | Current value (both environments) |
|---|---|---|
| `allow_any_google_account` | If `True`, anyone with a Google account can sign in and run models | `True` |
| `allowed_emails` | Individual addresses allowed when the setting above is `False` | none |
| `allowed_domains` | Google Workspace domains allowed when the setting above is `False` | `developmentseed.org` |
| `allowed_return_origins` | Site addresses that sign-in may return to | staging: the CloudFront address; production: `https://atlas-arena.org` and `https://www.atlas-arena.org` |

So at present **anyone with a Google account can run models**. To restrict access to named people or organisations, a developer sets `allow_any_google_account=False`, fills in `allowed_emails` and `allowed_domains`, and deploys the backend. The change applies to people who are already signed in as well.

If the site moves to a new address, that address must be added to `allowed_return_origins` and deployed, otherwise sign-in is refused from it.

## Access summary

| Task | Access needed |
|---|---|
| Replace the FOI CSV, upload map layers, replace model inputs | AWS login with permission to upload to `atlasarena-data` (and to list it, to browse in the console) |
| Edit the catalog, page text or run settings | Write access to this GitHub repository |
| Change repository settings for the deploy | Admin access to this GitHub repository |
| Read the logs of a model run | AWS login with access to CloudWatch Logs, groups `/atlasarena-dev/worker` and `/atlasarena-prod/worker` |
| Deploy the backend | Developer AWS credentials, Docker |
| Change the Google sign-in setup | Access to the project's Google Cloud OAuth client |

## Related

- [S3 data](s3-data.md)
- [Troubleshooting](troubleshooting.md)
- [Command-line appendix](cli-appendix.md)
