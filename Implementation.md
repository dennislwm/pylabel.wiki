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
    trackmycollection_ledger.json
    lookups.json
  output/
    cards_avery_l7161_a4_18.pdf     (CSV stem + template stem)
  make.sh
  Makefile
  Pipfile
```

## CLI Interface

```
pipenv run python app/pipeline.py --csv <path> [--template <path>] [--out output] [--printer <name>] [--offset <int>] [--force]
```

| Arg | Default | Notes |
|---|---|---|
| `--csv` | required | Input card data; output filename derived from this |
| `--template` | `templates/avery_l7161_a4_18.html` | Jinja2 HTML template; filename must end with `_<media>_<count>.html` |
| `--out` | `output` | Output folder; created silently if missing |
| `--printer` | none | CUPS printer name; if omitted, PDF is written but not printed |
| `--offset` | `0` | Integer added to expense and price_menu cents before QR encoding |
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
| `make dry-ledger [OFFSET=N]` | Run pipeline on `input/ledger.csv` without printing |
| `make run-ledger [OFFSET=N]` | Run pipeline on `input/ledger.csv` and print |
| `make run [OFFSET=N]` | Run pipeline with default printer (`CSV=input/cards.csv`) |
| `make dry-run [OFFSET=N]` | Run pipeline without printer (`CSV=input/cards.csv`) |
| `make test` | Run test suite |
| `make clean` | Remove pipenv venv, `__pycache__`, output PDFs |

### Ledger Workflow

```
make stage-ledger [TAIL=30]          # export + convert → input/ledger.csv
# inspect and curate input/ledger.csv (delete rows not wanted for print)
make dry-ledger [OFFSET=N]           # generate PDF, inspect layout
make run-ledger [OFFSET=N]           # print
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
| `owner` | yes | Who owns the item (e.g. `dennislwm`) |
| `set` | yes | Combined set code and name (e.g. `SV08 Surging Sparks`) |
| `date` | no | Purchase date (pass-through from Coda; not in QR or label) |
| `type` | yes | Composite field; format varies by category (see below) |
| `platform` | no | Where purchased (`Shopee`, `Amazon.sg`, `eBay`, `Facebook`) |
| `vendor` | no | Who sold it (seller name or shop) |
| `expense` | yes, offset-encoded | Purchase cost in dollars (`297.91`); pipeline converts to cents then adds offset |
| `price_menu` | yes, offset-encoded | Sell price in dollars; omitted from QR if blank |
| `url` | yes | PriceCharting URL; derived by `convert.py` for sealed English sets; blank otherwise |

## `type` Field Format

| Category | Format | Example |
|---|---|---|
| Sealed | product name | `Booster Box`, `ETB` |
| Singles | `character \| card_number` | `Charizard ex \| 125` |
| Graded | `grade \| character \| card_number` | `PSA 10 \| Charizard V \| 154` |

## QR Payload Format

Each field on its own line. `|` appears only inside the `type` field.

```
Owner: dennislwm
Set: SV08 Surging Sparks
Type: Charizard ex | 125
In: 3250
Out: 4500
https://www.pricecharting.com/...
```

`In` and `Out` are `expense` and `price_menu` each converted to cents and incremented by `--offset`.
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
| `--mapping` | yes | Per-table JSON mapping file (e.g. `mappings/trackmycollection_ledger.json`) |
| `--input` | yes | Raw Coda export CSV (e.g. `../13coda-cli/app/output/ledger.csv`) |
| `--output` | yes | Pipeline-ready CSV (e.g. `input/ledger.csv`) |
| `--tail` | no | Output only the N most recent rows by date descending; default = all rows |

Derivation rules applied by `convert.py`:

| Pipeline column | Source | Rule |
|---|---|---|
| `owner` | `Player` first token | Match against `owner_codes` in `lookups.json`; default `dennislwm` |
| `type` | `Type` | Pass through for sealed; blank for `Raw` and `PSA*` rows |
| `url` | `Set` + `Type` | Derived for sealed English sets; blank for `Raw`, `PSA*`, `JP`/`KR`/`ME` prefixed sets |

## Sample CSV

`input/cards.csv` -- 15 rows (5 sealed, 5 singles, 5 graded). Fabricated using Coda export as reference. No Japanese products. Owners: `dennislwm` (9), `alice` (3), `bob` (3).
