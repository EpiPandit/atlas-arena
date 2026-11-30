# The catalog

> **How changes here go live:** edit the file on GitHub and merge. The change appears on staging a few minutes after merging to `staging`, and on production after `staging` is merged to `main`. See [Deploying](deploying.md).

The catalog is one file:

```text
web_app/src/config/catalog.json
```

It defines everything the **Explore Models** tab can show: the viruses, the species, the climate scenarios, the algorithms, every map layer, and what is selected when the page first loads. It is edited by hand.

The file is built into the site. It is not on S3, so editing it always means a merge and a deploy.

## Read this before editing

- **A mistake here can break the whole site.** If a layer refers to a virus, species, time frame or model key that is not defined, every page fails to load, not only Explore. Always check staging after merging.
- The file must stay valid JSON: double quotes around every name and text value, commas between items, no comma after the last item in a list or block.
- Keys such as `junin_virus` are internal ids. Use lowercase letters, digits, underscores and hyphens.
- Lists in the site are sorted alphabetically by display name. The order of entries in this file has no effect.

## Structure

```json
{
  "viruses":     { ... },
  "species":     { ... },
  "time_frames": { ... },
  "models":      { ... },
  "variables":   { ... },
  "layers":      [ ... ],
  "defaults":    { ... }
}
```

### `viruses`

One entry per virus (29 today).

```json
"viruses": {
  "junin_virus": { "name": "Junin virus", "color": "yellow" },
  "orthohantavirus_andesense": {
    "name": "Orthohantavirus andesense",
    "color": "default",
    "foi_range": [0, 0.25]
  },
  "unassigned": { "name": "No associated virus", "color": "default" }
}
```

| Field | Required | Meaning |
|---|---|---|
| key | Yes | Internal id, referred to by `layers` and `defaults`. |
| `name` | Yes | The name shown in the virus list and legends. |
| `color` | Yes | Colour of this virus's FOI layers. One of the [colour names](#colour-names). |
| `foi_range` | No | `[min, max]` for this virus's FOI legend and colour scale. Without it, the general FOI range in `variables` is used. |

FOI values differ greatly between viruses, which is why each can have its own range. Values above `max` are all drawn in the darkest colour.

The `unassigned` entry, shown as "No associated virus", is used for species distribution layers of species that are not linked to a virus.

### `species`

One entry per reservoir species (78 today).

```json
"species": {
  "calomys_musculinus": { "name": "Calomys musculinus", "color": "pink" }
}
```

| Field | Required | Meaning |
|---|---|---|
| key | Yes | Internal id. |
| `name` | Yes | The name shown in the species list and legends. |
| `color` | Yes | Colour of this species' distribution layers. One of the [colour names](#colour-names). |

### `time_frames`

