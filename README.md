# ddphotos for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for ddphotos 1.34.17,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/dougdonohoe/ddphotos
Help / documentation: https://github.com/dougdonohoe/ddphotos/blob/main/docs/DOCKER.md
Source repository: https://github.com/fe2131-art/tos-ddphotos
Publisher: fe2131-art

## Package contents

The submitted package (`ddphotos-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `ddphotos-fe2131art.lang`, `ddphotos-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-ddphotos#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-ddphotos (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: by default this package makes no automatic external calls, sends no telemetry and performs no update checks; it runs the photogen, build and serve tools directly and does not run the wrapper script's daily Docker Hub update check. Photogen resizes photos locally and sends nothing out. If an album contains a video, photogen needs ffmpeg, which is not bundled: it downloads a static ffmpeg build (about 120 MB, SHA-256 verified) on first use into the app data folder; photo-only sites never download anything, and video transcoding has not been verified inside this TOS package. If you configure an album to sync from Immich or PhotoPrism, photogen contacts only the Immich or PhotoPrism instance you configure, with the credentials you provide; sync is off by default and nothing is configured in this package. The site itself makes no external calls. The app has no login, no accounts and no default password; keep port 19109 on a trusted LAN only and never forward it to the internet.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: by default this package makes no automatic external calls, sends no telemetry and performs no update checks; it runs the photogen, build and serve tools directly and does not run the wrapper script's daily Docker Hub update check. Photogen resizes photos locally and sends nothing out. If an album contains a video, photogen needs ffmpeg, which is not bundled: it downloads a static ffmpeg build (about 120 MB, SHA-256 verified) on first use into the app data folder; photo-only sites never download anything, and video transcoding has not been verified inside this TOS package. If you configure an album to sync from Immich or PhotoPrism, photogen contacts only the Immich or PhotoPrism instance you configure, with the credentials you provide; sync is off by default and nothing is configured in this package. The site itself makes no external calls. The app has no login, no accounts and no default password; keep port 19109 on a trusted LAN only and never forward it to the internet.
