# AdvisoryCheck app

**Contract source in this repo:** [`advisorycheck.py`](advisorycheck.py) is the Intelligent Contract (GenVM v0.4) this app calls: `register`, `check` and the read methods `get_entries_by_owner`, `get_verdict`, `get_entry`, `get_recent`. `index.html` is the app. It uses its own deployment on GenLayer Studio (address in the app's "Contract address" box).

## What it is for
Before you release, you want to know whether the versions of the libraries you pinned are hit by a known security advisory, and what to upgrade to. Reading each advisory and comparing version ranges by hand is slow and easy to get wrong.

1. Add one line per package: `package | version | advisory`. The advisory can be an ID such as `GHSA-m2qf-hxjv-5gpq` (the app turns it into the matching page of the public OSV database, `api.osv.dev`) or an https link to a public advisory page.
2. Press **Add to chain**, then **Check**. GenLayer validators read the advisory and must agree on the affected ranges.
3. The app shows AFFECTED, NOT AFFECTED or UNKNOWN for each package, the version to upgrade to, a "To fix" list, and a policy result (PASS / FAIL / REVIEW).

## Why you can trust the answer
- The model only extracts `introduced` / `fixed` versions. **Code in the contract** decides whether your version is inside them.
- Each version number, the package name and the quoted words must appear on the page, otherwise the answer is UNKNOWN. UNKNOWN is never treated as safe (the strict policy even fails it).
- Every write is confirmed three ways: wallet confirmation, contract execution result, and a read-back from the contract. A receipt alone is never shown as success.
- If Studio cannot estimate the fee, the app retries three times and then stops with a clear message instead of sending a transaction that would fail.

## Limits
"Not affected" means outside the ranges of **that advisory only**. The app does not search for other vulnerabilities, does not read a project's whole dependency tree, only reads the first 12,000 characters of a page, and supports plain dotted versions (like 2.0.1) only. Runs on GenLayer Studio, not mainnet.

## Run it
Open the GitHub Pages link, click **Connect wallet** (MetaMask on GenLayer Studio, with test GEN from the Studio Fund button), press **Load example**, **Add to chain**, then **Check all not-yet-checked**.

## Tests
The contract has 21 local tests (`python -m pytest tests -q` in the contract repo). The app flow (add, check, policies, limits, duplicates, bad input, fee retries) was checked in a browser against a mock of the SDK.
