<!--
Document : README.codex.md
Author : Bruno DELNOZ
Email : bruno.delnoz@protonmail.com
Version : v1.0.0
Date : 2026-05-04 04:37
-->

# record_cam.sh

> **Version**: v3.0.1  
> **Date**: 2026-05-04  
> **Author**: Bruno DELNOZ <bruno.delnoz@protonmail.com>

---

## Description

This repository contains shell scripts for desktop recording on Linux with `ffmpeg`.

The main script currently present is `record_cam.sh`. Its header identifies version `v3.0.1` dated `2025-10-22`. It records an X11 desktop, captures system audio, can optionally mix a microphone, can segment long recordings into multiple MP4 files, can run an ImageMagick-based motion-detection loop, and includes delete and restore helpers for generated files.

Other script files are also present:

- `record_cam.v3.0.sh`: archived `v3.0` variant with motion-detection support.
- `record_cam.LAST.sh`: older variant identified as `v1.9`.
- `record_cam_v3.2.sh`: lightweight experimental script focused on audio boost and optional original-file deletion after validation.

The repository also contains existing documentation and notes such as `README.md`, `README_Overlook.md`, `INSTALL.md`, `WHY.md`, `CHANGELOG.md`, `Specification record_cam.sh v2.4 avec --diff argument.md`, and `spec_delete_ori.md`.

---

## Main workflow

The normal workflow that can be verified from `record_cam.sh` is:

1. Run prerequisite validation with `--prerequis` if needed.
2. Start a recording session with a base name, optionally with a total duration and custom segment duration.
3. Let the script create timestamped MP4 segments in the target directory.
4. If `--volume` is used, let the script generate boosted files in `TARGET_DIR/BOOST/`.
5. If `--diff` is used, let the script run a parallel screenshot comparison loop and write movement-related images into the diff target directory.
6. If cleanup is needed, use `--delete` or `--remove` to move matching files into a timestamped backup directory, or `--undelete` to restore them.

The repository also contains a smaller alternative workflow in `record_cam_v3.2.sh`: it only documents an audio-boost path around `output.mp4`, with optional `--delete-ori` after a successful `ffprobe` validation.

---

## Quick start

```bash
./record_cam.sh --prerequis
./record_cam.sh Patrol
./record_cam.sh 3600 Patrol --segment-duration 600
./record_cam.sh Patrol --mic --volume 2.0
./record_cam.sh --diff --diff-duration 3600 --diff-interval 3 --diff-threshold 5
./record_cam.sh --discover-devices
```

---

## CLI arguments

| Argument | Short | Scope | Description | Default |
|---|---|---|---|---|
| `--help` | None | `record_cam.sh`, `record_cam.LAST.sh`, `record_cam_v3.2.sh` | Show help. | None |
| `--segment-duration SEC` | None | `record_cam.sh`, `record_cam.LAST.sh` | Set segment duration in seconds. | `2100` |
| `--volume FLOAT` | None | `record_cam.sh`, `record_cam.LAST.sh` | Append extra volume amplification during post-processing. | No extra volume value |
| `--volume` | None | `record_cam_v3.2.sh` | Enable the audio-boost path for the hardcoded `output.mp4` example flow. | Disabled |
| `--device DEVICE` | None | `record_cam.sh`, `record_cam.LAST.sh` | Select the system-audio capture device. | `alsa_output.pci-0000_00_1f.3.analog-stereo.monitor` |
| `--mic [DEVICE]` | None | `record_cam.sh`, `record_cam.LAST.sh` | Enable microphone capture, optionally with an explicit device. | Disabled; `"default"` if enabled without a device |
| `--no-mic` | None | `record_cam.sh`, `record_cam.LAST.sh` | Disable microphone capture. | Disabled |
| `--mute-output` | None | `record_cam.sh`, `record_cam.LAST.sh` | Mute the current audio output during recording. | Disabled |
| `--target_dir DIR` | None | `record_cam.sh`, `record_cam.LAST.sh` | Set the main output directory. | `./` |
| `--diff` | None | `record_cam.sh`, `record_cam.v3.0.sh` | Enable motion detection. | Disabled |
| `--diff-target-dir DIR` | None | `record_cam.sh`, `record_cam.v3.0.sh` | Set the motion-detection output directory. | `./diff_output` |
| `--diff-duration SEC` | None | `record_cam.sh`, `record_cam.v3.0.sh` | Limit motion-detection duration in seconds. | `0` |
| `--diff-interval SEC` | None | `record_cam.sh`, `record_cam.v3.0.sh` | Set the delay between captures. | `3` |
| `--diff-threshold PCT` | None | `record_cam.sh`, `record_cam.v3.0.sh` | Set the movement threshold percentage. | `5` |
| `--diff-record-all` | None | `record_cam.sh`, `record_cam.v3.0.sh` | Keep all generated diff images instead of only movement-related ones. | Disabled |
| `--exec` | None | `record_cam.sh`, `record_cam.LAST.sh` | Execution mode flag. | Enabled by default in `record_cam.sh`; disabled by default in `record_cam.LAST.sh` until set |
| `--simulate` | None | `record_cam.sh` | Simulation flag that expects a following value; the code checks `true`, while the embedded help also mentions `--simulate=true`, so the exact intended CLI form is unclear. | Disabled |
| `--prerequis` | None | `record_cam.sh` | Check prerequisites. | Disabled |
| `--install` | None | `record_cam.sh` | Install missing prerequisites with `apt-get` when combined with prerequisite handling. | Disabled |
| `--changelog` | None | `record_cam.sh` | Print the embedded changelog. | Disabled |
| `--discover-devices` | None | `record_cam.sh`, `record_cam.LAST.sh` | List available audio devices through `pactl`. | Disabled |
| `--delete BASE` | None | `record_cam.sh` | Move matching generated files into a timestamped backup directory. | Disabled |
| `--remove BASE` | None | `record_cam.sh` | Alias for `--delete`. | Disabled |
| `--undelete BASE` | None | `record_cam.sh` | Restore files from the latest matching backup directory. | Disabled |
| `--delete` | None | `record_cam.LAST.sh` | Move matching generated files into a backup directory. | Disabled |
| `--delete-ori` | None | `record_cam_v3.2.sh` | Delete the original MP4 file after a successful boosted-file validation. | Disabled |
| `--version` | None | `record_cam_v3.2.sh` | Print the script version. | Disabled |

