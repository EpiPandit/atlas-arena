# Map layers

> **How changes here go live:** uploading a raster to `cogs/` is immediate, but a **new** layer only appears on the map once `catalog.json` points at it, which needs a merge and deploy. See [Catalog](catalog.md).

The layers on the Explore Models tab are precomputed raster files stored in the data bucket:

```text
s3://atlasarena-data/cogs/
```

The browser reads them directly from S3. There is no tile server. Adding a layer is two steps:

1. Prepare the raster and upload it to `cogs/` (this page).
2. Add a `layers` entry for it in `catalog.json` ([Catalog](catalog.md#add-a-layer)).

The site never recalculates these layers. They are produced offline by the science team and uploaded.

## What the file must be

| Requirement | Detail |
|---|---|
| Format | Cloud Optimized GeoTIFF (COG), with internal tiling and overviews |
| Projection | EPSG:4326 (longitude and latitude, WGS 84) |
| Bands | One. Only band 1 is read. |
| Data type | 32-bit float is expected. Integer rasters are converted on reading. |
| No-data | NaN |
| Values | In their real units, not rescaled: probability from 0 to 1, difference from -1 to 1, force of infection as computed |

A plain GeoTIFF that is not a COG may not display, or will be very slow, because the browser fetches only the parts of the file it needs.

### How values are drawn

- Values are stretched linearly over the layer's range and coloured with a five-step colour ramp. The range comes from the catalog: `variables` for probability and difference, and the virus's `foi_range` for force of infection.
- Values above the range are drawn in the darkest colour.
- **For layers whose range starts at 0, a value of exactly 0 is transparent.** Only values greater than 0 are drawn. This means zero-probability and zero-FOI areas show the basemap.
- For difference layers (range -1 to 1), zero is drawn.
- NaN cells are transparent.

## File names

The site does not require any naming pattern: the catalog's `path` can point at any file under `cogs/`. Following the existing convention keeps things findable.

| Kind | Folder | Pattern | Example |
|---|---|---|---|
| Species distribution | `cogs/sdm/` | `<species>_<scenario>.tif` | `sdm/necromys_lasiurus_ssp2.tif` |
| Force of infection | `cogs/foi/` | `<species>__<virus>_<scenario>.tif` (two underscores between species and virus) | `foi/apodemus_agrarius__orthohantavirus_seoulense_ssp5.tif` |

`<scenario>` is `current`, `ssp2` or `ssp5`. Use lowercase and underscores, with no spaces. Names are case-sensitive.

The original Junin, Machupo and Guanarito layers sit at the top level of `cogs/` with short coded names such as `j_cm_s5_lgbm_pp.tif` (virus, species, scenario, algorithm, variable). The codes are listed in `data_preparation/name_equivalence.json`.

## Converting a raster to a COG

If your raster is an ordinary GeoTIFF in EPSG:4326, convert it with GDAL:

```shell
gdal_translate input.tif output.tif \
  -of COG -ot Float32 -a_nodata nan \
  -co COMPRESS=DEFLATE -co PREDICTOR=YES -co BLOCKSIZE=256 \
  -co OVERVIEW_RESAMPLING=AVERAGE
```

`-a_nodata nan` only labels the no-data value. If your raster marks no-data with a number such as -9999 or -3.4e38, those cells must be changed to NaN first, otherwise they are drawn as real values. The script below does this for you.

### The conversion script

`data_preparation/src/make_cogs.py` converts a folder of rasters, replaces each file's no-data value with NaN and writes COGs with the settings above. It was written for the original Junin, Machupo and Guanarito layers, so it expects this folder layout and names its output from `name_equivalence.json`:

```text
data/raw/<virus>/<species>/<time frame>/<model>/<file>.tif
```

Usage and requirements are in `data_preparation/README.md`. For rasters that do not fit that layout, use the `gdal_translate` command, or ask a developer to adapt the script.

### Check the result

Run `gdalinfo output.tif` and confirm:

- `Driver: GTiff/GeoTIFF` with `LAYOUT=COG` listed under Image Structure Metadata
- the coordinate system is WGS 84 (EPSG:4326)
- one band, `Type=Float32`, `NoData Value=nan`
- the minimum and maximum (add `-stats`) are within the range you expect

## Uploading

Follow the steps in [S3 data](s3-data.md#how-to-upload-or-replace-a-file), uploading into `cogs/sdm/`, `cogs/foi/` or another folder under `cogs/`.

### Upload settings

On the upload screen, expand **Properties** and under **Metadata** add two entries of type **System defined**:

| Key | Value |
|---|---|
| `Content-Type` | `image/tiff` |
| `Cache-Control` | `public, max-age=3600` |

`Cache-Control` tells browsers they may reuse a downloaded layer for an hour. That makes the map faster, and it is why a file replaced under the same name can take up to an hour to change.

Uploading many files at once is easier from the command line. See the [command-line appendix](cli-appendix.md#upload-map-layers).

### Check the upload

Open `https://atlasarena-data.s3.us-west-2.amazonaws.com/cogs/<path>` in a browser, for example `…/cogs/sdm/necromys_lasiurus_ssp2.tif`. If the browser downloads the file, it is in place and public. An "Access Denied" page means the path is wrong or the file is not under `cogs/`.

## Replacing or removing a layer

- **Replace:** upload the new file under a **new name**, then change the layer's `path` in the catalog. Staging shows the new layer first and production keeps the old one until you release. Remove the old file once production no longer uses it.
- **Replace under the same name:** works, and affects staging and production together. Browsers may show the old file for up to an hour.
- **Remove:** first delete the layer's entry from the catalog (or set `"enabled": false`) and release that to production. Then delete the file. Deleting the file first leaves a layer that silently draws nothing.

## Related

- [Catalog](catalog.md): registering the layer so it appears
- [S3 data](s3-data.md): the bucket layout, and restoring a previous version of a file
- [Troubleshooting](troubleshooting.md#a-layer-does-not-draw)
