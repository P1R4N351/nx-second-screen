# nx-second-screen

Clean-room C11 game-state waist (`W-S`, `W-A`, `W-R`), bounded guest-memory adapters, and Android secondary-display `Presentation` shell for native Switch / Switch 2 handheld ports (targeting dual-screen devices such as the **AYN Thor**).

[![License: PolyForm Noncommercial 1.0.0](https://img.shields.io/badge/License-PolyForm_Noncommercial_1.0.0-blue.svg)](LICENSE) [![Support with Bitcoin](https://img.shields.io/badge/Support_with-Bitcoin-F7931A?style=for-the-badge&logo=bitcoin&logoColor=white)](#support)

## Why This Exists

Existing Switch 1 second-screen stacks (`eden-duo`, `eden-duo-companions`, `peanuts-native`) are `GPL-3.0-or-later`. MIT-licensed Switch / Switch 2 native hosts (`BananaNative`, `oot-android`, `hwaoi-android`, `totk-android`) need a standalone clean-room boundary, free of GPL code, so:

1. **All games** get a universal, zero-allocation second-screen telemetry + quick-controls `Presentation` without stealing Display 0 gamepad focus (`FLAG_NOT_FOCUSABLE | FLAG_KEEP_SCREEN_ON`) or burning in AMOLED panels (`AmoledBurnInGuard`).
2. **Games with mapped state readers** feed numeric words and guarded frame-end action verbs through one narrow append-only ABI (`CompanionState`, v1 `8`-word and v2 `13`-word compatible).

See [docs/WAIST_SPEC.md](docs/WAIST_SPEC.md) for field layouts and gate precedence.

## Repository Layout

- **`include/nx_companion/companion_state.h`** — Append-only `CompanionState` (`v1`/`v2`), derived `stamina_wheel`, bounded `companion_latch_step`, and `companion_compute_gate`.
- **`include/nx_companion/companion_verbs.h`** — Fixed 8-slot fail-closed frame-end action queue (`CompanionVerbQueue`).
- **`include/nx_companion/companion_trail.h`** — Zero-allocation 128-point 3D spatial breadcrumb ring, multi-floor elevation classifier (`BELOW / LEVEL / ABOVE`), 8-slot waypoint pins, and North-Up / Heading-Up SO(2) radar projection.
- **`include/nx_companion/companion_seq.h`** — Deterministic 16-step fail-closed button/melody sequencer (`nx_seq_start`, `nx_seq_tick`, immediate abort when safety gates drop).
- **`include/nx_companion/companion_probe.h`** — `[lo, hi)` bounds-checked `NxGuestMem` reads, `8`-byte-aligned `nx_probe_chain`, `nx_murmur3_x86_32`, and Project Owl `gmd::GameDataMgr` lookup helpers.
- **`adapters/oot_sw2/`** (`oot_sw2_adapter.h`, `oot_sw2_catalog.h`) — Clean-room adapter and metadata catalog for Switch 2 *Ocarina of Time* (`0400486024DEC000`, `v131072` build `e0f3ccfaf50065ae4ea01eb5aeb13b1a`, MIT offsets/hashes from `NaviScout`, `OOT-SW2SE`, `Links-Toolbox`, `BananaNative`): hearts, magic, rupees/wallet, ammo/caps, 8 dungeon small keys, 5 bottle contents, Spiritual Stones, Medallions, 12 Ocarina melodies + Switch 2 Normal/Classic note bindings, scene resolver, and Player XYZ.
- **`adapters/ktgl/`** (`ktgl_companion.h`, `ktgl_adapter.h`) — Clean-room KTGL Warriors second-screen engine for *Hyrule Warriors: Age of Calamity* (`01002B00111A2000`) and *Hyrule Warriors: Age of Imprisonment* (`04003F40232DE000`): build-independent host telemetry (`32` ints + `416` floats), 3D inertial dead-reckoning trail, 8-slot tactical pins, `save_busy` / `movie_playing` / `host_paused` write gates, and deterministic `nx_seq` party/deck/combo button chords (with immediate abort on physical gamepad override).
- **`android/core/`** — Pure-Java secondary-display core (`DisplayClassifier`, `AmoledBurnInGuard`, `CompanionStateWords`, `TelemetryRing`, `RadarMath`, `MelodySequencer`, `WarriorsCompanionModel`) with zero Android framework dependencies so hosts can compile and unit-test on desktop JDK.
- **`android/presentation/`** — Thin Android SDK `SecondScreenPresentation` helper (`FLAG_NOT_FOCUSABLE`, `onStart`/`onStop` visibility sync, AMOLED orbit transform). Note: compiling `android/presentation/` requires Android SDK `android.jar`; `make test` compiles and verifies all C11 headers/adapters and `android/core/` standalone.
- **`tests/` & `scripts/verify_repo.py`** — C11 ASan/UBSan tests (`t_companion_waist`, `t_companion_verbs`, `t_companion_probe`, `t_companion_trail`, `t_companion_seq`, `t_ktgl_companion`), `JvmShellTest`, SPDX header verifier, and leak check.

## Building and Testing

```bash
make test
python3 scripts/verify_repo.py
```

Both commands require `clang` (with ASan/UBSan), `javac`/`java`, and `python3`.

## BYOG & Legal

This repository contains **zero Nintendo binaries, keys, firmware, fonts, images, or extracted game assets**. Any per-game layout or font rendering in consumer apps must load assets exclusively from the user's own legally dumped copy.

## License

Code: [PolyForm Noncommercial 1.0.0](LICENSE). Documentation: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
You may use, change and share this for any noncommercial purpose. You may not sell it or use it commercially.
That also applies to a port or app that includes this code.
Offsets taken from other MIT projects keep their own terms; see `NOTICE`.

Versions published before 2026-12-26 (up to 0.3.0) were released under the MIT License, and copies of them keep that licence.

## Support

- Bitcoin: `bc1q4a3lqcg87rvw7vxulausdqhhuwkwwa6w6v4mxx`
- **Ethereum & EVM (ETH / USDC / USDT):** `0x9148A3340B89ACB3EB3d17CCCDf2758A746E0991`
- **Solana (SOL / USDC-SOL):** `EcfjgTCw24U3YLVdt631bZy2E9KjxzZzEE5ua3HiYajA`
- **Litecoin (LTC, Native SegWit):** `ltc1q4h33r6favcstm4y3ckz6us066qk5vvuc0vd36z`
- VitaDB profile: [PiSCES](https://www.rinnegatamante.eu/vitadb/#/user/PiSCES)
- Hugging Face: [P1R4N351](https://huggingface.co/P1R4N351)
- Eden Forgejo (Switch ports, BananaNative): [P1R4N351](https://git.eden-emu.dev/P1R4N351)
