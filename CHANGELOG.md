# Changelog

## [1.3.2](https://github.com/JorisJonkers-dev/arr/compare/v1.3.1...v1.3.2) (2026-12-30)


### Bug Fixes

* **ci:** cancel superseded runs and skip label events ([#46](https://github.com/JorisJonkers-dev/arr/issues/46)) ([fd01d5c](https://github.com/JorisJonkers-dev/arr/commit/fd01d5c16ce2c80bdcb7774ef3195c050f28c088))
* **deps:** update linuxserver/bazarr docker tag to v1.6.2 ([#48](https://github.com/JorisJonkers-dev/arr/issues/48)) ([396f62c](https://github.com/JorisJonkers-dev/arr/commit/396f62cefac388be0ea3bb82f8d984ca16c4f6bb))
* **deps:** update linuxserver/bazarr docker tag to v1.6.3 ([#60](https://github.com/JorisJonkers-dev/arr/issues/60)) ([eafc068](https://github.com/JorisJonkers-dev/arr/commit/eafc068da111cbb588d313da4f615fc7c862b36c))
* **deps:** update linuxserver/bazarr:1.6.2 docker digest to 0cefde3 ([#58](https://github.com/JorisJonkers-dev/arr/issues/58)) ([bd82162](https://github.com/JorisJonkers-dev/arr/commit/bd82162611430db6334e42673dc0fa2f121258e5))

## [1.3.1](https://github.com/JorisJonkers-dev/arr/compare/v1.3.0...v1.3.1) (2026-11-12)


### Bug Fixes

* **hygiene:** never cancel a run of the required hygiene checks ([#43](https://github.com/JorisJonkers-dev/arr/issues/43)) ([9f1c7c1](https://github.com/JorisJonkers-dev/arr/commit/9f1c7c1c7d3859221a9321370e3a71a18f0e88af))

## [1.3.0](https://github.com/JorisJonkers-dev/arr/compare/v1.2.1...v1.3.0) (2026-10-30)


### Features

* declare sonarr's, radarr's and bazarr's public and LAN exposures, so the estate edge renders their routes ([#32](https://github.com/JorisJonkers-dev/arr/issues/32)) ([ffcfc66](https://github.com/JorisJonkers-dev/arr/commit/ffcfc666f8147fa17f8b66f3663b7402b56d40f4))

## [1.2.1](https://github.com/JorisJonkers-dev/arr/compare/v1.2.0...v1.2.1) (2026-10-21)


### Miscellaneous Chores

* Renovate alone updates dependencies, so Dependabot's fallback goes ([#24](https://github.com/JorisJonkers-dev/arr/issues/24)) ([1add988](https://github.com/JorisJonkers-dev/arr/commit/1add988e073132bacd9963e3ccc78285eb7d7e2e))

## [1.2.0](https://github.com/JorisJonkers-dev/arr/compare/v1.1.0...v1.2.0) (2026-10-21)


### Features

* the images lock records each image's upstream version, and an upstream bump releases ([#19](https://github.com/JorisJonkers-dev/arr/issues/19)) ([3fd3518](https://github.com/JorisJonkers-dev/arr/commit/3fd3518579a97203b2afbbe9afbf96e1593516cb))

## [1.1.0](https://github.com/JorisJonkers-dev/arr/compare/v1.0.4...v1.1.0) (2026-10-19)


### Features

* declare the edges to prowlarr and qbittorrent, so each is reached by its Application Id ([#14](https://github.com/JorisJonkers-dev/arr/issues/14)) ([218bc4f](https://github.com/JorisJonkers-dev/arr/commit/218bc4ff2cb51d6c2f8ba36f357ba6a849c0e271))

## [1.0.4](https://github.com/JorisJonkers-dev/arr/compare/v1.0.3...v1.0.4) (2026-10-19)


### Bug Fixes

* point sonarr's and radarr's TMPDIR at /tmp, since the image's sits below /run ([#12](https://github.com/JorisJonkers-dev/arr/issues/12)) ([dd4bb43](https://github.com/JorisJonkers-dev/arr/commit/dd4bb43bb9b4100c089228e7eda9e15d5fe5cbc6))

## [1.0.3](https://github.com/JorisJonkers-dev/arr/compare/v1.0.2...v1.0.3) (2026-10-18)


### Bug Fixes

* start each app directly as deploy, without s6, which a pod's root-owned /run stops ([#8](https://github.com/JorisJonkers-dev/arr/issues/8)) ([5356cb2](https://github.com/JorisJonkers-dev/arr/commit/5356cb264dd0d6a16af715b56267d8dfb7292a56))

## [1.0.2](https://github.com/JorisJonkers-dev/arr/compare/v1.0.1...v1.0.2) (2026-10-18)


### Bug Fixes

* clear every setuid and setgid bit, so s6 starts as deploy where the pod allows privilege escalation ([#6](https://github.com/JorisJonkers-dev/arr/issues/6)) ([16cd2aa](https://github.com/JorisJonkers-dev/arr/commit/16cd2aaaa4a7a331572c674e31175c1b8072e9ec))

## [1.0.1](https://github.com/JorisJonkers-dev/arr/compare/v1.0.0...v1.0.1) (2026-10-18)


### Bug Fixes

* give each app's config a claim of its own name, so the three do not share one ([#4](https://github.com/JorisJonkers-dev/arr/issues/4)) ([c91f4b0](https://github.com/JorisJonkers-dev/arr/commit/c91f4b046673e7f41cbee7edc7fd5aa240b29382))

## 1.0.0 (2026-10-18)


### Features

* sonarr, radarr and bazarr as deploy under a read-only root, mounting the media library, and their Project Intent ([622c901](https://github.com/JorisJonkers-dev/arr/commit/622c901c9e41321d8d74c47bbeb94a844a63d492))
