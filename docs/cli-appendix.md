# Command-line appendix

The rest of this guide uses the AWS console and the GitHub website. This page gives the command-line equivalents for people who prefer a terminal, and a few checks that are only available there.

You need the [AWS CLI](https://aws.amazon.com/cli/) signed in to the project account. The data bucket is in `us-west-2`. If you use a named profile, add `--profile <name>` to each `aws` command.

## The data bucket

### Look at what is there

```shell
aws s3 ls s3://atlasarena-data/
aws s3 ls s3://atlasarena-data/data/FOI/
aws s3 ls s3://atlasarena-data/cogs/sdm/ | head
aws s3 ls "s3://atlasarena-data/data/Raw Rasters/Current/"
```

### Replace the FOI parameters CSV

```shell
# Keep a backup of the current file
aws s3 cp s3://atlasarena-data/data/FOI/FOI_params_processed.csv FOI_params_backup.csv

# Upload the new one
aws s3 cp FOI_params_processed.csv s3://atlasarena-data/data/FOI/FOI_params_processed.csv
```

### Check the CSV before uploading

This prints any row whose number of columns differs from the header, which catches stray commas:

```shell
awk -F',' 'NR==1 {n=NF; next} NF!=n {print "line " NR ": " NF " columns, expected " n}' FOI_params_processed.csv
```

No output means every row has the right number of columns.

To list the distinct virus names and spot near-duplicates:

```shell
python3 -c "
import csv, collections
rows = list(csv.DictReader(open('FOI_params_processed.csv', encoding='utf-8-sig')))
for virus, n in sorted(collections.Counter(r['Virus'] for r in rows).items()):
    print(f'{n:5d}  {virus!r}')
"
```

### Upload map layers

One file:

```shell
aws s3 cp akodon_azarae_current.tif s3://atlasarena-data/cogs/sdm/akodon_azarae_current.tif \
  --content-type image/tiff --cache-control "public, max-age=3600"
```

A whole folder:

```shell
aws s3 sync ./cogs/sdm/ s3://atlasarena-data/cogs/sdm/ \
  --content-type image/tiff --cache-control "public, max-age=3600"
```

`sync` uploads new and changed files only. Do not add `--delete`: it would remove every file in the bucket folder that is not in your local folder.

### Replace a predictor or population raster

The name in the bucket must stay exactly the same.

```shell
aws s3 cp gpw_v4_2000.tif s3://atlasarena-data/data/Population/gpw_v4_2000.tif
aws s3 cp wc2.1_2.5m_bio_1.tif "s3://atlasarena-data/data/Raw Rasters/Current/wc2.1_2.5m_bio_1.tif"
```

### Restore a previous version

```shell
# List the versions of a file, newest first
aws s3api list-object-versions --bucket atlasarena-data \
  --prefix data/FOI/FOI_params_processed.csv \
  --query 'Versions[].[VersionId,LastModified,IsLatest]' --output table

# Download the one you want
aws s3api get-object --bucket atlasarena-data \
  --key data/FOI/FOI_params_processed.csv --version-id <VersionId> restored.csv

# Check it, then upload it as the current file
aws s3 cp restored.csv s3://atlasarena-data/data/FOI/FOI_params_processed.csv
```

## Checks from the model repository

These need a copy of `atlasarena-model-infra` with its dependencies installed (`uv sync` in the repository folder), and AWS credentials that can read the data bucket.

### Check the predictor rasters

Confirms that every predictor file named in `predictors.yaml` exists in the bucket and that all of them share one grid. Run it after replacing anything in `data/Raw Rasters/`.

```shell
uv run atlasarena catalog --data s3://atlasarena-data
```

### Check a presence file

Reports how many points survive cleaning and the area the model would use, without running a model.

```shell
uv run atlasarena validate --presence my_species_presence.geojson --data s3://atlasarena-data
```

## Checks in this repository

### Check the catalog

Confirms `catalog.json` is valid JSON and that every layer and every default refers to keys that exist. Run it from the repository's top folder before committing a catalog change.

```shell
python3 - <<'EOF'
import json
c = json.load(open('web_app/src/config/catalog.json'))
colors = {'default','red','orange','yellow','green','teal','blue','cyan','purple','pink'}
problems = []
for i, layer in enumerate(c['layers']):
    for field, block in (('virus','viruses'), ('species','species'),
                         ('time_frame','time_frames'), ('model','models'),
                         ('variable','variables')):
        if layer.get(field) not in c[block]:
            problems.append(f"layer {i} ({layer.get('path')}): unknown {field} {layer.get(field)!r}")
    if not layer.get('path'):
        problems.append(f"layer {i}: no path")
for block in ('viruses', 'species'):
    for key, entry in c[block].items():
        if entry.get('color') not in colors:
            problems.append(f"{block}.{key}: unknown colour {entry.get('color')!r}")
d = c.get('defaults', {})
if d.get('virus') is not None and d['virus'] not in c['viruses']:
    problems.append(f"defaults.virus: unknown {d['virus']!r}")
for key in d.get('species', []):
    if key not in c['species']:
        problems.append(f"defaults.species: unknown {key!r}")
if d.get('model') not in c['models']:
    problems.append(f"defaults.model: unknown {d.get('model')!r}")
print('\n'.join(problems) or f"OK: {len(c['layers'])} layers, {len(c['viruses'])} viruses, {len(c['species'])} species")
EOF
```

### Check that every catalog layer exists in S3

Lists catalog paths that have no file in the bucket.

```shell
aws s3 ls s3://atlasarena-data/cogs/ --recursive | awk '{print $4}' | sed 's#^cogs/##' | sort > in_bucket.txt
python3 -c "
import json
c = json.load(open('web_app/src/config/catalog.json'))
print('\n'.join(sorted({l['path'] for l in c['layers'] if l.get('enabled') is not False})))
" | sort > in_catalog.txt
comm -13 in_bucket.txt in_catalog.txt
```

No output means every enabled layer has its file.

## Making a website change with git

```shell
git checkout staging && git pull
git checkout -b my-change

# edit files, then
git add web_app/src/config/catalog.json
git commit -m "Add Akodon azarae layers"
git push -u origin my-change
```

Then open a pull request into `staging` on GitHub. To release, open a pull request from `staging` into `main`. See [Deploying](deploying.md).

### Preview the site on your own computer

Needs Node 22.

```shell
cd web_app
corepack enable
yarn
yarn dev        # then open http://localhost:3000
```

This runs the site against the dev backend and the shared data bucket, so you can check a catalog or text change before opening a pull request.

## Reading the logs of a run

```shell
aws logs tail /atlasarena-prod/worker --region us-west-2 --since 1h
aws logs tail /atlasarena-dev/worker  --region us-west-2 --since 1h --filter-pattern "<job id>"
```

## Looking at a run's files

```shell
aws s3 ls s3://atlasarena-prod-jobs/jobs/<job id>/
aws s3 cp s3://atlasarena-prod-jobs/jobs/<job id>/result.json -
aws s3 cp s3://atlasarena-prod-jobs/_control/<job id>/status.json -
```
