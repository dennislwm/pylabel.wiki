# Implementation

Path C pipeline: CSV -> QR codes -> Avery 6572 label sheet PDF -> CUPS printer.

## File Structure

```
13pylabel/
  app/
    pipeline.py
    convert.py
  input/
    cards.csv
    ledger.csv              (output of make stage-ledger)
  mappings/
    trackmycollection_pylabel_ledger.json
    lookups.json
  output/
    cards_avery_l7161_a4_18.pdf     (CSV stem + template stem)
  make.sh
  Makefile
  Pipfile
```

## CLI Interface

```
pipenv run python app/pipeline.py --csv <path> [--template <path>] [--qr-template <path>] [--out output] [--printer <name>] [--offset <float>] [--start-label <int>] [--show-cents] [--force]
```

| Arg | Default | Notes |
|---|---|---|
| `--csv` | required | Input card data; output filename derived from this |
| `--template` | `templates/avery_l7161_a4_18.html` | Jinja2 HTML label template; filename must end with `_<media>_<count>.html` |
| `--qr-template` | `templates/qr_payload.txt` | Jinja2 QR plaintext-payload template; independent of the HTML label template, no filename convention |
| `--out` | `output` | Output folder; created silently if missing |
| `--printer` | none | CUPS printer name; if omitted, PDF is written but not printed |
| `--offset` | `0` | Dollars, added to expense/price/price_menu before QR encoding; stays dollars-denominated regardless of `--show-cents` (see Conventions.md) -- a runtime print-run value, not per-table config, so it stays in Python rather than in the mapping file or the QR template |
| `--start-label` | `1` | Pads `N-1` blank grid cells before the real cards, to resume a partially-used sheet |
| `--show-cents` | off | Display `In`/`Out`/`Price` as raw cents (`828000`) instead of the default dollars (`8280.00`) |
| `--force` | off | Bypass hard error when CSV has fewer than sheet batch minimum |

## Print Behaviour

| `--printer` set | Behaviour |
|---|---|
| yes | PDF written, then sent to printer via `lp` |
| no | PDF written, print skipped (implicit dry-run) |

## Make Targets

| Target | Description |
|---|---|
| `make install` | `pipenv install` from Pipfile |
| `make status` | Check system deps, venv, and printer |
| `make stage-ledger [TAIL=N]` | Export Ledger from Coda + convert to `input/ledger.csv` |
| `make dry-ledger [OFFSET=N] [START_LABEL=N]` | Run pipeline on `input/ledger.csv` without printing |
| `make run-ledger [OFFSET=N] [START_LABEL=N]` | Run pipeline on `input/ledger.csv` and print |
| `make dry-graded [OFFSET=N] [START_LABEL=N]` | Run pipeline on `input/pylabel-graded.csv` without printing |
| `make run-graded [OFFSET=N] [START_LABEL=N]` | Run pipeline on `input/pylabel-graded.csv` and print |
| `make run [OFFSET=N] [START_LABEL=N]` | Run pipeline with default printer (`CSV=input/cards.csv`) |
| `make dry-run [OFFSET=N] [START_LABEL=N]` | Run pipeline without printer (`CSV=input/cards.csv`) |
| `make test` | Run test suite |
| `make clean` | Remove pipenv venv, `__pycache__`, output PDFs |

### Ledger Workflow

```
# curate in Coda: tick Printed on rows already printed (ADR-008); un-Printed rows are what gets exported
make stage-ledger [TAIL=30]                       # export + convert → input/ledger.csv (Printed rows filtered out)
make dry-ledger [OFFSET=N] [START_LABEL=N]        # generate PDF, inspect layout
make run-ledger [OFFSET=N] [START_LABEL=N]        # print
```

## make status Checks

| Check | Tool |
|---|---|
| pipenv installed | `pipenv --version` |
| venv ready | `pipenv --venv` |
| cairo (required by weasyprint) | `brew list cairo` |
| pango (required by weasyprint) | `brew list pango` |
| lp available | `which lp` |
| printer available | `lpstat -p <PRINTER>` |

Default printer: `HP_LaserJet_M211dw__XXXXXX__XXXXXXXXXXXXXXXX`

## CSV Columns

| Column | In QR | Description |
|---|---|---|
| `refid` | yes, if present | Provenance number tracing back to the source Coda row; omitted from QR if blank |
| `owner` | yes | Who owns the item (e.g. `dennislwm`) |
| `set` | yes | Combined set code and name (e.g. `SV08 Surging Sparks`) |
| `date` | no | Purchase date (pass-through from Coda; not in QR or label) |
| `type` | yes | Composite field; format varies by category (see below) |
| `platform` | yes, if present | Where purchased (`Shopee`, `Amazon.sg`, `eBay`, `Facebook`); omitted from QR if blank |
| `vendor` | yes, if present | Who sold it (seller name or shop); omitted from QR if blank |
| `qty` | no | Quantity; `1` unless computed from a bulk `Qty`/`Price` purchase |
| `price` | no | Unit price; equals `expense` when quantity is `1` |
| `expense` | yes, offset-encoded | Purchase cost in dollars; `Qty * Price` when both present in Coda, else the flat `Expense` value; pipeline adds `--offset` (dollars) then renders as dollars by default or raw cents with `--show-cents` |
| `price_menu` | yes, offset-encoded | Sell price in dollars; currently always unset -- no source column exists in the live Coda table since `Sale` was dropped; omitted from QR when blank |
| `url` | yes | PriceCharting URL; derived by `convert.py` for sealed English sets; blank otherwise. Not sourced from Coda -- deliberately kept out of the curation table (too hard to maintain by hand); a future derivation using language/set/type/character is deferred |

