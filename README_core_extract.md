# MFCT 2019 – core macronutrient extract (v0.1, internal)

Source: Malawian Food Composition Table 2019 (MAFOODS / DNHA / LUANAR, edited by SAFOODS).
Status: **internal working copy. Do not publish until MAFOODS/LUANAR confirm permission.**

## What is in this extract

All 316 foods were read. 298 passed validation, 18 are quarantined.

| File | Rows | Purpose |
|---|---|---|
| `foods_core_clean.csv` | 298 | One row per food: identity, page, basis, flags, 8 core values with a status each |
| `food_nutrients_core_clean.csv` | 2,384 | Same values in long form (`food_code, nutrient_id, value, status`), loadable into `food_nutrients` in schema v0.1 |
| `foods_core_quarantine.csv` | 18 | Rows excluded for now, with the raw numbers as read and the reason |

Core values only: moisture, energy (kcal, kJ), nitrogen, protein, fat, total carbohydrate, available carbohydrate.
The other 34 components (fatty acids, fibre, sugars, minerals, vitamins, phytate) are **not** in this extract.

## Why only the core columns

The PDF text I could access has collapsed blank cells and numbers split across lines. Past the Fat column,
a value cannot be tied to its column with certainty. The core columns can be pinned down by arithmetic:

- kJ / kcal is about 4.11–4.25 (the table uses 17/37/17 vs 4/9/4), which locates the energy pair.
- N is followed by protein, then fat.
- Total carbohydrate is the value that makes kcal = 4·Prot + 9·Fat + 4·CHO (the book's own definition).

For the remaining 34 columns, parse the PDF with word coordinates (e.g. pdfplumber) from the original file.

## Validation rules applied

A row is quarantined if any of these fail:

1. Split number, e.g. `10. 7`, or glued number, e.g. `(0.00)0`.
2. No kcal/kJ pair found.
3. N and protein not identifiable.
4. Energy mismatch: kcal differs from 4P+9F+4C by more than about 2 kcal + 0.4%.
5. kJ mismatch: kJ differs from 17P+37F+17C by more than 1.5%.
6. Mass balance: moisture + protein + fat + carbohydrate above 100.6 g (per-100 g rows only; not applied to reconstituted formula per 100 mL).
7. Protein/N ratio outside 4.8–7.0 (the protein agrees with energy, so N or protein is suspect).

After validation, the largest energy residual among the clean rows is 4 kcal.

## Things to know when using the clean file

- Blank means missing in the book. It is never written as 0. 37 rows have no carbohydrate value: the book prints none
  (animal foods, oils), and protein + fat already explains the energy.
- `*_status`: `analysed` (plain), `assumed` (round brackets), `low_confidence` (square brackets), `missing` (blank).
- `is_brackets_name = 1` marks the 4 foods whose name is in `{ }*` (the book says the ash and some proximates did not add up).
  They are kept but flagged: MW01_0024, MW03_0040, MW03_0041, MW03_0042.
- `basis = 100mL` for the 24 reconstituted formula rows.
- `provenance` and `is_crude` are left empty. Font colour (borrowed data) and italics (crude values) do not survive text extraction.
- `warnings`: oils have blank N and protein in the book. Other rows carry a note about a 3-decimal token (probably a glued PUFA + cholesterol value).
  That does not affect the core columns, but it matters when the other columns are extracted.
- `name_en` / `name_local` are split from the printed name. The scientific name is still inside `name_en`.
- Recipe ingredient lists (`recipe_ingredients`, `recipe_meta`) are not extracted yet.

## Quarantined rows (18)

| Food code | Why |
|---|---|
| MW01_0003, MW01_0018 | Split number (`10. 7`, `71. 7`) |
| MW01_0012, MW05_0019, MW05_0023 | Glued number (`(0.00)0`, `(0)10.8`, `(0)13.9`) |
| MW01_0025, MW01_0036, MW01_0049, MW01_0050, MW04_0006 | Protein/N ratio outlier |
| MW03_0032 | Moisture 96.8 g gives a mass balance of 101.1 (fresh tilapia) |
| MW03_0037 | Mass balance 104.0 (also a `{ }*` row) |
| MW04_0036 | Mass balance 100.7 (tomato) |
| MW07_0013, MW07_0022, MW07_0035 | Baby jars: mass balance 101.5–101.8 |
| MW08_0001 | Fortificant premix: no usable energy values |
| MW08_0008 | Water: every value printed in round brackets, no usable energy pair |

## To resolve with MAFOODS / LUANAR

Ask for the master database or the original spreadsheet. It would settle every quarantined row, and also:

- the 4 `{ }*` rows,
- the `provenance` (font colour) and `is_crude` (italics) flags,
- the blank carbohydrate cells in animal foods and oils (zero or missing).

Water (MW08_0008) is an ingredient in most recipes. It is quarantined only because its values are all bracketed assumptions;
treat it as zero energy and zero macronutrients when the recipe tables are built.

## Reproduce

`build/parse_validate.py <root>` reads `data/raw_rows.psv` and writes the three CSVs. The raw file is the first numeric line
of each row as printed, including the split and glued numbers.
