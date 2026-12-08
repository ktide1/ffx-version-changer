# FFX Version Changer

Open an After Effects animation preset (`.ffx`) saved in a newer version of After Effects in an older one.
Drop `.ffx` files on the page, pick the target version, save. Batch files come back as one `.zip`.

It runs entirely in your browser: one HTML file, no server, no upload, no install.
Use it online at https://zinktools.com/tools or open `index.html` from this repo.

## How it works

An `.ffx` is a big-endian RIFF file (`RIFX`, form type `FaFX`). Its first `head` chunk carries a 16-bit version
code that After Effects checks before loading the preset. The page:

1. reads the chunk tree (`ztParse`) to find that `head` chunk and shows the version it was saved in,
2. writes the target version code into a copy of the file (`ztConvert`); the original is never changed,
3. zips several converted files with a small store-only ZIP writer (`ztZip`, with CRC-32).

| Code | After Effects |
|---|---|
| 88 | CC 2015 |
| 89 | CC 2017 early |
| 90 | CC 2017 |
| 91 | CC 2018 |
| 92 | 2020 / CC 2019 |
| 93 | 2022 |
| 94 | 2023 |
| 95 | 2024 |
| 96 | 2025 |
| 97 | 2026 Beta |

Only the version stamp changes. If a preset uses an effect or feature the older version does not have, that part
will still be missing when you apply it.

## Run it

Windows: double-click `index.html`, or in PowerShell:

```powershell
git clone https://github.com/ktide1/ffx-version-changer.git; start ffx-version-changer\index.html
```

macOS: in Terminal:

```bash
git clone https://github.com/ktide1/ffx-version-changer.git && open ffx-version-changer/index.html
```

Any modern browser works (Chrome, Edge, Safari, Firefox).

## Licence

MIT, see [LICENSE](LICENSE).
