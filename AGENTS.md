# How To Read Large Text Files ?

SportWatch codelab that reads text files larger than the 4096-byte default of `file.readText`. One page with three buttons: create a 50,000-character demo file, read it in one call, read it in chunks. The page shows the length and time of each read. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, FA model). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS 6.1.1(24), target and compatible (`build-profile.json5`) |
| System modules | `@system.file` (`mkdir`, `delete`, `writeText`, `readText` with `length` and `position`) |
| Permissions | None |
| Devices | Listed as supported in the README: Huawei Watch GT 4/5/6, GT 5/6 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/config.json` | Bundle name, device type, ability, page list |
| `entry/src/main/js/MainAbility/FileService.js` | All file work: `writeDemoFile`, `readDemoFileDirect`, `readDemoFileChunked` |
| `entry/src/main/js/MainAbility/pages/index/` | Page: three buttons, status and results |
| `entry/src/main/js/MainAbility/i18n/` | Template strings (`hello`, `world`); not used by the page |

## How chunked reading works

- The demo file is `internal://app/demo/demo.txt`. "Prepare File" deletes and rewrites it; run it before either read.
- `readNextDemoChunk(position)` reads `READ_CHUNK_SIZE` (4096) bytes and moves on from the success callback. It stops at an empty chunk, a chunk shorter than 4096, or a failure.
- A read counts as OK only when the total length equals `TEST_SIZE`. The direct read is expected to end as "Direct Read Incomplete": that is the point of the demo.
- The stop rule compares characters with bytes, which works because the demo text is ASCII. Multi-byte text (for example Turkish or Chinese) would stop early or split characters at chunk borders.
- Progress lives in the module-level objects `writeDemoContext` and `chunkedReadContext`, so only one write and one read can run at a time.
- `WRITE_CHUNK_SIZE` equals `TEST_SIZE`, so the file is written in one call. Lower it to write in parts.
- `READ_DELAY_MS` is only logged; there is no pause between reads.

## Build and run

1. Open the repository root in DevEco Studio 6.1.1 or later and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Set it up under File > Project Structure > Signing Configs before installing on a watch.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Needs file storage: use the emulator or a SportWatch. Read times are only meaningful on a watch. Setup: [Previewer and emulator](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#4-previewer-and-emulator), [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).

## Conventions

- Lite JS only: `@system.*` modules and HML components, no `@kit.*` imports, no ArkUI components.
- Keep file access in `FileService.js`; pages receive results through callbacks.
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of text in `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
