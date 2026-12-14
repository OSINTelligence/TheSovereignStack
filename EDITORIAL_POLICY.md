# Editorial and corrections policy

How *The Sovereign Stack* changes after publication, and how each change is shown to readers. Adopted 2026-12-12.

## Versions

- **The live site is the current text of the record.** Its source is the `docs/` folder of this repository. Every change to it is a reviewed pull request, and the full history of every page is public here.
- **Deposited versions are frozen on Zenodo.** Each has its own version DOI. Record v1.1.0 (2026-09-05) is [10.5281/zenodo.22316161](https://doi.org/10.5281/zenodo.22316161). The concept DOI [10.5281/zenodo.22316158](https://doi.org/10.5281/zenodo.22316158) always resolves to the latest version.
- **[CHANGELOG](CHANGELOG.md)** states in plain words every change made since the last deposit.

## How a change is made

Each change is prepared on a branch and opened as a pull request. The author checks it on a rendered preview of the site and merges it; merging publishes.

Changes are prepared with AI assistance under the author's direction. The author reviews and merges every one, and is accountable for the record, as each chapter's disclosure states.

## Kinds of change, and how each is shown

| Kind | Examples | How it is made | How it is shown |
| --- | --- | --- | --- |
| 1. Presentation | Links, formatting, typography, consistent titles and front matter; back-matter lines (citation, availability, funding, license) | In place | CHANGELOG |
| 2. Wording | A clearer sentence that changes no claim | In place | CHANGELOG |
| 3. Substance | A changed claim, number, result or conclusion; new material | In place | A dated entry in the chapter's revision history at the foot of the page, saying what changed and why; CHANGELOG |
| 4. Sealed evidence | Seal records, pre-registrations, quoted sidecars and receipts | Never edited | If an error is found, a dated annotation is placed beside the sealed text, which stays as sealed |
| 5. System Updates | Dated update sections appended to chapters before this policy | May be folded into the chapter body | Revision history entry; CHANGELOG |

**A correction is never silent.** If a number or claim a reader may have quoted changes, the page itself says so.

## Chapter versions

Each chapter carries its own version. Between deposits, changes accumulate and are listed in the CHANGELOG. A chapter's version advances when the next record version is deposited, so every citation on the site stays true. The step follows the largest change the chapter received:

- **Patch** (x.y.**Z**): wording changes.
- **Minor** (x.**Y**.0): new material or a clarified scope.
- **Major** (**X**.0.0): a change to a headline claim or result.

Presentation changes alone do not change a version.

## Stable addresses

Page addresses and section headings are cited and linked, so they are kept stable:

- A page that must move gets a redirect from its old address.
- Heading text changes only when the heading itself is wrong.

## Reporting an error

Open an [erratum report](https://github.com/OSINTelligence/TheSovereignStack/issues/new/choose) with the page, the exact text and your evidence. Accepted corrections are made under this policy and link back to the report.

## Text written before this policy

Chapters written before 2026-12-12 say that their sealed body is unmodified and that later updates are appended. That was how the record kept its versions before this repository existed. As each of those chapters is revised, the statement is replaced with one that stays true: the text as sealed is preserved in the deposited record and in this repository's history.
