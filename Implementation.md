# Implementation

Path C pipeline: CSV -> QR codes -> Avery 6572 label sheet PDF -> CUPS printer.

## File Structure

```
13pylabel/
  app/
    pipeline.py
  input/
    cards.csv
  output/
    cards.pdf  (idempotent: output name matches input name)
  make.sh
  Makefile
  Pipfile
```

## CLI Interface

```
pipenv run python app/pipeline.py --csv <path> [--out output] [--printer <name>] [--offset <int>] [--force]
```

| Arg | Default | Notes |
|---|---|---|
| `--csv` | required | Input card data; output filename derived from this |
| `--template` | `templates/avery_6572_letter_15.html` | Jinja2 HTML template; filename must end with `_<media>_<count>.html` |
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
| `make run` | Run pipeline with default printer |
| `make dry-run` | Run pipeline without printer (PDF only) |
| `make clean` | Remove pipenv venv, `__pycache__`, output PDFs |

## make status Checks

| Check | Tool |
|---|---|
| pipenv installed | `pipenv --version` |
| venv ready | `pipenv --venv` |
| cairo (required by weasyprint) | `brew list cairo` |
| pango (required by weasyprint) | `brew list pango` |
| lp available | `which lp` |
| printer available | `lpstat -p <PRINTER>` |

Default printer: `HP_LaserJet_M211dw__486E30__20221016133708`

## CSV Columns

| Column | In QR | Description |
|---|---|---|
| `owner` | yes | Who owns the item (e.g. `dennislwm`) |
| `set` | yes | Combined set code and name (e.g. `SV08 Surging Sparks`) |
| `type` | yes | Composite field; format varies by category (see below) |
| `platform` | no | Where purchased (`Shopee`, `Amazon.sg`, `eBay`, `Facebook`) |
| `vendor` | no | Who sold it (seller name or shop) |
| `expense` | yes, offset-encoded | Purchase cost in dollars (`297.91`); pipeline converts to cents then adds offset |
| `price_menu` | yes, offset-encoded | Sell price in dollars; pre-calculated in CSV; omitted from QR if blank |
| `url` | yes | PriceCharting URL; pre-composed in CSV |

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
[QR code, 1.5in × 1.5in]
dennislwm · SV08 Surging Sparks    ← owner · set (7pt, overflow: ellipsis)
Charizard ex | 125                  ← type (7pt, overflow: ellipsis)
```

## Avery 6572 Layout

| Parameter | Value |
|---|---|
| Sheet | 8.5" x 11" letter |
| Labels | 3 cols x 5 rows = 15 per sheet |
| Label size | 2.625" x 2" (66.7 x 50.8mm) |
| Page margins | 0.5in top/bottom, 0.21875in left/right |
| Column gap | 0.09375in |
| Row gap | 0 |
| QR image | 1.5in × 1.5in, base64-inlined (PDF is self-contained) |
| QR scale | 10px per module, error level M |

## Sample CSV

`input/cards.csv` -- 15 rows (5 sealed, 5 singles, 5 graded). Fabricated using Coda export as reference. No Japanese products. Owners: `dennislwm` (9), `brigette` (3), `sebastian` (3).
