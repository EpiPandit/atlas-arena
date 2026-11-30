# Site content

> **How changes here go live:** edit the file on GitHub and merge. The change appears on staging a few minutes after merging to `staging`, and on production after `staging` is merged to `main`. See [Deploying](deploying.md).

This page covers the words and images on the site: page text, labels, team members and logos. All of it lives in this repository under `web_app/`.

| What | Where |
|---|---|
| Long-form page text | Markdown files in `web_app/public/markdown/` |
| Short labels, button text, hints | `web_app/src/config/constants/` |
| Predictor names and units in the metrics panel | `web_app/src/config/features.json` |

To edit any of these on GitHub: open the file, choose the pencil icon, make the change, then **Commit changes** and open a pull request into `staging`. The full steps are in [Catalog](catalog.md#how-to-edit-the-file-on-github).

## Markdown pages

Each file in `web_app/public/markdown/` starts with a block between `---` lines, called front matter, followed by the text in Markdown.

```markdown
---
name: Junin virus
species:
  - Calomys musculinus
  - Calomys laucha
layout: virus
---

# Junin Virus

## Causal Agent of:
Argentine Hemorrhagic Fever (AHF)
```

| Front matter field | Meaning |
|---|---|
| `name` | Required. The page's name. For virus pages it must match the virus name in the catalog. |
| `layout` | Required. Decides where the page is used (table below). |
| `title` | Heading shown at the top of the main pages. |
| `kicker`, `sub_title` | Optional extra headings. |
| `species` | Virus pages only: the list of reservoir species. |
| `virus` | Species pages only: the virus it hosts. |

Keep the front matter's indentation and the `---` lines intact. A broken front matter block stops that page loading.

### Which file is which page

| File | `layout` | Shown on |
|---|---|---|
| `home.md` | `page` | Home page: title and introduction |
| `about.md` | `page` | About page, above the team cards |
| `resources.md` | `page` | Resources page heading |
| `methodology.md` | `methodology` | Methodology page |
| `junin.md`, `machupo.md`, `guanarito.md` | `virus` | Resources page, and the "About the virus" panel on Explore |
| `calomys_musculinus.md` and the other species files | `specie` | Resources page |
| `publication_1.md`, `publication_2.md` | `publications` | Resources page |

The four main pages (`home.md`, `about.md`, `resources.md`, `methodology.md`) are loaded by file name. Do not rename them.

`data.md` is not shown on any page at present.

### Virus, species and publication pages

The Resources page builds its three sections from every file with the layout `virus`, `specie` or `publications`. To add one, create a new `.md` file in `web_app/public/markdown/` with that layout. No other change is needed.

Note the spelling: the species layout is `specie`, without the final "s".

**Add an "About the virus" write-up.** The Explore tab has an "About the virus" button that opens the virus's write-up. It is enabled only when a Markdown file with `layout: virus` has a `name` exactly equal to the virus's `name` in `catalog.json`, including capitals and spaces. Only Junin, Machupo and Guanarito have one today.

1. On GitHub, open `web_app/public/markdown/` and choose **Add file**, then **Create new file**.
2. Name it after the virus, for example `orthohantavirus_andesense.md`.
3. Start with the front matter, copying the `name` from the catalog:

   ```markdown
   ---
   name: Orthohantavirus andesense
   species:
     - Abrothrix longipilis
   layout: virus
   ---

   # Orthohantavirus andesense

   Your text here.
   ```

4. Commit and merge as usual.

**Add a publication.** Create a file such as `publication_3.md`:

```markdown
---
name: Journal name, 2026
layout: publications
---

# Title of the paper

## Summary
One paragraph.

## Cite
Authors. Title. Journal (year). [Visit DOI](https://doi.org/...)
```

The `name` is what appears in the Resources side menu.

### Images

1. Upload the image to `web_app/public/markdown/images/` (on GitHub: open the folder, **Add file**, **Upload files**).
2. Refer to it from the Markdown with a relative path:

   ```markdown
   ![Short description of the image](images/my_figure.png)
   ```

Always write a short description in the square brackets. It is read aloud by screen readers.

### Links between pages

A link to an item on the Resources page uses the item's name in lowercase with underscores: `resources?item=junin_virus`. If you rename a virus, species or publication, search the Markdown files for links that use the old name.

## Labels and short text

These are JavaScript files. Change only the text between quotation marks, and keep the quotation marks, commas and semicolons as they are. If the text itself contains an apostrophe, use the typographic one (’) as the existing text does.

| File | What it holds |
|---|---|
| `web_app/src/config/constants/constants.explore.js` | Everything on the Explore page: sidebar labels, the Run Models form, hints, error messages, status messages, legend titles, metric names |
| `web_app/src/config/constants/constants.home.js` | Home page cards (Climate, Virus, Human Risk), "Presented by:" and the partner logos |
| `web_app/src/config/constants/constants.about.js` | Team cards on the About page |
| `web_app/src/config/constants/general.js` | Site title and description, header menu links, and some map settings |

### Useful entries in `constants.explore.js`

| Name | Text it controls |
|---|---|
| `SIDEBAR_SUBTITLE` | The line under the "EXPLORE" heading |
| `VIRUS_INFO`, `SPECIES_INFO`, `MODEL_INFO`, `TIMEFRAME_INFO` | The text in the small "i" pop-ups next to each filter. The first three are still placeholders (`'virus'`, `'species'`, `'model'`) and are worth writing properly. |
| `SDM_TOGGLE_LABEL`, `FOI_TOGGLE_LABEL` | The two switch labels |
| `RUN_DESCRIPTION` | The introduction on the Run Models tab |
| `UPLOAD_DROPZONE_HINT` | The hint under the upload box |
| `RUN_PREVALENCE_HINT`, `RUN_K_HINT` | The hints shown when a value is missing from the FOI table |
| `JOB_STATUS_TEXT` | Messages while a run is queued and running |
| `LEGEND_SDM_TITLE`, `LEGEND_FOI_TITLE` | Legend headings |
| `METRICS_NAMES`, `METRICS_SPLITS`, `METRICS_MODEL_NAMES` | Names in the model metrics panel |

### Team members

Each person on the About page is one block in `TEAM` in `constants.about.js`:

```js
{
  title: 'pranav pandit',
  image: '/assets/img/pranav_pandit.png',
  sub_title: 'Lead scientist',
  text: 'A short biography.',
  links: [
    { text: 'name@example.org', link: 'name@example.org', is_mail: true },
    { text: 'LinkedIn', link: 'https://www.linkedin.com/in/…', is_mail: false },
  ],
},
```

To add a person, copy a block, change the text, and upload their photo to `web_app/public/assets/img/`. The LinkedIn and Twitter links for the current members are generic placeholders and should be replaced with real profile addresses or removed.

### Home page cards and partner logos

In `constants.home.js`:

- `CLIMATE_TITLE` / `CLIMATE_TEXT`, `VIRUS_TITLE` / `VIRUS_TEXT`, `PATIENT_TITLE` / `PATIENT_TEXT` are the three cards.
- `LOGOS` lists the partner logos with their links. Changing a link or its description is a text edit. Adding a new logo also needs an image file added to the code, which is a small job for a developer.

### Header menu and site title

In `general.js`:

- `LINK_HEADER` is the header menu. You can change the text of an item, or the address of the external GitHub link.
- `PAGE_TITLE`, `PAGE_DESCRIPTION` and `HOME_PAGE_TITLE` set the browser tab title and the description search engines show.

### Map settings in `general.js`

| Name | Meaning | Current value |
|---|---|---|
| `DEFAULT_OPACITY_SINGLE` | Starting opacity when one layer is shown | 50 |
| `DEFAULT_OPACITY_MULTIPLE` | Starting opacity when several are shown | 25 |
| `MIN_ZOOM_MAP`, `MAX_ZOOM_MAP` | Zoom limits | 2, 11 |
| `MAP_COLORS` | The colour ramps, five colours each from light to dark | |
| `BASEMAP_STYLE` | The background map | OpenFreeMap "positron" |

The map's starting position (latitude -19, longitude -55, zoom 3.1) is set near the top of `web_app/src/pages/explore.jsx`.

Do not change `DEFAULT_TIME`, `DEFAULT_MODEL` or `ALL_VIRUS` without a developer. See [Catalog](catalog.md#names-the-code-depends-on).

## Predictor labels in the metrics panel

After a custom run, the model metrics panel lists feature importances. The labels, full names, units and sources come from `web_app/src/config/features.json`:

```json
"bio_1": {
  "label": "Annual mean temp.",
  "name": "Annual Mean Temperature",
  "units": "°C",
  "source": "WorldClim 2.1 BIO1",
  "group": "temperature"
}
```

| Field | Meaning |
|---|---|
| key (`bio_1`) | The predictor's code as the model outputs it. Do not change. |
| `label` | Short label shown in the chart |
| `name` | Full name |
| `units`, `source` | Shown as extra detail |
| `group` | One of the keys in `groups`: `temperature`, `precipitation`, `land_use`, `terrain` |

The `groups` block at the top sets each group's label and colour. A predictor code that is not in this file is shown as its raw code in grey, so the panel still works if the model gains a new predictor before the file is updated.

## Related

- [Catalog](catalog.md): virus and species names, colours and layers
- [Deploying](deploying.md): how an edit reaches the sites
