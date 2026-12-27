---
mdblocks: 1
kind: composite
ports:
  in:
    schema: Json
  out:
    invoices: Table
    line_items: Table
    review: Table
    workbook: Bytes
params:
  folder:
    dtype: string
    default: "samples/invoices"
card:
  usage:
    - workflow
  field: Data processing / Tables / Extraction
---

# Invoices to spreadsheet

**Turn a folder of invoices, PDFs or scans, into one spreadsheet.** Each file
is read once: a digital PDF from its text layer, a scan or photo by OCR on your
own machine. Then the fields in `schema.json` are pulled out by
pattern. You get a table of invoices, a table of line items, a review table and
an Excel workbook holding all three.

Nothing leaves the machine and nothing is guessed. A file goes to `review` when
a required field is missing, a line's quantity times its price isn't its
amount, the lines don't add up to the subtotal, or the subtotal plus tax isn't
the total.

Every step is cached by its inputs. Add ten invoices to a folder of a thousand
and only those ten are read; edit a pattern in the schema and only extraction
reruns.

```mdb-wire
import assemble
import collect
import export
import extract
import per_document

collect.documents -> per_document.documents

per_document.text -> extract.text
@in.schema -> extract.schema
@in.schema -> assemble.schema
extract.records -> assemble.records

assemble.invoices -> export.invoices
assemble.line_items -> export.line_items
assemble.review -> export.review

assemble.invoices -> @out.invoices
assemble.line_items -> @out.line_items
assemble.review -> @out.review
export.workbook -> @out.workbook
```

## Try it

```sh
mdb run tables/invoices-to-spreadsheet --preset tables/invoices-to-spreadsheet/presets/samples.yaml
```

The samples are nine invented invoices: six digital PDFs, two scans and a phone
photo. Two land in `review`: one whose total doesn't add up, and one scan on
which OCR misses a quantity. The first run downloads the Python packages, which
take about 450 MB of disk. No AI account is needed.

## Use your own invoices

Press **Run**, set `folder` to your folder's full path, and run. Invoices with the
samples' labels work as they are: `Invoice No` or `Invoice Number`, `Invoice Date`, a
table headed `Description`, quantity, unit price and amount, then `Subtotal`, `Tax:`
and `Total`. Quantities must be whole numbers and amounts written as `1,250.00`.

The vendor is the first line of the page, so check that column when your invoices have a
heading above the name. An invoice with no due date or currency lands in `review`: take
`required` off that field in `schema.json` if yours never have one.

An invoice with other labels lands in `review` with what wasn't found. To read
it, change the patterns in `schema.json`, which are regular expressions, or ask a
coding agent to. A date written only in numbers, such as `12/05/2026`, lands there too, since
it can be May or December: add `%m/%d/%Y` or `%d/%m/%Y` to `date_formats`.

To see the results, open the folder in `mdb ui` and pick the Site tab, or
build a static copy with `mdb site build tables/invoices-to-spreadsheet -o out`. The
page shows the counts, the review list and every invoice; the workbook is the
`workbook` output.
