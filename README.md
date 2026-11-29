# Bureau of Fitness Standards — fitness standards and policy documents

This repository is a public, citable snapshot of the standards and policy
documents of the [Bureau of Fitness Standards (BFS)](https://bureauoffitness.org),
retrieved from the live website on 29 November 2026 (America/New_York).

The official PDF (or spreadsheet) of each document is authoritative. The
Markdown files are reading copies for review, search and citation. If a
Markdown file and its official file differ, follow the official file.

The current edition of every document is listed on the
[Transparency and Document Register](https://bureauoffitness.org/transparency.html)
page. Printed or downloaded copies are uncontrolled.

## What BFS is

The Bureau of Fitness Standards (BFS) is an independent, not-for-profit
standards-setting, personnel-certification and provider-accreditation body
operated under Active India Health and Fitness Trust. BFS sets competency
standards for fitness professionals, accredits training providers and
academies against its published Provider Quality Standard, and certifies
individuals through independent examinations.

BFS’s personnel certification schemes are structured in line with ISO/IEC
17024; NABCB accreditation is being pursued. BFS does not currently hold
accreditation to ISO/IEC 17024. Formerly accredited by NABET (QCI), No.
PCB007, for certification of persons under ISO/IEC 17024:2012 (2018 to
2021).

Website: <https://bureauoffitness.org>  
Contact: <info@bureauoffitness.org> · <accreditation@bureauoffitness.org>

## How documents are numbered and versioned

BFS-POL-14 (Document Control Procedure) sets the following prefixes:

| Prefix | Type |
| --- | --- |
| BFS-GOV | Governance documents |
| BFS-TOR | Committee terms of reference |
| BFS-POL | Policies and procedures |
| BFS-STD | Competency standards and schemes |
| BFS-FRM | Forms |
| BFS-TPL | Templates |
| BFS-RPT | Reports |

The published document register also uses additional codes that appear on
the issued files, including BFS-STD-1369 (the personnel competency
standards, family 1369), BFS-CPD (the CPD Framework), BFS-SCH-01 (the CPD
Provider Accreditation Scheme) and BFS-AGR-01 (a specimen provider
agreement).

Personnel competency standards in family 1369 are published as:

- **S101** Fitness Trainer (Level 1)
- **S102** Yoga Trainer (Level 1)
- **S104** Strength and Conditioning Coach (Level 2)
- **S103** Biomechanics and Movement Specialist (Level 3)

The consolidated official text of S101–S104 is
[BFS Competency Standards, Edition 1.0](standards/BFS-Competency-Standards-Ed1.md)
([PDF](standards/pdf/BFS-Competency-Standards-Ed1.pdf)). Individual scheme
pages from the website are also included as reading copies.

Each document shows its code, edition, issue date, owner and review cycle.
Edition 1.0 documents issued before the committees are constituted are
marked “interim” and are to be ratified by the Governing Board. Several
documents issued on 18, 19 or 21 November 2026 are marked “corrected 28
November 2026”. Every document is reviewed at least every three years, or
sooner if the document says so. Drafts are marked DRAFT. Superseded
editions are withdrawn from use and kept in an archive.

The methodology for building and revising the personnel schemes is
[BFS-STD-01 Job Task Analysis Methodology](standards/BFS-STD-01-Job-Task-Analysis-Methodology.md).

## Contents of this repository

- [`standards/`](standards/) — competency standards, methodology, terms of
  reference, policies, governance documents and the CPD Framework, as
  Markdown, with official PDFs in [`standards/pdf/`](standards/pdf/).
- [`forms/`](forms/) — published forms, templates and spreadsheets
  (supporting documents from the same public register).
- [`SHA256SUMS`](SHA256SUMS) — SHA-256 checksums of the official files
  retrieved from the website.
- [`CHANGELOG.md`](CHANGELOG.md) — the editions included in this snapshot.

A document-by-document list, with source URLs, is in
[`standards/README.md`](standards/README.md).

## Documents published on the website but not included here

Three published PDFs contain wording that this archive does not carry, so
they are omitted. They remain available on the website:

| File | Source | Reason omitted |
| --- | --- | --- |
| BFS-AGR-01 Provider Agreement (specimen) | https://bureauoffitness.org/docs/BFS-AGR-01-Provider-Agreement.pdf | The specimen names a specific Indian city that BFS public materials are not to specify, and it uses a prohibited accreditation-claim phrase (in a clause forbidding providers to describe the accreditation that way). |
| BFS-SCH-01 BFS CPD Provider Accreditation Scheme | https://bureauoffitness.org/docs/BFS-SCH-01-CPD-Provider-Accreditation-Scheme.pdf | The scheme text uses a prohibited accreditation-claim phrase (in a clause forbidding providers to describe the accreditation that way). |
| Institute Accreditation Application Pack (pack edition 1.3) | https://bureauoffitness.org/docs/BFS-Institute-Accreditation-Application-Pack.pdf | The published pack states a founding year for BFS that this public copy is not allowed to carry, and it uses prohibited accreditation-claim phrases (in a clause forbidding applicants to describe BFS or themselves that way). |

A shorter file, `BFS-TPL-01-Impartiality-Risk-Register.pdf`, is also on the
server. It appears to be an incomplete copy of the official BFS-TPL-01
template. This repository includes the complete file linked from the
document register,
[`BFS-TPL-01-Risk-to-Impartiality-Register-Template.pdf`](forms/pdf/BFS-TPL-01-Risk-to-Impartiality-Register-Template.pdf),
and the spreadsheet format of the same template.

## Licence

The documents in this repository are licensed under
[CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/).
See [LICENSE](LICENSE). This licence was applied for this archive; it is
not printed on the source PDFs.

## How to cite

Until a Zenodo DOI is minted for a release of this repository, cite a
specific document from the website, for example:

> Bureau of Fitness Standards. (2026). *BFS Competency Standards* (Edition 1.0, family 1369). https://bureauoffitness.org/docs/BFS-Competency-Standards-Ed1.pdf

> Bureau of Fitness Standards. (2026). *BFS-STD-01 Job Task Analysis Methodology* (Edition 1.0, interim). https://bureauoffitness.org/docs/BFS-STD-01-Job-Task-Analysis-Methodology.pdf

A [CITATION.cff](CITATION.cff) file is included for software-citation
tools. After this repository is published on GitHub and archived on
Zenodo through the GitHub–Zenodo integration, please prefer the Zenodo DOI
for the version you used.

## Feedback

Normative text is changed only under BFS document control (see BFS-POL-14).
To comment on a published standard or policy, open a GitHub issue with the
[standard feedback template](.github/ISSUE_TEMPLATE/standard-feedback.md)
or write to <accreditation@bureauoffitness.org>. Please name the document
code, edition and clause.
