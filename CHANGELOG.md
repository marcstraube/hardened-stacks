# Changelog

## [3.0.0](https://github.com/marcstraube/hardened-stacks/compare/v2.1.0...v3.0.0) (2026-12-09)


### ⚠ BREAKING CHANGES

* **authentik:** authentik must be updated to 2026.8.7 first, and AUTHENTIK_URL must be set in .env before updating. See MIGRATION.md.

### Features

* **authentik:** update to 2026.11.0 ([#32](https://github.com/marcstraube/hardened-stacks/issues/32)) ([32f5c54](https://github.com/marcstraube/hardened-stacks/commit/32f5c54bbf91e055cdc1330b55c36992e9b88c22))
* **backrest:** add new stack ([#27](https://github.com/marcstraube/hardened-stacks/issues/27)) ([3083e0f](https://github.com/marcstraube/hardened-stacks/commit/3083e0f43729208e6f1f77b6c861e0b29bd09080))


### Bug Fixes

* **authentik:** update to 2026.8.7 ([#31](https://github.com/marcstraube/hardened-stacks/issues/31)) ([ec7d010](https://github.com/marcstraube/hardened-stacks/commit/ec7d0102996766e11d31cda92171fe8f4b543f19))
* **ci:** pin socket-proxy by digest and pick highest Forgejo release ([#30](https://github.com/marcstraube/hardened-stacks/issues/30)) ([0a82792](https://github.com/marcstraube/hardened-stacks/commit/0a827924c457ba6ff08d652e45d20ff69a69aac4))

## [2.1.0](https://github.com/marcstraube/hardened-stacks/compare/v2.0.0...v2.1.0) (2026-11-24)


### Features

* **immichframe:** add new stack ([#25](https://github.com/marcstraube/hardened-stacks/issues/25)) ([1b7fedf](https://github.com/marcstraube/hardened-stacks/commit/1b7fedf7960bd79eca429fd382924849bdb12f3a))


### Dependencies

* **deps:** update redis and meilisearch ([#24](https://github.com/marcstraube/hardened-stacks/issues/24)) ([d2d56e7](https://github.com/marcstraube/hardened-stacks/commit/d2d56e78969054ade4cd67fd5133f4edb0ce7785))

## [2.0.0](https://github.com/marcstraube/hardened-stacks/compare/v1.0.2...v2.0.0) (2026-11-22)


### ⚠ BREAKING CHANGES

* immich, paperless-ngx and n8n move to Postgres 18. Dump the database before updating and restore it into the new data directory (mounted at /var/lib/postgresql). homarr v2 and immich v3 migrate their data on first start; create a backup first.

### Features

* new stacks, major updates and stack documentation ([#21](https://github.com/marcstraube/hardened-stacks/issues/21)) ([028e5d0](https://github.com/marcstraube/hardened-stacks/commit/028e5d0a10015ff959af60ebfb755308cd5ce182))

## [1.0.2](https://github.com/marcstraube/hardened-stacks/compare/v1.0.1...v1.0.2) (2026-10-31)


### Bug Fixes

* **ci:** match the detect-secrets hook to the baseline version ([#18](https://github.com/marcstraube/hardened-stacks/issues/18)) ([6faf5c3](https://github.com/marcstraube/hardened-stacks/commit/6faf5c3588822ae70ade321434253d5c29f857f0))
* **forgejo:** allow chroot for the built-in sshd ([#20](https://github.com/marcstraube/hardened-stacks/issues/20)) ([b6cc5b2](https://github.com/marcstraube/hardened-stacks/commit/b6cc5b2145384eddc9e0e063d7a71e80652b4770))

## [1.0.1](https://github.com/marcstraube/hardened-stacks/compare/v1.0.0...v1.0.1) (2026-04-30)


### Bug Fixes

* **ci:** fix lint trigger and update-images quoting ([#2](https://github.com/marcstraube/hardened-stacks/issues/2)) ([ed56afe](https://github.com/marcstraube/hardened-stacks/commit/ed56afe87c99e0620730b827dcc44ed19b677ef4))
* **ci:** show image updates in changelog ([#14](https://github.com/marcstraube/hardened-stacks/issues/14)) ([2f69e0e](https://github.com/marcstraube/hardened-stacks/commit/2f69e0eac73180463dffda8eba4e675d07af0f5f))
* **ci:** use GitHub App token for update-images PRs ([#12](https://github.com/marcstraube/hardened-stacks/issues/12)) ([d92e93e](https://github.com/marcstraube/hardened-stacks/commit/d92e93eae6e83d5f650d72d09e09242abf4de0d8))
* **ci:** use releases list for n8n version check ([#4](https://github.com/marcstraube/hardened-stacks/issues/4)) ([34d8143](https://github.com/marcstraube/hardened-stacks/commit/34d814387137df84111530c371740b9fe5c01210))


### Dependencies

* **deps:** update docker images ([#13](https://github.com/marcstraube/hardened-stacks/issues/13)) ([3bb9cb4](https://github.com/marcstraube/hardened-stacks/commit/3bb9cb44da7e0d3f4b113b6b48b7f1d22e4e7c6e))