The climate scenarios. **Do not rename these without a developer** (see [Names the code depends on](#names-the-code-depends-on)).

```json
"time_frames": {
  "current":    { "name": "Current (year 1990-2010)" },
  "ssp2":       { "name": "SSP 2 (years 2041-2060)" },
  "ssp5":       { "name": "SSP 5 (years 2041-2060)" },
  "delta_ssp2": { "name": "Delta SSP 2 - current" },
  "delta_ssp5": { "name": "Delta SSP 5 - current" }
}
```

### `models`

The algorithms offered in the "model algorithm" list.

```json
"models": {
  "lgbm":     { "name": "Light GBM" },
  "xgb":      { "name": "Extra Gradient Boost" },
  "rf":       { "name": "Random Forest" },
  "et":       { "name": "Extra Trees" },
  "combined": { "name": "Combined" }
}
```

### `variables`

The kinds of value a layer can hold, each with its colour-scale range.

```json
"variables": {
  "probability": { "name": "Probability of presence",     "range": [0, 1] },
  "difference":  { "name": "Difference in probabilities", "range": [-1, 1] },
  "foi":         { "name": "Force of infection",          "range": [0, 0.05] }
}
```

- `range` sets how raster values map onto the colour ramp.
- `foi.range` is the fallback for viruses with no `foi_range` of their own.
- `name` is not shown anywhere.
- The tick labels on the species distribution legend are fixed at 0, 0.5, 1 (and -1, 0, 1 for delta layers). Changing `probability.range` or `difference.range` changes the colours but not those labels, so leave those two ranges as they are.

### `layers`

One entry per raster file (777 today).

```json
{
  "virus": "orthohantavirus_seoulense",
  "species": "apodemus_agrarius",
  "time_frame": "ssp5",
  "model": "combined",
  "variable": "foi",
  "path": "foi/apodemus_agrarius__orthohantavirus_seoulense_ssp5.tif"
}
```

| Field | Required | Meaning |
|---|---|---|
| `virus` | Yes | A key from `viruses`. |
| `species` | Yes | A key from `species`. |
| `time_frame` | Yes | A key from `time_frames`. |
| `model` | Yes | A key from `models`. |
| `variable` | Yes | `probability`, `difference` or `foi`. |
| `path` | Yes | The file's location under `cogs/` in the data bucket. Case-sensitive. |
| `enabled` | No | Set to `false` to hide the layer without deleting the entry. |

How layers are used:

- A **species distribution** layer (`variable: "probability"`) is shown when its virus, species, time frame and model are all selected. A species that hosts several viruses has one entry per virus, all pointing at the same file. Under "All (combined)" the file is drawn once.
- A **force of infection** layer (`variable: "foi"`) follows the virus, species and time frame. It ignores the model selection.
- A **delta** layer (`variable: "difference"`) uses a `delta_ssp2` or `delta_ssp5` time frame and is shown when "Show Delta" is ticked. Only the six original species have delta layers.

A virus or species appears in the Explore lists only if at least one enabled layer refers to it.

### `defaults`

What the Explore tab shows when it first loads.

```json
"defaults": {
  "virus": null,
  "species": [
    "apodemus_sylvaticus",
    "chaetodipus_eremicus",
    "oligoryzomys_nigripes",
    "peromyscus_laceianus",
    "peromyscus_leucopus",
    "rattus_nitidus"
  ],
  "model": "combined",
  "show_sdm": true,
  "show_foi": true
}
```

| Field | Meaning |
|---|---|
| `virus` | A key from `viruses`, or `null` for "All (combined)". An unknown key also gives "All (combined)". |
| `species` | A list of keys from `species` to select at first. Unknown keys are skipped. An empty list `[]` selects every species linked to the virus. |
| `model` | A key from `models`. |
| `show_sdm` | `true` or `false`: whether "Show Species Distribution Maps" starts switched on. |
| `show_foi` | `true` or `false`: whether "Show Force of Infection" starts switched on. |

The starting climate scenario is always "Current" and cannot be set here.

Choose default species that belong to the default virus. A listed species with no layer for that virus is dropped from the starting selection.

## Colour names

`color` must be one of:

`default` (light green), `red`, `orange`, `yellow`, `green`, `teal`, `blue`, `cyan`, `purple`, `pink`

Any other value is treated as `default`.

When several layers are shown together, the site makes sure no two share a colour. The first layer asking for a colour keeps it. Layers set to `default`, and layers whose colour is already taken, are given the next unused colour. So a colour you choose is honoured when that layer is shown alone, but may be swapped when it is shown alongside another layer of the same colour.

The colour ramps themselves are defined in `MAP_COLORS` in `web_app/src/config/constants/general.js`.

## How to edit the file on GitHub

1. Open `web_app/src/config/catalog.json` in the repository on GitHub and choose the pencil icon (**Edit this file**).
2. The file is long. Use the browser's find (Ctrl+F or Cmd+F) to jump to the block or entry you need.
3. Make your change.
4. Choose **Commit changes**, write a short description, select **Create a new branch and start a pull request**, and confirm.
5. On the pull request, check the **Files changed** tab shows only what you intended, then merge it into `staging`.
6. Wait for the deploy to finish (see [Deploying](deploying.md)) and check the staging site.
7. When you are happy, release to production as described in [Deploying](deploying.md#releasing-to-production).

To check the file is still valid JSON before committing, paste it into any online JSON validator, or see the [command-line appendix](cli-appendix.md#check-the-catalog).

## Common tasks

### Set what the Explore tab shows first

Edit the `defaults` block. To open on Junin virus with two species selected:

```json
"defaults": {
  "virus": "junin_virus",
  "species": ["calomys_musculinus", "calomys_laucha"],
  "model": "combined",
  "show_sdm": true,
  "show_foi": true
}
```

### Add a virus

1. Add an entry to `viruses`. Use the virus name in lowercase with underscores as the key, so that results of custom runs for this virus pick up the same name, colour and range (see [FOI parameters](foi-parameters.md#making-the-new-virus-look-right-in-results)).

   ```json
   "orthohantavirus_example": {
     "name": "Orthohantavirus example",
     "color": "orange",
     "foi_range": [0, 0.3]
   }
   ```

2. Upload its raster files to `cogs/`. See [Map layers](map-layers.md).
3. Add one `layers` entry per file, each with `"virus": "orthohantavirus_example"`.

The virus appears in the Explore list once it has at least one enabled layer. To offer it on the Run Models tab as well, add it to the [FOI parameters CSV](foi-parameters.md).

### Add a species

1. Add an entry to `species`.

   ```json
   "akodon_azarae": { "name": "Akodon azarae", "color": "default" }
   ```

2. Upload its raster files and add a `layers` entry for each, with `"species": "akodon_azarae"`. If the species is not linked to a virus, use `"virus": "unassigned"`.

### Add a layer

Upload the file (see [Map layers](map-layers.md)), then add an entry to the `layers` list. Add a comma after the entry before it.

```json
{
  "virus": "orthohantavirus_andesense",
  "species": "akodon_azarae",
  "time_frame": "current",
  "model": "combined",
  "variable": "probability",
  "path": "sdm/akodon_azarae_current.tif"
}
```

Every one of `virus`, `species`, `time_frame` and `model` must match an existing key exactly.

### Hide a layer, a species or a virus

Add `"enabled": false` to each layer you want to hide:

```json
{
  "virus": "junin_virus",
  "species": "calomys_musculinus",
  "time_frame": "current",
  "model": "combined",
  "variable": "foi",
  "path": "j_cm_cu_co_foi.tif",
  "enabled": false
}
```

To hide a species or virus entirely, do this for all of its layers. It disappears from the lists once none of its layers is enabled. You can leave its entry in `viruses` or `species`; an unused entry is harmless.

Hiding is easier to reverse than deleting. To remove something for good, delete its layer entries. Only delete the `viruses` or `species` entry once no layer refers to it, and remove it from `defaults` too.

### Rename a virus or a species

Change its `name`. Leave the key alone. Then check two things that match on the display name:

- **"About the virus" panel.** The Explore tab finds a virus's write-up by matching the virus `name` exactly against the `name` in the Markdown file's front matter. Change both together. See [Site content](site-content.md#virus-species-and-publication-pages).
- **Links into the Resources page.** These use the name in lowercase with underscores, for example `resources?item=junin_virus`. Search `web_app/public/markdown/` for links using the old name.

### Change a layer's colour

Change `color` on the species (for distribution layers) or the virus (for FOI layers).

### Change the FOI legend range for a virus

Set or change `foi_range` on the virus. Pick a maximum close to the highest values in that virus's FOI rasters. Too high and the map looks pale; too low and large areas show in the darkest colour.

```json
"orthohantavirus_seoulense": {
  "name": "Orthohantavirus seoulense",
  "color": "default",
  "foi_range": [0, 0.15]
}
```

### Point a layer at a new file

Upload the new file under a new name, then change the layer's `path`. This lets you check the new layer on staging while production keeps the old one.

## Names the code depends on

Some display names are used by the code, not only shown. Changing them needs a developer.

| Name | Why it matters |
|---|---|
| `time_frames.current.name` | Must be exactly `Current (year 1990-2010)`, the same as `DEFAULT_TIME` in `web_app/src/config/constants/general.js`. The Explore tab starts on the time frame with that exact name, so if the two differ it starts with no matching layers. |
| Delta time frame names | A time frame is treated as a delta if its name contains the word "delta". |
| SSP time frame names | "Show Delta" finds the matching delta layer by taking the first six characters of the scenario name (for example `SSP 2 `) and looking for them in the delta names. Renaming either side can silently stop "Show Delta" working. |
| Time frame keys | `current`, `ssp2`, `ssp5`, `delta_ssp2` and `delta_ssp5` are also used for custom run results and in shared links. Do not rename or add keys. |
| `models.combined.name` | Must match `DEFAULT_MODEL` (`Combined`) in `general.js` to be the fallback selection. |
| "All (combined)" | Defined as `ALL_VIRUS` in `general.js`. |

## Checklist before merging

- [ ] The file is valid JSON.
- [ ] Every new layer's `virus`, `species`, `time_frame` and `model` matches an existing key.
- [ ] Every new `path` matches a file already uploaded to `cogs/`, with the same capitalisation.
- [ ] Any key listed in `defaults` still exists.
- [ ] After merging to `staging`: the home page and the Explore tab both load, and the new or changed item appears and draws.

## Related

- [Map layers](map-layers.md): preparing and uploading the raster files
- [Deploying](deploying.md): how a merged change reaches the sites
- [Troubleshooting](troubleshooting.md): what to do if the site breaks after a catalog edit
