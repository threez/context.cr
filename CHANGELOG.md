# Changelog

All notable changes to this project are documented here. Format loosely
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions
follow `shard.yml`'s own `version:` field (synced via `make version`, then
tagged via `make tag`).

## [Unreleased]

## [0.1.5] - 2026-12-27

### Fixed

- `with_values` without any arguments hid all inherited values in its block.

## [0.1.2] - 2026-10-11

- Upgraded to ameba 1.7.0 and standardized the CI pipeline (split lint/test
  jobs, pinned Crystal version, shards cache).
