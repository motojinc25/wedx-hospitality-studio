<p align="center"><img src="docs/images/logo.png" width="112" alt="WeDX Hospitality Studio logo"></p>

<h1 align="center">WeDX Hospitality Studio</h1>

<p align="center">Keep the hotels' existing systems and start with one daily sales report.</p>

<p align="center">
  <a href="https://github.com/motojinc25/wedx-hospitality-studio/releases/latest"><b>Download for Windows</b></a> &middot;
  <a href="README.ja.md">日本語</a> &middot;
  <a href="#license">License</a> &middot;
  <a href="https://wedx.cc/solutions/hospitality-studio/">Product page</a>
</p>

WeDX Hospitality Studio turns the sales CSV files that each hotel's property management system (PMS) exports every
morning into **one daily sales report**: sales per hotel, the group total (or a provisional total while a hotel is
missing), the import status of every hotel and the source row of every number. It keeps each original file unchanged
(Bronze), standardizes the rows (Silver) and totals them by one agreed sales definition (Gold), all as Parquet files in
a workspace folder. One Windows application holds the whole flow, and everything runs on your PC: no network
connection, no account.

> **This repository holds the license, the terms and the releases of the Windows application. It holds no source
> code.** Current version: **0.9.0** (preview).

![The Report view: sales per hotel, the total, the import status, the source file and a 30-day chart](docs/images/report.png)

## What it does

- **Rules** -- one sales definition for the group (for example rooms revenue, tax excluded) and how a missing day is
  treated: a missing hotel is never counted as zero.
- **Mapping** -- link each hotel's CSV columns to the common fields in a node editor and preview the result with the
  real parser; every hotel keeps its own export layout and character set.
- **Ingestion** -- upload the morning's CSV files, see which days are received, missing, corrected or rejected over the
  last 14 business dates, confirm a real zero, rebuild from the kept originals.
- **Report** -- sales per hotel, the total or provisional total, a 30-day chart, the source rows behind a figure and
  the original file; copy the report as text.
- **Knowledge graph** -- the daily sales as an RDF graph with OWL 2 RL reasoning, ready queries and read-only SPARQL.
- **Tool console** -- try the read-only AI tool functions with their JSON schemas.
- **Samples** -- a sample workspace with two fictitious hotels, and sample CSV files made on demand for the days a hotel
  has not sent yet. Japanese and English user interface.

![The Ingestion view: the status board of the last 14 business dates and the receipts](docs/images/ingestion.png)

![The Knowledge graph view: the sync state and a ready query over the daily sales](docs/images/knowledge-graph.png)

## Download and install

1. Open the [latest release](https://github.com/motojinc25/wedx-hospitality-studio/releases/latest) and download
   `WeDXHospitalityStudio-0.9.0-win-amd64-setup.exe` and its `.sha256` file.
2. Optional: check the file. In PowerShell,
   `(Get-FileHash .\WeDXHospitalityStudio-0.9.0-win-amd64-setup.exe).Hash` must equal the first word of the
   `.sha256` file, and the file's digital signature (Motojin Investment, Inc.) must be valid.
3. Run the installer. Its first page shows the preview terms and the license; installing means you accept them. The
   application asks you to accept the terms once more at its first start.
4. Start WeDX Hospitality Studio and choose **Create sample workspace** (an empty folder). Then **Ingestion > Upload
   CSV**, pick the two files of the sample's inbox folder, and read the **Report**.

Requirements: Windows 10 (version 1809 or later) or Windows 11, 64-bit (x64). The installer brings everything it
needs; Python is not needed. No administrator rights are needed for an installation for the current user.

## License

WeDX Hospitality Studio is **source-available, not open source**. It is licensed under the
[PolyForm Noncommercial License 1.0.0](LICENSE), with a separate commercial license.

| You are | What you need |
|---|---|
| A person using it for personal study, research, experiments or hobby projects without any anticipated commercial application | Nothing more: free under PolyForm Noncommercial 1.0.0 |
| A charity, an educational institution, a public research organization, an environmental protection organization or a government institution exercising public authority | Nothing more: free under PolyForm Noncommercial 1.0.0 |
| A company of any size -- including a hotel or a hotel group, and including trying or evaluating it | A commercial license |
| A person using it for an employer, a client or your own business | A commercial license |
| A public enterprise (a company or utility owned by a state or a municipality) | A commercial license |
| Building it or its outputs into a product or service | A commercial license |

This table is a summary. [LICENSE](LICENSE), [LICENSE-COMMERCIAL.md](LICENSE-COMMERCIAL.md) and [NOTICE.md](NOTICE.md)
decide, and NOTICE.md states how the Licensor reads "government institution". For a commercial license, use the
contact form at https://wedx.cc (in Japan also https://motojin.com).

The preview is provided on the terms in [TERMS.txt](TERMS.txt), which the application and the installer show before
first use. Its reports are aids for the daily sales work, not accounting records.

## Notices

- Third-party components and their licenses: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md); the installed program
  also carries the full table in `third-party-notices.txt` and the license files in `licenses\`.
- The sample hotels and their figures are fictitious.
- The logo is not licensed under PolyForm; all rights reserved ([docs/images/LICENSE-LOGO.txt](docs/images/LICENSE-LOGO.txt)).

## Questions and reports

- A bug or a problem with the installer: open an [issue](https://github.com/motojinc25/wedx-hospitality-studio/issues/new/choose). Please never
  attach a hotel's CSV file, a report or any guest or sales data; the sample workspace reproduces most problems.
- A security problem: see [SECURITY.md](SECURITY.md).
- A commercial license, an evaluation or anything else: the contact form at https://wedx.cc (in Japan also
  https://motojin.com).

Copyright (c) 2026 Motojin Investment, Inc. dba WeDX Digital Twins Solutions (https://wedx.cc).
