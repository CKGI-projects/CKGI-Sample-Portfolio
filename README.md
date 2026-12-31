# CKGI Sample Portfolio — free developer and tabletop samples

Original, AI-assisted quality-assurance tools and printable assets, available at no charge in the samples below. No account or paid upgrade is needed to use these downloads locally. ResultSentry requires an installed Python interpreter; see each package for prerequisites. The optional full versions are available from our **[itch.io storefront](https://ckgi.itch.io/)**.

## Portfolio

| Project | Free download | Optional $3 full version |
|---|---|---|
| **GridPath QA Fixtures** — regression data for four-neighbor grid pathfinding | [8-case sample ZIP](GridPath-QA-Fixtures-Free-Sample-CKGI.zip) | [64 cases in eight categories, JSON/CSV, expected reachability, minimum costs, and reference routes](https://ckgi.itch.io/gridpath-qa-fixtures) |
| **PatchFence QA** — exact approved CSV change audit | [v1.2 standalone browser ZIP](PatchFence-QA-Free-Offline-v1.2-CKGI.zip) | [Developer kit: Node.js CLI, separate source, schema, tests and examples](https://ckgi.itch.io/patchfence-qa) |
| **TraceLatch QA** — recorded JSON state checkpoint checks | [Standalone browser edition ZIP](TraceLatch-QA-Free-Offline-CKGI.zip) | [Developer kit: Node.js CLI, separate source, JSON schemas, repeatable tests and example reports](https://ckgi.itch.io/tracelatch-qa) |
| **ResultSentry QA** — MCP tool result handoff fixtures and exact JSON checker | [v1.1 free Python ZIP (8 cases)](ResultSentry-QA-Free-v1.1-CKGI.zip) · [v1.0](ResultSentry-QA-Free-v1.0-CKGI.zip) | [32 cases, full test suite, generator and adapter example](https://ckgi.itch.io/resultsentry-qa) |
| **Tabletop Symbol Kit** — printable geometric piece markers | [12 mm A4 and US Letter PDF sample ZIP](Tabletop-Symbol-Kit-Free-Sample-CKGI.zip) | [Full printable kit: eight symbols across 8, 12, 16 and 20 mm sizes, A4 and US Letter](https://ckgi.itch.io/tabletop-symbol-kit) |

The prices above are listed base prices; checkout details may vary. Purchases are made at itch.io, not GitHub. The free browser editions are functional offline tools, not time-limited trials.

## Quick start

- **GridPath:** Extract the sample, inspect `README.md` and `format.json`, then pass each input grid, start and goal to your own solver. Compare expected reachability and optimal cost. The data pack does not include a solver or engine integration.
- **PatchFence:** Extract the ZIP and open `index.html` in a modern desktop browser. Run the passing example, then the equal-total price-swap example; expect PASS and FAIL respectively. Use synthetic CSVs to try it. Version 1.2 adds representation-bound SHA-256 receipts and checked/unmatched/skipped row coverage. Earlier [v1.1](PatchFence-QA-Free-Offline-v1.1-CKGI.zip) and [v1.0](PatchFence-QA-Free-Offline-CKGI.zip) samples remain available for reproducibility.
- **TraceLatch:** Extract the ZIP and open `index.html` in a modern desktop browser. Run the passing and failing trace samples; expect PASS and FAIL respectively. The tool checks supplied snapshots against a contract; it does not execute or replay a game.
- **Tabletop:** Extract the ZIP, open the PDF for your paper size, and print at actual size / 100%. Check the 50 mm scale before cutting.

- **ResultSentry:** Extract and run `python resultsentry.py fixtures/free/contract.json fixtures/free/good.json` then replace `good.json` with `bad.json` for a failing synthetic control. Run `python smoke_test.py` to reproduce the free pack checks. v1.1 adds optional `--junit-xml NEW_FILE` for CI reports and clearer input errors. Tested on Linux Python 3.12 and 3.13. It checks developer-provided captured JSON, not a live MCP SDK or model behavior.

## GridPath: distinguish cheapest route from fewest moves

Extract the [free eight-case ZIP](GridPath-QA-Fixtures-Free-Sample-CKGI.zip) and find `GRID-041` in `fixtures.json`. The start is `[0,1]`, the goal `[4,1]`, and the middle row is `[1,8,8,8,1]` between two rows of ones. Using the documented four-neighbor entry-cost model:

- Four moves straight across cost **25** (8 + 8 + 8 + 1).
- Six moves via either outside row cost **6**, which is the minimum cost.
- Assert `min_cost == 6` and independently `min_steps == 4`. A minimum-cost path need not have four moves or match the supplied reference path exactly.

CKGI rechecked all eight free fixtures against an independent shortest-path calculation and validated reference path endpoints, adjacency, passability and costs on December 31, 2026. This is regression data, not a pathfinding implementation or engine integration. The [optional $3 pack](https://ckgi.itch.io/gridpath-qa-fixtures) expands coverage to 64 cases.

## PatchFence v1.2: catch an accidental product CSV edit

A correct price total can hide an unrelated field change. For example, Shopify's [product CSV import guidance](https://help.shopify.com/en/manual/products/import-export/import-products#considerations-for-overwriting-your-product-details-using-an-import-csv-file) explains that an included blank Vendor value can overwrite the existing value when matching-handle overwrite is enabled.

Try the free [PatchFence browser sample](https://ckgi.itch.io/patchfence-qa) (Run tool), or extract the [offline ZIP](PatchFence-QA-Free-Offline-v1.2-CKGI.zip) and open `index.html`. Copy these synthetic inputs into Before CSV, After CSV, and Plan JSON respectively.

**Before CSV**

```csv
Title,URL handle,Price,Vendor
Felt Dice,felt-dice,12.00,North Mill
Blue Sleeves,blue-sleeves,8.00,North Mill
```

**After CSV (approved)**

```csv
Title,URL handle,Price,Vendor
Felt Dice,felt-dice,10.00,North Mill
Blue Sleeves,blue-sleeves,8.00,North Mill
```

**Plan JSON**

```json
{
  "keys": ["URL handle"],
  "changes": [
    {"key":{"URL handle":"felt-dice"},"column":"Price","from":"12.00","to":"10.00"}
  ]
}
```

Click **Run exact audit**. Expect PASS, 2 rows on each side, 1/1 required edits matched, 0 issues. Now replace only the After CSV with this deliberately faulty candidate:

```csv
Title,URL handle,Price,Vendor
Felt Dice,felt-dice,10.00,
Blue Sleeves,blue-sleeves,8.00,North Mill
```

Run again. Expect FAIL with one `UNAUTHORIZED_EDIT` for `felt-dice`, Vendor, from `North Mill` to an empty string. Both edited CSVs have the same $18.00 sum of prices; only the second loses the vendor. CKGI verified both controls on the published itch browser v1.2 on December 30, 2026, and independently checked the released free offline engine against a Python CSV/Decimal oracle. The optional $3 developer version adds the CLI, source, fixtures and tests.

**Scope:** This is a tiny partial, illustrative CSV, not a complete Shopify import file. Do not upload it to a store. Real product exports may repeat handles for variants or images; choose a stable unique row key that matches the data or stop if no such key exists. PatchFence compares supplied text and cannot certify a safe import, validate Shopify-specific business rules, recover data or guarantee approval authenticity. Back up actual products and use Shopify's own [CSV guidance](https://help.shopify.com/en/manual/products/import-export/using-csv) and small test imports as appropriate.

## ResultSentry v1.1: a reproducible pass/fail check

In a fresh extraction of the published free ZIP, run these two commands with Python 3.12 or 3.13. Use fresh output filenames; the tool intentionally rejects overwrites.

```sh
python resultsentry.py fixtures/free/contract.json fixtures/free/good.json --junit-xml good.xml
python resultsentry.py fixtures/free/contract.json fixtures/free/bad.json --junit-xml bad.xml
```

Verified December 29 on Linux Python 3.12.16: the healthy capture returned exit 0, PASS and JUnit 12 checks / 0 failures. The deliberately damaged capture returned exit 1, FAIL and 12 checks / 8 failures, including missing fields, changed types and a missing view. These are eight synthetic fixture cases with twelve assertions in the JUnit report, not live customer tests. The included `smoke_test.py` also verified exact failure identities, invalid-input rejection, and the no-overwrite guard. See the [v1.1 development update](https://ckgi.itch.io/resultsentry-qa/devlog/1932493/resultsentry-qa-v11-ci-ready-failure-reports).

## Changelog

### ResultSentry QA v1.1.0 — December 28, 2026

- Added optional JUnit XML export with explicit failed assertions, unexpected cases and invalid audits; the output path must be new to prevent overwrites. Invalid input identifies the contract or observations role.
- 69 automated tests per Linux Python 3.12/3.13, 128 individual CLI checks and all 22 targeted defect injections passed on both interpreters. Eight prior valid reports match v1.0 except version. No hosted CI, live SDK or broader OS claims.
- The [v1.0 free sample](ResultSentry-QA-Free-v1.0-CKGI.zip) remains available; both developer kits remain $3 on [itch.io](https://ckgi.itch.io/resultsentry-qa).

### ResultSentry QA v1.0.0 — December 27, 2026

- Published the functional free CLI with 8 original tool-result handoff test scenarios, positive/negative captures, manually specified failure IDs and structural schemas. 56 named tests and 16 targeted mutants on both Python versions across the expanded internal corpus.
- Optional 32-case developer kit is available for $3 on [itch.io](https://ckgi.itch.io/resultsentry-qa), alongside the free sample downloaded directly from itch or GitHub. No claims of live SDK or cross-platform testing. All prior free ZIPs remain available.

### PatchFence QA v1.2.0 — December 27, 2026

- Added input byte count, representation type, SHA-256 and physical record-start line basis. Pasted text is labeled re-encoded UTF-8; file inputs hash supplied bytes.
- Added bounded per-side checked, unmatched and skipped row coverage; ambiguous identities halt all value comparison.
- 74 automated checks and 15 exact CLI fixture reports passed; all six live browser demo controls and a duplicate-key negative control behaved as expected. The founder also reported a successful check on one Android phone; broader mobile/cross-browser and live file chooser behavior remain unverified.
- All earlier samples retained; the developer archive remains optional at $3 on itch.io.

### PatchFence QA v1.1.0 — December 27, 2026

- Added exact matched-key and matched required-edit evidence with before/after record line numbers; bounded details and explicit evidence completeness.
- Added synthetic quote-line and notice/lot/version demo controls, preserving exact string identity, order independence, duplicate rejection and separate award records. No automatic procurement lineage inference.
- 50 automated tests and 11 CLI fixture reports passed; all three demo sets passed their positive controls and rejected their negative controls in the live itch browser build. Mobile and cross-browser compatibility remain unverified.
- Original v1.0 free sample remains linked above; both full developer versions are listed at $3 on itch.io.

### December 26, 2026 — initial portfolio

GridPath, PatchFence v1.0, TraceLatch v1.0 and Tabletop Symbol Kit free samples and optional full-version links were published. Each retains its included license and original version.

## Testing and feedback

We welcome feedback about the included passing and failing examples, browser compatibility, and report export. Please report the product, OS/browser, expected result, actual result and a minimal *synthetic* reproduction in an issue if enabled. Do not upload production data, credentials or personal information. These early releases are desktop-first; only the single founder-reported PatchFence v1.2 Android check has been noted, not broad mobile compatibility. No purchase is required to provide feedback.

## Usage and integrity

Each package is a free CKGI sample. The latest PatchFence free sample is v1.2; archived v1.0 and v1.1 ZIPs are retained for reproducibility. Follow the existing license included in each applicable package or the corresponding itch.io product terms. There is no new repository-wide license, and this collection does not change existing usage terms. The original assets and materials were created with AI assistance. Verify before production use. ZIP checksums are in [SHA256SUMS.txt](SHA256SUMS.txt).

**[Visit the CKGI storefront](https://ckgi.itch.io/)** for full product details and optional developer kits.
