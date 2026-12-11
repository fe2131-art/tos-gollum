# gollum for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for gollum 6.1.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/gollum/gollum
Help / documentation: https://github.com/gollum/gollum
Publisher: fe2131-art

## Package contents

The submitted package (`gollum-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `gollum-fe2131art.lang`, `gollum-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package makes no third-party API calls and sends no data off the NAS. User icons default to none, so no Gravatar requests are made. PlantUML diagram blocks point at a PlantUML server an administrator would have to configure in config.rb (upstream default http://localhost:8080 on this NAS itself); no config.rb is packaged. No analytics or telemetry. Note: Gollum has no built-in authentication, so anyone who can reach the port can read, create, edit and delete pages; keep it on a trusted LAN only. Root-start exemption: the container starts as root only so the wrapper can chown the TOS data folder to the image user www-data (1000:1000); it then drops to www-data via su before execing the upstream entrypoint, so Gollum itself never runs as root. Root only affects file ownership inside the mounted data folder

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package makes no third-party API calls and sends no data off the NAS. User icons default to none, so no Gravatar requests are made. PlantUML diagram blocks point at a PlantUML server an administrator would have to configure in config.rb (upstream default http://localhost:8080 on this NAS itself); no config.rb is packaged. No analytics or telemetry. Note: Gollum has no built-in authentication, so anyone who can reach the port can read, create, edit and delete pages; keep it on a trusted LAN only.
