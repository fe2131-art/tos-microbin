# MicroBin for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for [MicroBin](https://github.com/szabodanika/microbin) —
a self-hosted pastebin and file-sharing web app — for TerraMaster NAS devices running TOS 7.0+.

MicroBin is a self-hosted pastebin and file-sharing web app for your TerraMaster NAS. Share text snippets, files and short links with expiry and burn-after-reading options, through a tiny, fast interface. Packaged from the official MicroBin Docker image (BSD-3-Clause). By default no login is required: anyone who can reach the app can upload and view pastes, so keep it on your trusted network or set an admin password as documented on the app's help page.

## Package contents

The submitted package (`microbin-fe2131art.tar.gz`, attached to this repository's
Releases) follows the TOS 7 Application Development Guide, Chapter 9
(Docker Development) and contains exactly four files:

| File | Description |
|---|---|
| `config.ini` | Application metadata (JSON) |
| `microbin-fe2131art.lang` | Multilingual listing text (26 languages) |
| `microbin-fe2131art.svg` | Application icon (original artwork, drawn for this package) |
| `docker-compose.yml` | Container orchestration (Compose Spec 3.8) |

The package runs the **official upstream Docker image**
`danielszabo99/microbin:2.1.0` (multi-architecture: `linux/amd64` +
`linux/arm64`), pinned to a fixed version tag. It runs as the non-root user `1000:1000`, uses no privileged mode and no host networking, and stores all
data under the TOS application data root (`DockerAppData/microbin-fe2131art/`):

- `data/` — pastes, uploads and the SQLite database (`/app/microbin_data`)

Web UI port: **18088** (host) → 8080 (container). The image is built `FROM scratch` and ships no shell or HTTP client, so the health check runs the only executable in the image, `microbin --version`, as a self-probe; the real liveness signal is the HTTP port.

Separate packages are provided per architecture (the only difference is the
`platform` field in `config.ini`, as required by the TOS Developer Platform):

- `microbin_x86_64.tar.gz` — for x86_64 TNAS models
- `microbin_aarch64.tar.gz` — for ARM64 TNAS models (requires the TOS
  built-in Docker Manager / DockerEngine app)

Both packages pass the official `TOSAppSelfTestingTool` v1.0.3-beta
specification check (`-c`) with "check passed" (29/29 rules, 0 warnings).

## Security note

This package ships with no login protection by default (the upstream default): **anyone who can reach the app can upload and view pastes.** Use it only on a trusted home network, or set an admin password (`MICROBIN_ADMIN_USERNAME` / `MICROBIN_ADMIN_PASSWORD`) as documented on the app's help page.

## First run

1. Install **DockerEngine** from the TOS App Center (required dependency).
2. Install this app from the App Center and open it.
3. Open the web UI and share your first paste — no account is needed by default.

## Building the package

```bash
python3 build_packages.py --app microbin --publisher "<your registered developer name>"
```

This regenerates `dist/microbin/<platform>/microbin-fe2131art.tar.gz`
(plus `.sha256`) from the sources in `src/`. The publisher string must
match the developer name registered on the
[TOS Developer Platform](https://developer.terra-master.com).

## Support

Questions and issues about **this package** (not the upstream project):
please open an issue in this repository.

Upstream project: https://github.com/szabodanika/microbin

## License & attribution

MicroBin is developed by Dániel Szabó and contributors and is licensed
under the **BSD-3-Clause License**. The full upstream license text is included in
this repository as `upstream-LICENSE.txt`; the upstream source code is
available at https://github.com/szabodanika/microbin.

This repository contains only the TOS packaging files (metadata, listing
text, icon, compose configuration and the build script), provided under
the MIT License as well. "MicroBin" is the name of the upstream
open-source project; this package is a community packaging of it for
TerraMaster TOS and is not an official MicroBin project release.

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-microbin#privacy-policy

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.
