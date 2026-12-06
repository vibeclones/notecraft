# notecraft (Vibeclones mirror)

Hosted copies of the browser (WebAssembly) builds of [notecraft](https://github.com/AlienTechSoftware/notecraft), a OneNote-style notebook by AlienTechSoftware. This repo only mirrors upstream release zips; the code is theirs.

- Latest: `/notecraft/latest/`
- Specific version: `/notecraft/v<version>/`
- Version list: `/notecraft/versions.json`

Each version folder is the unmodified contents of upstream's `notecraft-web-<version>.zip` release asset. That build doesn't carry the project's own license texts, so upstream's `LICENSE-APACHE`, `LICENSE-MIT`, `NOTICE`, `ATTRIBUTION.md` and `licenses/` are kept at the root of this repo. One exception: GitHub refuses files over 100 MB, so where a program file is over 95 MB, `scripts/shrink.py` stores it compressed (`.wasm.gz`) and adds a short script to `index.html` that unpacks it as the app loads. Upstream license: MIT OR Apache-2.0.

NoteCraft releases about once a day and each build is over 100 MB, so this mirror hosts the first release in each seven-day stretch (`scripts/gap.py`) rather than all of them; `skipped.json` says why each of the others isn't here. A scheduled workflow mirrors new releases.