Positional arguments also exist in `record_cam.sh` and `record_cam.LAST.sh`:

- optional total duration in seconds;
- optional base name for generated files.

---

## Generated files

| Artifact | Pattern / Location |
|---|---|
| Recording log | `./record_cam.v3.0.log` from `record_cam.sh` |
| Legacy recording log | `./record_cam.log` from `record_cam.LAST.sh` |
| Video segments | `TARGET_DIR/<base>_<timestamp>_part<index>.mp4` |
| Boosted output files | `TARGET_DIR/BOOST/<base>_<timestamp>_part<index>_boost.mp4` |
| Motion capture images | `DIFF_TARGET_DIR/capture_<timestamp>_<index>.png` |
| Motion highlight images | `DIFF_TARGET_DIR/MOVEMENT_<timestamp>_<counter>.jpg` |
| Backup directories | `./backup_<base>_<YYYYMMDD_HHMMSS>/` |
| Experimental input/output example | `./output.mp4` and `./boost/*_boost.mp4` in `record_cam_v3.2.sh` |
| Repository creation logs | `./creation_log/log.create_repo.v5.6.*.log` |

---

## Repository files

Important files and directories currently present:

- `record_cam.sh`
- `record_cam.v3.0.sh`
- `record_cam.LAST.sh`
- `record_cam_v3.2.sh`
- `README.md`
- `README_Overlook.md`
- `INSTALL.md`
- `WHY.md`
- `CHANGELOG.md`
- `Specification record_cam.sh v2.4 avec --diff argument.md`
- `spec_delete_ori.md`
- `creation_log/`
- `record_back/`

---

## Safety notes

The inspected repository content shows behavior with operational risk:

- `record_cam.sh` can run `sudo apt-get update` and `sudo apt-get install -y ...` when `--install` is used.
- `record_cam.sh` and `record_cam.LAST.sh` can capture the X11 desktop and audio devices.
- `record_cam.sh` and `record_cam.LAST.sh` can mute the current system audio output through `pactl`.
- `record_cam.sh`, `record_cam.LAST.sh`, and `record_cam_v3.2.sh` can delete or move files. `record_cam.sh` and `record_cam.LAST.sh` use backup-oriented delete flows; `record_cam_v3.2.sh` can remove the original MP4 file with `rm -f` after validation when `--delete-ori` is enabled.

---

## Current limitations

- The repository contains several script generations with overlapping purposes, which makes the exact canonical entrypoint partly documentation-driven even though `record_cam.sh` appears to be the main operational script.
- `record_cam_v3.2.sh` is minimal and does not implement full recording; it operates around a hardcoded `OUTPUT_FILE="output.mp4"` example path.
- `record_cam.LAST.sh` begins with `kat#!/bin/bash`, which makes its first line look malformed.
- `record_cam.v3.0.sh` appears to contain carriage-return formatting from a saved snapshot, which makes direct reading less clean.
- The exact intended CLI form for simulation is unclear in `record_cam.sh`: the parser handles `--simulate` with a following value, while the embedded help also documents `--simulate=true`.
- `record_cam.sh` automatically runs prerequisite checks before the main flow, and some prerequisites are conditional on options, so behavior depends on the runtime environment.
- No test suite, CI workflow, or executable validation script was identified from the current repository content.
- The role of `record_back/` is unclear from the inspected top-level repository content.

---

## Author

Bruno DELNOZ  
bruno.delnoz@protonmail.com
