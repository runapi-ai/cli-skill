# Changelog

## [v0.4.0](https://github.com/runapi-ai/cli-skill/releases/tag/v0.4.0) - 2026-12-17

### Added
- Document bug report inputs, receipt handling and retries with the same idempotency key.


## [v0.3.2](https://github.com/runapi-ai/cli-skill/releases/tag/v0.3.2) - 2026-11-30

### Changed
- Update Suno model references and examples in the RunAPI CLI skill from legacy versions to `suno-v6`.

### Fixed
- Document that a wait timeout leaves the task running and how to retrieve it with the task ID and runapi get command from the JSON error details.


## [v0.3.1](https://github.com/runapi-ai/cli-skill/releases/tag/v0.3.1) - 2026-09-28

### Added
- Document x402 payment flows and Task polling for agent workflows using the RunAPI CLI.


## [v0.3.0](https://github.com/runapi-ai/cli-skill/releases/tag/v0.3.0) - 2026-08-17

### Added
- Guide agents through persistent File lifecycle commands and multipart Upload composition while preserving temporary file upload guidance.


## [v0.2.17](https://github.com/runapi-ai/cli-skill/releases/tag/v0.2.17) - 2026-08-14

### Fixed
- Remove the installation example that directs users to a deleted CLI release.


## [v0.2.16](https://github.com/runapi-ai/cli-skill/releases/tag/v0.2.16) - 2026-08-12

### Changed
- Select a listed service and operation from installed CLI help before reading the request contract or submitting a one-off task.
- Route one-off results through installed CLI commands with synchronous defaults, explicit async requests, verified deliverables, and bounded recovery.


## [v0.2.15](https://github.com/runapi-ai/cli-skill/releases/tag/v0.2.15) - 2026-08-10

### Changed
- Complete marketplace distribution for the RunAPI CLI skill.


## [v0.2.14](https://github.com/runapi-ai/cli-skill/releases/tag/v0.2.14) - 2026-08-04

### Changed
- Explain local listener limits, idle polling timing, immediate event delivery, and retry guidance.
- Document that local listeners honor the server's Retry-After delay when retrying.


## [v0.2.13](https://github.com/runapi-ai/cli-skill/releases/tag/v0.2.13) - 2026-07-31

### Changed
- Document the acknowledge-before-forward boundary and one-attempt handling for local HTTP failures.


## [v0.2.12](https://github.com/runapi-ai/cli-skill/releases/tag/v0.2.12) - 2026-07-28

### Added
- Document public Price Schedule and task reservation quote commands.


## [v0.2.11](https://github.com/runapi-ai/cli-skill/releases/tag/v0.2.11) - 2026-07-20

### Changed
- Document explicit per-key Listen Signing Secret rotation without replacing the business API key.
- Require local verifier updates and listener restarts after rotation.


## [v0.2.10](https://github.com/runapi-ai/cli-skill/releases/tag/v0.2.10) - 2026-07-17

### Changed
- Document JSON API key discovery, explicit stable-ID selection, strict project configuration, and per-key listener secret retrieval.
- Guide agents through login-required, missing-selection, cross-member configuration, and unusable-key recovery without silently selecting another key.
- Require listener users upgrading from the previous behavior to update the CLI, log in again, replace the webhook secret, and restart listeners.

## [v0.2.9](https://github.com/runapi-ai/cli-skill/releases/tag/v0.2.9) - 2026-06-25

### Changed
- Document that supported RunAPI CLI create commands can accept local media file paths and upload them automatically.

## [v0.2.8](https://github.com/runapi-ai/cli-skill/releases/tag/v0.2.8) - 2026-06-18

### Changed
- Sync skill content with the latest API surface

## [v0.2.7](https://github.com/runapi-ai/cli-skill/releases/tag/v0.2.7) - 2026-06-01

### Changed
- Align skill with upstream Input Contract and public API vocabulary changes
- Update endpoint definitions and field constraints

## [v0.2.6](https://github.com/runapi-ai/cli-skill/releases/tag/v0.2.6) - 2026-05-22

Initial release.
