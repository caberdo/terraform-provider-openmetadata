The acceptance window in `.github/openmetadata-versions.txt` now tracks the
current stable releases: OpenMetadata 1.13.6, 1.13.7, 2.0.10, 2.1.0 and 2.1.1.
The compose fallbacks follow the newest entry, so a plain `make testacc-docker`
runs 2.1.1.
