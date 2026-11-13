**English** | [Español](ES-Desarrollo)

# Development and Contributions

## Repository layout

| Path | Content |
|---|---|
| `src/` | Station firmware (tasks, iGate, digi, web API, config, supervisor, ...) |
| `include/` | Headers; `web_assets.h` is generated |
| `lib/LibAPRS_ESP32/` | Modem, AX.25, FX.25, KISS |
| `lib/` (others) | Vendored libraries (AsyncTCP, ESPAsyncWebServer, display drivers, LittleFS, WireGuard, lwfec, ...) |
| `lib_extra/` | NuS-NimBLE-Serial (BLE builds) |
| `web/` | Web app source (HTML, CSS, vanilla JS) |
| `tools/embed_web.py` | Packs `web/` into the firmware |
| `test/host/` | Host tests, WAV decoder, Dire Wolf interop scripts |
| `docs/` | Test plan, web UI migration table, README images |
| `doc/`, `image/` | Original hardware designs and pictures |
| `.github/workflows/build.yml` | CI: 13 builds, host tests, draft release on tags |

Architecture: [Architecture](EN-Architecture). Build: [Building from Source](EN-Building-from-Source).

## Tests

### Host tests (no hardware)

`test/host/` compiles the firmware's **real** code for a PC with AddressSanitizer and
UndefinedBehaviorSanitizer:

| Test | Covers |
|---|---|
| `test_modem.cpp` | Loopback through the real modulator and demodulator: 1200, 300, 9600 bd, V.23, FX.25, multi-frame TX, long info, 8-hop path, TX time-out and abort, `millis()` wrap |
| `test_noise.cpp` | Decode rate vs. white noise |
| `test_config.cpp`, `test_config_api.cpp` | Atomic save with simulated power cuts; API patch rules |
| `test_digi.cpp` | Digipeater path rules |
| `test_supervisor.cpp` | Supervisor timing (`svStalled()`) |
| `test_beacon_gap.cpp` | Status/position spacing |
| `test_rfecho.cpp` | Own RF echo detection |

Run them:

```bash
make -C test/host                 # Linux/macOS with gcc
make -C test/host T=config        # only tests whose name contains "config"
```

```powershell
powershell -File test\host\run.ps1    # Windows, uses Docker (gcc:13 image)
```

CI runs `make -C test/host` on every push and pull request.

### Interoperability and recordings

- `interop.sh` / `interop.ps1`: every modem mode against Dire Wolf 1.6, both directions.
- `wav_decode`: runs recordings (e.g. the WA8LMF TNC Test CD) through the firmware's demodulator.

Published results (from `test/host/README.md`, demodulator only, not the ESP32 ADC front end):

| Test | This firmware | Dire Wolf 1.6 |
|---|---|---|
| 100 frames with rising noise, AFSK 1200 | 75 | 67 |
| AFSK 300 | 66 | 68 |
| G3RUH 9600 | 44 | 61 |
| V.23 | 80 | 77 |
| FX.25 1200 | 97 | 76 |
| WA8LMF TNC Test CD track 1 / track 2 | 1006 / 997 | 993 / 988 |

### Hardware test plan

[`docs/test-plan.md`](https://github.com/ltiisidii/ESP32APRS_Audio/blob/master/docs/test-plan.md):
decoding with the WA8LMF CD on the real unit, long run, stress and recovery, physical environment, and a
side-by-side field comparison with a dedicated TNC (Kantronics KPC-3+).

## How changes are made in this fork

- One topic per branch and pull request, against `master` of **ltiisidii/ESP32APRS_Audio** (check the
  *base repository* when opening a pull request: the default for a fork is the upstream project).
- All 13 environments must build (CI checks it) and the host tests must pass.
- Code comments and repository documentation in English.
- The web UI is plain HTML/CSS/JS with no external resources; a setting is never removed from the web UI
  without a replacement (`docs/web-ui-migration.md` maps every old item to its new place).
- Firmware rules that keep it stable are listed in [Architecture](EN-Architecture#rules-that-keep-it-stable).

## Releases

1. Bump `VERSION_BUILD` in `platformio.ini`.
2. Tag `v<version><build>` (for example `v1.8e`) and push the tag.
3. CI builds every environment and creates a **draft** release with `<env>-full.bin`, `<env>-update.bin`
   and `SHA256SUMS.txt`.
4. Review the draft and publish it by hand.

## Maintaining this wiki

The wiki is a separate Git repository: `https://github.com/ltiisidii/ESP32APRS_Audio.wiki.git`.

- Page names are flat: `EN-<Topic>.md` and `ES-<Tema>.md`; `Home.md` (English) and `ES-Inicio.md`
  (Spanish) are the landing pages; `_Sidebar.md` and `_Footer.md` are shared.
- Every page starts with a language switch to its counterpart. Keep both languages in step: change the
  English page and its Spanish page in the same commit.
- Write from the source code; mark anything not confirmed on hardware, and update
  [Documentation Status](EN-Documentation-Status).

## Related pages

[Building from Source](EN-Building-from-Source) · [Architecture](EN-Architecture) ·
[Changelog and Attribution](EN-Changelog-and-Attribution)
