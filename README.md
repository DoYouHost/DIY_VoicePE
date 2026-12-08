# DIY VoicePE

## Overview

<p>
<img width="200" alt="DIY Voice Full View" src="assets/photo_3_2025-02-14_18-01-07.jpg">
<img width="200" alt="DIY Voice LED Ring On" src="assets/photo_2_2025-02-14_18-01-07.jpg">
<img width="200" alt="DIY Voice LED Ring Off" src="assets/photo_1_2025-02-14_18-01-07.jpg">
<img height="150" alt="DIY Voice Gif" src="assets/20250214_175500(1).gif">
</p>

This is a project to create DIY alternative to the popular [VoicePE](https://github.com/esphome/home-assistant-voice-pe) speaker .


## Building and releasing

Project metadata lives in [`project.yaml`](project.yaml), the release version in
[`version.txt`](version.txt) and the release notes in [`CHANGELOG.md`](CHANGELOG.md).

A push or pull request to `main` whose first line starts with `build:` (or a
manual **Build and Pre-release** run) publishes a pre-release to the beta
channel. Marking that release as the latest release promotes it to production.

The repository layout follows
[DoYouHost/ESPHomeProjectTemplate](https://github.com/DoYouHost/ESPHomeProjectTemplate).
