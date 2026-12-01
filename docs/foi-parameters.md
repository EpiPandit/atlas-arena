# FOI parameters

> **How changes here go live:** immediately. Replace the CSV in S3 and the Run Models tab uses it on the next page load. No deploy. Staging and production share the file.

The force-of-infection (FOI) parameters live in one CSV file:

```text
s3://atlasarena-data/data/FOI/FOI_params_processed.csv
```

This file controls the **Run Models** tab:

- the list of species a user can choose
- the pathogens offered for each species
- the prevalence and carrying capacity (K) sent with each run

It does **not** affect the Explore Models tab. The viruses and species shown there come from [the catalog](catalog.md), and their map layers are precomputed.

For how to upload, check and undo, see [S3 data](s3-data.md#how-to-upload-or-replace-a-file).

## Format

A plain CSV with a header row and one row **per study**:

```csv
Species,Virus,Prevalence,Test,K_min,K_max
abrothrix longipilis,Orthohantavirus andesense,4.5,Seroprevalence,102.28,149.26
abrothrix longipilis,Orthohantavirus andesense,3.8,Seroprevalence,102.28,149.26
abrothrix longipilis,Orthohantavirus andesense,1.9,Seroprevalence,102.28,149.26
```

| Column | Required | Meaning |
|---|---|---|
| `Species` | Yes | Genus and species, two words, for example `calomys musculinus`. Capitalisation does not matter. |
| `Virus` | Yes | The virus name exactly as it should appear in the pathogen list. |
| `Prevalence` | Yes (may be `NA`) | Prevalence found by the study, **in percent**. `4.5` means 4.5%. |
| `Test` | No | The test type, for your own records. The site ignores it. |
| `K_min` | Yes (may be `NA`) | Lower bound of rodent carrying capacity per map cell. |
| `K_max` | Yes (may be `NA`) | Upper bound of rodent carrying capacity per map cell. |

Column names must be spelled exactly as above, including capital letters. Column order does not matter, and extra columns are ignored.

## How the site reads the file

These rules come from `parseFoiParams` in `web_app/src/libs/foiParams.js`.

**Species**

- Names are lowercased and trimmed, so `Calomys musculinus` and `calomys musculinus` are the same species.
- The site shows the name with a capital first letter: `Calomys musculinus`.
- A row is ignored if `Species` is blank or is `unknown`, or if `Virus` is blank.

**Viruses**

- The pathogens offered for a species are the distinct `Virus` values across its rows.
- Virus names are matched exactly. `Junin virus` and `Junin Virus` are two different pathogens. Check for stray spaces and inconsistent capitals.

**Prevalence**

- All rows for the same species and virus are collected, and the **mean** of their prevalences is used.
- The mean is divided by 100 before it is sent to the model, which works with proportions.
- `NA`, a blank, or anything that is not a number counts as "no estimate" and is left out of the mean.
- If a species and virus pair has no numeric prevalence at all, the pathogen is still listed, and the user is asked to type a prevalence (0 to 100) before running.

**Carrying capacity (K)**

- K belongs to the species, not the virus. The site takes `K_min` and `K_max` from **the first row** for that species and ignores the K values on its later rows.
- If either value on that first row is `NA` or blank, the user is asked to type a K range before running.
- Keep `K_min` and `K_max` identical on every row of a species, as the current file does. Then the first-row rule cannot surprise you.

**Hints**

When a user has to type a value, the form shows a "Typical" range. That range is the smallest and largest value found across the whole file, so one extreme row changes the hint for everyone.

### Automatic species detection

When a user uploads a presence file, the site tries to pick the species for them. It takes the first two words of the file's layer name, split on underscores, and looks them up in the CSV. For example a file whose layer is named `abrothrix_longipilis_(waterhouse_1837)_presence` matches the species `abrothrix longipilis`.

For this to work, `Species` must be exactly two words: genus and species, with no authority or subspecies.

## Rules for a valid file

- Save as plain CSV. From Excel, choose **CSV UTF-8 (Comma delimited)**.
- **No commas inside a value.** The site splits each row on every comma, even inside quotes. A species written as `Abrothrix longipilis (Waterhouse, 1837)` shifts every later column and corrupts the row.
- No line breaks inside a value.
- Use a full stop for decimals: `4.5`, not `4,5`.
- Quotation marks around values are fine. They are removed.
- Blank lines are ignored.
- Write `NA` (or leave the cell empty) where there is no estimate. Do not write `0` unless the value really is zero.
- `Prevalence` must be between 0 and 100. `K_min` and `K_max` must be 0 or more, and `K_max` must not be smaller than `K_min`. The site does not check values in the file, so an out-of-range value is sent as it is and the run is rejected when it is submitted.

## Worked examples

### Add a new study for an existing species and virus

Add one row. Copy the species and virus spelling and the K values from the existing rows.

```csv
abrothrix longipilis,Orthohantavirus andesense,2.7,Seroprevalence,102.28,149.26
```

The mean prevalence for that pair now includes 2.7.

### Add a new virus for an existing species

Add a row with the new virus name. Copy the K values from the species' existing rows.

```csv
abrothrix longipilis,Orthohantavirus example,6.0,PCR,102.28,149.26
```

The new pathogen appears as a checkbox when that species is selected.

### Add a new species

Add at least one row. The species appears in the Run Models species list.

```csv
calomys musculinus,Junin virus,3.2,Seroprevalence,40,120
calomys musculinus,Junin virus,5.0,PCR,40,120
```

Here the mean prevalence is 4.1%, sent to the model as 0.041, with K from 40 to 120.

### Add a pairing with no published estimate

Use `NA`. The pathogen is listed and the user supplies the missing value.

```csv
calomys laucha,Junin virus,NA,NA,NA,NA
```

### Change a species' carrying capacity

Change `K_min` and `K_max` on **every** row of that species, so the first row and the rest agree.

### Remove a virus or a species

Delete its rows. A species with no rows left disappears from the Run Models list.

## Making the new virus look right in results

When a run finishes, the site shows each FOI layer with a name, a colour and a legend range. It looks these up in [the catalog](catalog.md) using the virus name in lowercase with spaces replaced by underscores. For example `Orthohantavirus andesense` is looked up as `orthohantavirus_andesense`.

- If the catalog has that key, its `name`, `color` and `foi_range` are used.
- If not, the layer still shows, with a default colour and the general FOI range of 0 to 0.05. Values above the range all show in the darkest colour.

So when you add a virus to the CSV, also add it to `viruses` in `catalog.json` with a suitable `foi_range`. See [Catalog](catalog.md#add-a-virus).

## Two readers, one difference

The model worker can also read this CSV itself, but only as a fallback for requests that do not include pathogen values. The website always sends the values, so this path is not used by the site.

The fallback (`load_foi_params` in `src/atlasarena/foi/params.py`, in `atlasarena-model-infra`) differs from the website in one way: it averages `K_min` and `K_max` across a species and virus pair's rows, where the website takes the first row. If every row of a species carries the same K, the two agree.

## Check before you upload

1. Open the file in a text editor, not only in Excel, and confirm the header row is exactly `Species,Virus,Prevalence,Test,K_min,K_max`.
2. Search for `,"` followed by text containing a comma, or simply count that every row has the same number of commas as the header.
3. Sort by `Virus` and scan for near-duplicate spellings.
4. Download the current file from S3 as a backup.
5. Upload, then reload the Run Models tab and select a species you changed.

## Related

- [S3 data](s3-data.md): uploading, checking and restoring a previous version
- [Model reference](model-reference.md#force-of-infection): how prevalence and K enter the FOI calculation
- [Troubleshooting](troubleshooting.md)
