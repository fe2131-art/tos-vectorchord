# vectorchord for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for vectorchord pg18-v1.1.1,
packaged unmodified from the official upstream Docker image.
Official site: https://vectorchord.ai/
Help / documentation: https://github.com/supervc-stack/VectorChord
Source repository: https://github.com/fe2131-art/tos-vectorchord
Publisher: fe2131-art

## Package contents

The submitted package (`vectorchord-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `vectorchord-fe2131art.lang`, `vectorchord-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-vectorchord#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-vectorchord (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package sends no telemetry and works offline; it makes no outbound connections of its own, and the only network traffic is the PostgreSQL connections you make to port 19087 yourself. There is no web UI: connect with psql or any PostgreSQL client to <NAS>:19087, database postgres, user postgres, with the password generated on first start into data/postgres-password.txt in the app data folder (mode 600, never printed to the log). The vchord extension is created automatically on first start in the postgres database; run CREATE EXTENSION vchord CASCADE yourself in any other database you create. The upstream software is dual-licensed AGPL-3.0 OR Elastic License v2, and this package is distributed under AGPL-3.0. This package is not affiliated with or endorsed by TensorChord. Port 19087 is a database port; keep it on a trusted LAN only and never expose it directly to the internet.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package sends no telemetry and works offline; it makes no outbound connections of its own, and the only network traffic is the PostgreSQL connections you make to port 19087 yourself. There is no web UI: connect with psql or any PostgreSQL client to <NAS>:19087, database postgres, user postgres, with the password generated on first start into data/postgres-password.txt in the app data folder (mode 600, never printed to the log). The vchord extension is created automatically on first start in the postgres database; run CREATE EXTENSION vchord CASCADE yourself in any other database you create. The upstream software is dual-licensed AGPL-3.0 OR Elastic License v2, and this package is distributed under AGPL-3.0. This package is not affiliated with or endorsed by TensorChord. Port 19087 is a database port; keep it on a trusted LAN only and never expose it directly to the internet.
