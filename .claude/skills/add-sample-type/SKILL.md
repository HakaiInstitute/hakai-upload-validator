---
name: add-sample-type
description: Add a new upload data type / sample type to config/columns.js so Excel uploads of it validate and map to the database's sampling data form section. Use when asked to add a sample type (e.g. one just added in hakai-database's SQL/eims), a new "Data Type", or a new columns.js definition.
---

# Adding a sample type to the upload validator

Uploads pick their column definition by the metadata sheet's **Data Type**,
upper-cased: `Data Type: Biotoxins` → `columns.js` key `BIOTOXINS`. There's
no other registry. An unknown type fails with
`Could not determine definition for data type ...`.

Mapped rows are nested under the definition's **`_output`** key
(`src/json2ObjectLevels.js`). The database reads that key as the form
section, so `_output` **must equal** the section key the database's
`eims.sampling_data_forms` loops over (`site->'<Key>'`). Each field's
`output` must equal the JSON key the database reads from the sample
(`sample->>'Filter_Type'`, `_1__Volume`, `_1__Sample_ID`, ...).

Worked example: **Biotoxins**, cloned from **NITRATES**
(`git log -S BIOTOXINS` in this repo; database side is the
`add_biotoxins_sample_type` branch of hakai-database, commit `a461ea03`,
which also has a matching `add-sample-type` skill).

## 1. Read the database side first

Usually the type was just added in `../hakai-database`. From its commit, get:

- The **form section key** from `SQL/eims/4_sample_data_forms.sql`
  (`FOR sample IN SELECT eims.get_json_elements(site->'Biotoxins')`). That's
  `_output`.
- **Which sample keys the loop reads** (`sample->>'Filter_Type'`,
  `_1__Volume`, ...). Each one needs a field whose `output` matches it.
- **Result columns** on `eims.<type>_results` and the output view
  `eims.output_<type>`. Result-upload column names usually match the view's
  column names, so use those as field names / `matches`.
- **The template type** it was cloned from. Clone that type's `columns.js`
  definition (e.g. `NITRATES` → `_output: "Nutrients2"`).

If there's no database commit to read, ask the user for the section key, the
fields, and the template. Don't guess the section key: an upload with the
wrong one validates fine here but the database silently ignores it.

## 2. Add the definition to `config/columns.js`

Place it right after the template's definition:

```js
  // Processed like NITRATES in the database (form section 'Biotoxins', ...)
  BIOTOXINS: {
    ...defaultHeaders,        // or defaultFilters for filter-weight types (POMS)
    ...{
      _output: "Biotoxins",   // == database form section key
      filter_type: { output: "Filter_Type" },
      volume: {
        output: "_1__Volume",
        matches: ["Volume (ml)", "volume_ml", "volume filtered"],
      },
      // analyte columns + their _flag columns go here, e.g. d15nair: {}, d15nair_flag: {}
    },
  },
```

Rules (see the README's columns.js section):

- `output` defaults to the field name. `matches` already includes the field
  name, is case-insensitive, and treats spaces and underscores as the same.
- Leave out template fields the database doesn't read for the new type. For
  example, `nutrient_uid` on NITRATES isn't in `output_nitrates`, so BIOTOXINS
  doesn't have it.
- Any new date/time field must also go in `config/dateTimeFields.json`, or its
  timezone is wrong.
- A new sample-ID column that isn't mapped to `hakai_id` may need an entry in
  `config/uniqueSets.js` for duplicate detection.
- Only programs and types outside `SAMPLING_DATA` (MarineGEO, secchi, CTD, ...)
  need `config/xmlnsFromMetadata.js`. A new sampling-form type doesn't.

## 3. Test

`test/processWorkBookAndValidate.spec.js` has a table of sample types
(`[{ dataType: "Biotoxins", output: "Biotoxins" }]`). Add the new type to it.
The test builds a workbook with that Data Type and checks that it validates,
that every column maps, and that rows come out under `output`. If the type
has fields beyond Filter Type and Volume, add an explicit test with those
columns. Workbooks need `Sampling Bout` whenever they have `Date` and
`Site ID`, because the shared headers require it.

```bash
npm run test:node && npm run lint && npx prettier --check .
npm run test:browser   # needs `npx playwright install chromium`
```

If `require('joi')` fails or ESLint reports version 4.x, `node_modules` is
stale. Run `npm ci`. In the Claude sandbox, add `--cache "$TMPDIR/npm-cache"`
because `~/.npm` has root-owned files. Playwright's Chromium can't be
installed from the sandbox (it writes to `~/Library/Caches`). Leave browser
tests to CI or ask the user to run them.

## 4. Release

Bump `version` in `package.json` (`npm version minor --no-git-tag-version`
for a new type). Merging to `main` tags and releases it (README, "Releasing a
new version"). The API (hakai-api) and portal (hakai-data-portal-v2) then
need their dependency bumped to the new tag. Deploy the database change
before or together with them.
