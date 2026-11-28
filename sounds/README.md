# sounds: Sound effects

Client sound effects (`SOUNDS/*.wav`), by the first version this archive held them from. The `korea-2024/` sounds are obfuscated as shipped (every one except `tts001.wav` is not a plain RIFF WAVE; the scheme was not worked out) and are kept as found.

## By version

| Version folder | Files | Size (bytes) | Version | Region | File dates | Source |
|---|---|---|---|---|---|---|
| `2.02/` | 141 | 11,784,170 | 2.02 | International (English) | 1999-06-07 to 2000-12-14 | https://archive.org/download/helbreath-the_crusade-2001/HelbreatH.iso |
| `3.0/` | 68 | 7,656,536 | 3.0 'The Apocalypse' | USA | 2000-10-15 to 2003-09-15 | https://archivedle.download.it/ftp1/012003/hbusa_apocalypse.exe |
| `3.82-bundle/` | 1 | 285,142 | 3.82 community bundle (helbreath-v3.82, GitHub zip of 2020-04-26) | community private server; its LOGIN.CFG points to 51.15.15.123:12981 | 2020-04-26 to 2020-04-26 | unknown |
| `4.08/` | 19 | 2,951,212 | 4.08 | USA | 2001-02-07 to 2004-08-27 | https://archivedle.download.it/ftp1/042009/56439557/helbreathusa_setup_408.exe |
| `korea-1.2/` | 2 | 42,260 | 1.2 | Korea | 1999-10-16 to 1999-12-20 | https://archive.org/download/net-power-2000-02-vol1/NetCD1.iso |
| `korea-2024/` | 237 | 24,737,024 | Korea 2024-09-27 client (no version number stated) | Korea | 2009-10-29 to 2023-07-31 | unknown (helbreath.com download page, Helbreath_setup_win10_20240927.zip) |

Per-file sizes, SHA-256, dates and extraction chains are in `MANIFEST.json`.

## Manifest

`MANIFEST.json` has one row per file: path, size, SHA-256, version, region and era (each with a confidence: verified, inferred or unknown, and its basis), and every origin: source, exact URL, the file's own date and what kind of date it is, the day it was downloaded, and the extraction chain. The format is described in the [top README](../README.md#manifests).
