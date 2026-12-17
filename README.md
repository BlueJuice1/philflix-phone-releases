# Philflix for phones: releases

Release files for **Philflix for phones** (Android), the phone version of Philflix.

This repository holds releases only (no source code). Each release has two files:

- `Philflix-phone.apk`: the app
- `latest.json`: the version information the app reads to offer updates

Philflix checks `releases/latest/download/latest.json` now and then (and from Settings > Check for
updates) and offers the new version when there is one. To install it by hand, download
`Philflix-phone.apk` from the [latest release](../../releases/latest).