## `type` Field Format

| Category | Format | Example |
|---|---|---|
| Sealed | product name | `Booster Box`, `ETB` |
| Singles | `character \| card_number` | `Charizard ex \| 125` |
| Graded | `grade \| character \| card_number` | `PSA 10 \| Charizard V \| 154` |

## QR Payload Format

Rendered from `templates/qr_payload.txt` (Jinja2, selected via `--qr-template`). Each field on its own line; `|` appears only inside the `type` field. `Ref:` is the first line when `refid` is present. `Platform:` appears right after `Owner:` when present. `Qty:`/`Price:` appear only for bulk purchases (`qty > 1`); omitted for single-item rows to avoid duplicating `In:`.

```
Ref: 1251
Owner: dennislwm
Platform: Shopee
Set: SV08 Surging Sparks
Type: Charizard ex | 125
Qty: 3
Price: 1380.00
In: 4140.00
Out: 45.00
https://www.pricecharting.com/...
```

(with `--show-cents`: `Price: 138000`, `In: 414000`, `Out: 4500`)

`In`, `Out`, and `Price` are `expense`, `price_menu`, and `price` respectively, each converted to cents and incremented by `--offset` (dollars, converted to cents via `round(offset * 100)` so it stays fixed regardless of display mode). This arithmetic runs in `pipeline.py` (`build_payload`), not in the template -- `--offset` is a per-print-run CLI value, not per-table config, and Jinja's `round()` semantics differ from Python's, so rounding stays in code. `--show-cents` only picks the final display format (raw cents vs. dollars, default); the template only owns line structure and which lines appear, it never does arithmetic or formatting.
`Out` line is omitted if `price_menu` is blank in the CSV.

## Label Layout

```
[QR code, size varies by template]
dennislwm · SV08 Surging Sparks    ← owner · set (7pt, overflow: ellipsis)
Charizard ex | 125                  ← type (7pt, overflow: ellipsis)
```

## Available Templates

| Parameter | avery_6572_letter_15 | avery_l7161_a4_18 |
|---|---|---|
| Sheet | 8.5" x 11" letter | A4 (210mm x 297mm) |
| Labels | 3 cols x 5 rows = 15 per sheet | 3 cols x 6 rows = 18 per sheet |
| Label size | 66.7 x 50.8mm | 63.5 x 46.6mm |
| Page margins | 0.5in top/bottom, 0.21875in left/right | 8.1mm top/bottom, 7.4mm left/right |
| Column gap | 0.09375in | 2.4mm |
| Row gap | 0 | 0 |
| QR image | 1.5in × 1.5in (38.1mm) | 34mm x 34mm |
| QR scale | 10px per module, error level M | 10px per module, error level M |
| Stock | Avery 6572 (letter) | Avery L7161 (A4) |

## convert.py CLI

Converts a Coda table export CSV to a pipeline-ready CSV using a mapping file.

```
pipenv run python app/convert.py --mapping <path> --input <path> --output <path> [--tail <int>]
```

| Arg | Required | Notes |
|---|---|---|
| `--mapping` | yes | Per-table JSON mapping file (e.g. `mappings/trackmycollection_pylabel_ledger.json`) |
| `--input` | yes | Raw Coda export CSV (e.g. `../13coda-cli/app/output/ledger.csv`) |
| `--output` | yes | Pipeline-ready CSV (e.g. `input/ledger.csv`) |
| `--tail` | no | Output only the N most recent rows by date descending; default = all rows |

Rows are dropped before conversion according to the mapping's `filter` key -- a bare Jinja boolean expression (e.g. `"Printed != 'True'"`), compiled with `Environment.compile_expression()` and evaluated per row. Defaults to `"true"` (keep everything) when a mapping declares no `filter`. This is the print-status filter (ADR-008), applied in `convert.py`, not a Coda View.

`columns` entries are plain renames. `derived` entries are Jinja2 expression strings, rendered against the raw row plus `graded_prefixes`/`non_english_prefixes` (from `lookups.json`, registered as template globals) and the `type_slug`/`slugify`/`split_card_number` filters. The output CSV's column list (`OUTPUT_FIELDS`) is not hardcoded in `convert.py` -- it's computed as `columns.values() + derived.keys()` from the mapping file itself, so a mapping fully determines its own output schema.

Derivation rules in the current mapping (`trackmycollection_pylabel_ledger.json`):

| Pipeline column | Source | Rule |
|---|---|---|
| `owner` | `Owner` | Direct passthrough; typed by the user in Coda, no derivation |
| `expense` | `Qty`, `Price`, `Expense` | `Qty * Price` when both present, else the flat `Expense` value |
| `qty` | `Qty`, `Price` | `Qty` when both `Qty`/`Price` present, else `1` |
| `price` | `Price`, `Expense` | `Price` when both `Qty`/`Price` present, else `Expense` |
| `type` | `Type`, `Character` | Sealed: `Type` passthrough. Singles (`Type == Raw`): `Character` split into `character \| card_number` via `split_card_number` (splits on the trailing numeric token). Graded (`Type` starts with a `graded_prefixes` entry): `Type \| character \| card_number`, `Type` used as-is (no reformatting, e.g. `PSA10` not `PSA 10`) |
| `url` | `Set`, `Type` | Derived for sealed English sets only; blank for `Raw`, graded, and non-English-prefixed sets; never sourced from a Coda column |

## Sample CSV

`input/cards.csv` -- 15 rows (5 sealed, 5 singles, 5 graded). Fabricated using Coda export as reference. No Japanese products. Owners: `dennislwm` (9), `alice` (3), `bob` (3).
