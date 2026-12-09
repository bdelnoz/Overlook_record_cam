<!--
Document : WHY.codex.md
Author : Bruno DELNOZ
Email : bruno.delnoz@protonmail.com
Version : v1.0.0
Date : 2026-05-04 04:37
-->

# Why this project exists

This repository exists to automate long-running desktop and audio recording workflows on Linux.

The strongest signal in the current repository is `record_cam.sh`, which is designed to capture an X11 desktop together with system audio, optionally mix a microphone, split long sessions into segments, and optionally run motion detection in parallel. The surrounding scripts and documents suggest the repository is used for operational review, evidence-oriented capture, and post-run file management rather than for a general multimedia toolkit.

---

## Main goals

- Record the desktop and system audio from a Linux environment with `ffmpeg`.
- Support long sessions through timestamped segmented MP4 output.
- Allow optional microphone capture in the same workflow.
- Add optional post-processing for audio enhancement.
- Add optional movement detection based on screenshot comparison.
- Keep generated files manageable through target directories, backup-oriented deletion, and restore support.
- Document installation, usage, and rationale through repository Markdown files.

---

## Operational value

This repository provides repeatability by turning a multi-step capture workflow into reusable shell commands instead of ad hoc `ffmpeg` invocations.

It provides traceability because the main script writes a log file, uses timestamped output names, and can summarize generated files at the end of execution.

It provides automation by combining capture, segmentation, optional audio post-processing, optional movement detection, device discovery, prerequisite checks, and backup-style file cleanup in one repository.

It provides security and diagnostic value because the motion-detection path can highlight visual changes, while segmented recordings and restore-oriented cleanup can help preserve reviewable artifacts.

It provides documentation value because the repository already contains usage, installation, changelog, and rationale documents, plus specification notes related to older script states.

---

## Design intent

The repository is structured around a main operational shell script plus historical or experimental variants:

- `record_cam.sh` is the most feature-complete script currently present.
- `record_cam.v3.0.sh` appears to be a preserved earlier snapshot.
- `record_cam.LAST.sh` appears to be an older branch of the workflow.
- `record_cam_v3.2.sh` appears to isolate a smaller experiment around boosted output and optional deletion of the original MP4.

The script layout shows an intent to separate operational concerns:

- install and prerequisite checks through `--prerequis` and `--install`;
- runtime recording through positional duration and base-name arguments;
- cleanup and recovery through `--delete`, `--remove`, and `--undelete`;
- diagnostic device inspection through `--discover-devices`;
- optional simulation behavior in `record_cam.sh`, although its exact invocation form is not fully clear from the current content.

The output structure also shows an intent to keep artifacts separated:

- main recording files in a target directory;
- boosted outputs in `BOOST/`;
- motion images in a diff target directory;
- timestamped backup directories for delete and restore operations;
- execution logs alongside the scripts.

---

## Safety rationale

The repository contains system-level operations that explain why safety controls are present:

- package installation via `sudo apt-get` is available in `record_cam.sh`;
- desktop and audio capture interact with the local graphical and audio session;
- output muting modifies the current PulseAudio sink volume;
- delete and restore helpers try to avoid irreversible cleanup by moving files into timestamped backup directories first;
- `record_cam_v3.2.sh` still includes a direct original-file removal path after boosted-file validation.

These patterns indicate an intent to automate operational work while reducing accidental data loss during cleanup.

---

## Current scope

The repository currently covers Linux shell-based desktop recording, audio capture, optional microphone mixing, optional motion detection, prerequisite checking, audio-device discovery, post-processing, and backup-style cleanup.

It also contains multiple versions of similar scripts, which suggests an evolving operational tool rather than a tightly consolidated codebase.

Some parts remain unclear from the inspected content alone:

- whether `record_back/` is active or legacy;
- whether `record_cam_v3.2.sh` is intended to replace anything or only document an experimental branch;
- the exact intended user-facing syntax for simulation in `record_cam.sh`.

---

## Non-goals

No explicit non-goals were identified from the inspected repository content.
