---
mdblocks: 1
kind: composite
ports:
  in:
    sources: Json
  out:
    report: Json
params:
  folder:
    dtype: string
    default: "samples/alder-pine/period-2"
  week_ending:
    dtype: string
    default: "2026-11-22"
card:
  usage:
    - workflow
  field: Data processing / Reports / Dashboards
---

# Campaign performance

**Which of a client's campaigns gained qualified sales at a cost worth paying?**
Put a client's ad-spend, CRM and sales exports in one folder, as CSV files
with whatever headers each tool writes. This workflow merges them into one
weekly report: spend, qualified sales, cost per qualified sale and margin
after spend for each campaign, and whether to scale, hold or cut it.

`sources.json` says which headers each tool writes, how it
writes dates, and in what currency. The folder's `client.json` names the
client, the report currency and the target cost per qualified sale. Amounts
are converted at the rates in the folder's rate file; nothing is fetched and
nothing leaves the machine.

Put last week's report in the folder as `previous-report.json` and the report
also says which recommendations changed since, and whether a corrected export
or the new week changed them. The folder is read on every run, and every
step after that is cached: replace one export and only that file is decoded
again before the report reruns. A row that can't be
used is listed under review, never guessed.

```mdb-wire
import collect
import per_file
import report

collect.exports -> per_file.exports

per_file.files -> report.files
@in.sources -> report.sources
collect.client -> report.client
collect.previous -> report.previous

report.report -> @out.report
```

## Try it

```sh
mdb run reports/campaign-performance --preset reports/campaign-performance/presets/default.yaml
mdb run reports/campaign-performance --preset reports/campaign-performance/presets/period-1.yaml
```

The samples are invented exports for Alder & Pine Outfitters over two weeks. `period-1` is the
first week's report. The folder `default` reads holds that report, a new week of
exports and a corrected sales export from three weeks back: one refund grew,
and Shopping - Boots moves from scale to cut. `presets/second-client.yaml` runs a
second client whose report is in euros.

To see the report, open the folder in `mdb ui` and pick the Site tab.

A built site carries the run history of the project it is built from, so
give each client their own project before you send one a copy: a folder with
an `.mdblocks/project.toml`, a copy of this workflow and that client's preset. Then
build the dated copy after their run:

```sh
mkdir -p clients/harbor-lane/.mdblocks && cd clients/harbor-lane
printf '[project]\nid = "harbor-lane"\n' > .mdblocks/project.toml
cp -R ../../reports/campaign-performance campaign-performance
mdb run campaign-performance --preset campaign-performance/presets/second-client.yaml
mdb site build campaign-performance -o sites/2026-11-22
```

## Use your own exports

1. Make a folder for the client and put its exports there as CSV files. Save an
   Excel sheet as CSV first. There must be ad spend, CRM leads and sales, and
   currency rates when an export is in another currency than the report.
2. Copy `client.json` from `samples/alder-pine/period-1` into the folder, and
   change the name, the currency and the target cost per qualified sale.
3. Check the headers. Each export needs the ones in this table, in any order,
   and may have others. When yours differ, rename them in the export, or change
   `sources.json` once to your tool's headers, date format and won stage.
4. Press **Run**, set `folder` to the folder's full path and `week_ending` to
   the period's last day, as `2026-11-22`, and run.

| Export | Headers | Dates look like |
|---|---|---|
| Google Ads | Day, Campaign, Cost, Currency code | 2026-11-22 |
| Meta Ads, in euros | Reporting starts, Campaign name, Amount spent (EUR) | 22/11/2026 |
| CRM leads | Lead ID, Created, UTM Campaign, Stage, Deal ID | 11/22/2026 10:00 |
| Sales | order_id, deal_id, order_date, revenue, cost_of_goods, refunded, currency | 2026-11-22 |
| Rates | date, currency, rate | 2026-11-22 |

A sale counts for a campaign when its deal is on a lead whose stage is
`Closed Won`. The run stops and says why when no file has the headers for ad
spend, for leads or for sales, when none of their rows can be read, or when no lead
has a won stage. Read **Needs a look before sending** on the page before you use the
figures: any other export or row left out is named there.

Keep each report for next week, from the client's project:

```sh
cp "$(mdb runs show latest --block report --port report --object-path)" <client folder>/previous-report.json
```
