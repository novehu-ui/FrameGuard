# FrameGuard

> **Don't just render videos. Verify them.**

**FrameGuard** is an open-source video quality assurance and automated testing tool.

> [!NOTE]
> **Project Status: Pre-MVP / Early Planning**
> FrameGuard is currently in its initial setup phase. No core features, CLI commands, or verification modules are implemented yet. Everything listed under planned features and the roadmap below represents the intended design.

---

## Problem & Goals

Automated video workflows—such as CI/CD rendering pipelines, batch transcoding, programmatic video generation, and media processing scripts—typically only check whether an encoding command exited with status `0`. A process can succeed technically while still producing broken or unusable output, including:

- Black or blank frames caused by failed renders or missing assets
- Frozen or duplicated frame sequences
- Corrupted streams, truncated files, or unexpected durations
- Missing, silent, or mismatched audio tracks
- Incorrect resolution, aspect ratio, frame rate, or codec parameters

**FrameGuard** aims to bring automated, repeatable quality assurance to video outputs so teams and creators can catch regressions before videos are published or delivered.

### Core Goals

- Provide clear, automated pass/fail verification for rendered video files.
- Surface actionable diagnostics (timestamps, affected streams, and metadata mismatches).
- Fit naturally into local development workflows and CI/CD pipelines.
- Stay lightweight, scriptable, and transparent by building on well-established open-source media and Python tooling.

---

## Current vs. Planned Features

### Currently Implemented

- Repository foundation only (`README.md`, `LICENSE`, `.gitignore`).
- No executable code, CLI, or video analysis checks have been implemented yet.

### Planned Features (Not Yet Implemented)

- **Metadata & Stream Inspection**: Verify container format, video/audio codecs, resolution, frame rate, pixel format, bitrate, and duration against expected constraints.
- **Visual Anomaly Detection**: Detect black frames, static/frozen segments, and basic frame-level rendering issues.
- **Audio Verification**: Confirm audio stream presence and detect unexpected silence or duration mismatches.
- **Rule-Based Assertions**: Define expected quality checks and thresholds for automated pass/fail evaluation.
- **CLI Interface**: Run checks from the terminal with standard exit codes suitable for scripts and CI/CD pipelines.
- **Structured Reporting**: Output concise human-readable summaries as well as machine-readable reports (e.g., JSON) for downstream automation.

---

## Intended Technology Stack

FrameGuard is planned to be built using the following technologies:

- **[Python](https://www.python.org/)** — Core application language and orchestration.
- **[FFmpeg](https://ffmpeg.org/) & FFprobe** — Media stream inspection, metadata extraction, and audio/video analysis primitives.
- **[OpenCV](https://opencv.org/)** — Frame-level visual inspection and image/frame analysis.
- **[Typer](https://typer.tiangolo.com/)** — Command-line interface (CLI) framework.
- **[Pytest](https://docs.pytest.org/)** — Automated test suite and verification framework.

---

## Installation & Usage

> **To Be Completed (Pending MVP Implementation)**
>
> Installation instructions, system requirements (such as FFmpeg availability), CLI commands, and usage examples will be documented here once the MVP is implemented.

---

## Roadmap

### Phase 0 — Foundation *(Current)*
- Repository initialization, license, project documentation, and ignore rules.

### Phase 1 — MVP Core & CLI
- Set up Python project structure (`pyproject.toml`, `uv` environment, `pytest` baseline).
- Implement FFprobe-based media metadata extraction.
- Introduce initial CLI entry point with Typer and basic metadata/stream checks.

### Phase 2 — Frame & Audio Analysis
- Add OpenCV/FFmpeg-based checks for black frames, frozen segments, and audio silence.
- Support configurable rules and thresholds with clear pass/fail exit codes.

### Phase 3 — Reporting & CI/CD Polish
- Add structured report output (e.g., JSON) and detailed diagnostic summaries.
- Expand test coverage, edge-case handling, and CI/CD integration examples.

---

## Contributing

FrameGuard is in an early stage of development, and contributions, feedback, and ideas are welcome.

- **Repository**: [https://github.com/novehu-ui/FrameGuard](https://github.com/novehu-ui/FrameGuard)
- **Issues & Discussions**: Feel free to open an issue to report bugs, suggest checks, or discuss design ideas.
- **Pull Requests**: Once the initial project structure and contributor guidelines are in place, pull requests will be reviewed against the project's tests and coding standards.

---

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for the full license text.

## Author

Created and maintained by **Nove Hu**.
