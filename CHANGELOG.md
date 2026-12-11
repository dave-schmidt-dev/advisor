# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.4.12] - 2026-12-11

### Changed
- Use GPT-6.3 Astra at high effort for explicit Astra requests. Automatic Standard and Specialist routing stays unchanged.
- Site pages follow the updated shared shell: opaque (non-frosted) sticky header, 1080px frame, sans body copy with mono labels and code, and the 680px breakpoint. The shell test now asserts an opaque header with no backdrop filter.
- Site pages adopt the full shared Zero Delta shell: tokens, one bordered frame, the shared footer (copyright line plus Home, Advisor, Privacy, Terms and Contact), headings, section labels, cards, buttons, focus rings, the compact breakpoint (now 680px) and reduced motion now come from `/assets/site-shell.css`, linked before `assets/style.css`. Header, content and footer share one inset at every width. Document eyebrows use the shared section label; Resources links use the shared button.
- Site Playwright coverage splits shared-shell checks into `web-tests/tests/shell.spec.js` and adds shared-footer and single-inset checks.
- Site pages use the shared Zero Delta header (logo mark, sticky pinned bar, nav underline) from `https://zerodelta.dev/assets/site-shell.css`, owned by the zero-delta-dev repository; the duplicated header CSS was removed from `site/assets/style.css`.

### Added
- The installer recognizes and preserves the exact Advisor 1.4.11 Astra role at `advisor-astra.toml.retired-v1.4.11` before installing GPT-6.3 Astra; edited or conflicting role files fail closed without mutation.

## [1.4.11] - 2026-11-17

### Changed
- Specialist tier and fixed `advisor-sol` alias now use `gpt-6.2-sol` / high (previously `gpt-6.1-sol` / high).
- Opt-in `advisor-astra` alias now uses `gpt-6.2-astra` / high (previously `gpt-6-astra` / high), remaining opt-in with no tier.
- The clean-host receipt scripts accept `advisor-sol` with `gpt-6.2-sol`.

### Added
- The installer safely upgrades the byte-exact Advisor 1.4.10 Sol and Astra roles, preserving them at `advisor-sol.toml.retired-v1.4.10` and `advisor-astra.toml.retired-v1.4.10`. Edited and conflicting role files fail closed without mutation.

## [1.4.10] - 2026-10-27

### Fixed
- Reject missing or symlinked installed configuration helpers before running configuration commands.
- Honor custom exception files in staged file-size checks, using their staged contents.
- Remove stale test counts from the verification summary and an extra trailing blank line from the diagnostics module.
- Fix early startup cancellation cleanup without deleting preexisting directories; cancellation waits for local directory setup to finish.

### Changed
- The automatic Standard default and fixed legacy `advisor-terra` alias now use
  `gpt-6.1-terra` / high (previously `gpt-5.6-terra` / high). Specialist remains
  `gpt-6.1-sol` / high, and explicit-only `advisor-astra` remains
  `gpt-6-astra` / high.
- The clean-host receipt scripts (`verify-clean-host.sh`, `run-clean-host-receipt.sh`)
  accept `advisor-terra` with `gpt-6.1-terra` and `advisor-sol` with `gpt-6.1-sol`;
  the Sol pair was still `gpt-6-sol` from before 1.4.7. The committed
  `docs/clean-host-smoke-receipt.json` records the old Terra model and needs an
  attended recapture before the next release.
- `run-advisor.sh` defines the monotonic-clock and UTC-timestamp helpers once instead of nine inline Python heredocs; the timestamp now comes from `date -u`, in the same format. `run-advisor.sh` drops to 473 lines.
- The three remaining settings mutators (`set_usage_journal`, `set_deadline`, `save_preset`) share one `_update_settings` lock/load/bump/validate/write helper; the revision and prior-backup sequence is unchanged.

### Added
- The installer safely upgrades the byte-exact Advisor 1.4.9 Terra role, preserving
  it at `advisor-terra.toml.retired-v1.4.9`. Edited and conflicting role files fail
  closed without mutation.

### Removed
- Unused `save_catalog` writer and `MAX_EVENTS` constant, plus their `advisor_config` facade exports and Vulture whitelist lines. No caller existed in the plugin, tests, or other projects.
- Unenforced `plugins/advisor/settings.schema.json` (nothing loaded it; `validate_settings` is the contract). The next package contains one fewer file.
- 46 unreferenced re-exports from the `advisor_config.py` facade (constants, validators, and internal helpers with no consumer); the config CLI and every name used by tests are unchanged.
- Four superseded drafts (`docs/{privacy-policy,support,terms,website}-draft.md`) and the 1.4.4, 1.4.5 and 1.4.6 site walkthroughs; git history is the record, and the 1.4.7 walkthrough now points to `a8680c3` for the 1.4.6 detail.
- Unreachable `set_selection` and `reset_selections` saved-selection writers, their facade exports and Vulture whitelist lines, and `test_reset_only_restores_selections`. The `set` and `reset` CLI commands still reject as legacy-only, and existing `settings.json` files with `selections` still load. `shipped_default_launch_eligible` and `models.json` `defaults` stay: the `models list` view still reads them.

## [1.4.9] - 2026-10-01

### Changed
- The plugin now ships byte-exact copies of the root `LICENSE` and `NOTICE.md`
  at `plugins/advisor/LICENSE` and `plugins/advisor/NOTICE.md`, so the tracked
  plugin inventory automatically includes the required upstream copyright and
  permission notice.
- The manifest and public listing long descriptions replace the blanket
  "Zero Delta receives no packets" claim with the accurate no-automatic-relay
  and no-telemetry wording; voluntarily shared support receipts are covered by
  the privacy policy.
- The published privacy page distinguishes no automatic transmission of
  consultation packets or responses to Zero Delta from voluntary user sharing
  of redacted receipts, and adds the public GitHub issue support disclosure
  (identity, content, purpose, recipients, retention, and deletion). The
  support page keeps minimal redacted diagnostics user-initiated only. The
  terms effective date is unchanged.
- The manifest, public listing, README, and website no longer claim preventive
  tool-free isolation. They now state the actual contract: the consultation
  child is launched in a read-only sandbox and instructed to use zero tools,
  and the launcher validates the recorded runtime after execution and rejects
  the result on any observed tool call, which is a post-execution acceptance
  check. The privacy page states that a prohibited tool call may read
  additional locally accessible data before rejection and that rejection
  cannot undo information already processed by OpenAI.
- Python 3.11 or newer (the standard-library `tomllib` requirement) is now
  declared in the manifest long description, the public listing prerequisites,
  the README, and the support and terms pages.

### Added
- The candidate inventory gate now enforces exact root/plugin notice parity,
  with candidate tests covering a missing or tampered plugin notice copy, and
  repository verification requires the same byte-exact parity.
- The consultation launcher now runs an explicit Python version preflight
  immediately after the `python3` presence check and before helper imports,
  packet capture, or any provider launch. An older Python returns the existing
  `ADVISOR TRANSPORT: unavailable` diagnostic mentioning Python 3.11+ with no
  traceback, and black-box regression coverage uses a synthetic old-version
  Python to assert the failure, the diagnostic, and the absence of any
  provider launch or packet capture.

## [1.4.8] - 2026-10-01

### Changed
- The plugin manifest and marketplace listing now use the Developer Tools
  category (previously Productivity), and the manifest adds
  `interface.supportURL` at `https://zerodelta.dev/advisor/support/`. The
  display name remains Codex Advisor; the reported name check was incomplete
  and did not identify a naming violation.
- The short and long directory descriptions are simplified and now match
  `docs/public-listing.md` exactly.
- The published privacy page explicitly discloses data categories, purposes,
  recipients, retention, and controls, effective 1 October 2026. The terms
  effective date is unchanged.
- The support page adds a concise private-support and privacy contact section.

### Added
- The upload-readiness gate now requires the real manifest interface to carry
  the public support URL, the Developer Tools category, and short/long
  description parity with the public listing, with tests covering a missing
  support URL, URL mismatch, and description drift.

## [1.4.7] - 2026-10-01

### Changed
- The automatic Specialist default and fixed legacy `advisor-sol` alias now use
  `gpt-6.1-sol` / high (previously `gpt-6-sol` / high). Standard remains
  `gpt-5.6-terra` / high, and explicit-only `advisor-astra` remains
  `gpt-6-astra` / high.

### Added
- The installer safely upgrades the byte-exact Advisor 1.4.6 Sol role, preserving
  it at `advisor-sol.toml.retired-v1.4.6`. Edited and conflicting role files fail
  closed without mutation.

[1.4.7]: https://github.com/dave-schmidt-dev/advisor/releases/tag/v1.4.7

[1.4.8]: https://github.com/dave-schmidt-dev/advisor/releases/tag/v1.4.8

[1.4.9]: https://github.com/dave-schmidt-dev/advisor/releases/tag/v1.4.9

[1.4.10]: https://github.com/dave-schmidt-dev/advisor/releases/tag/v1.4.10

[1.4.11]: https://github.com/dave-schmidt-dev/advisor/releases/tag/v1.4.11

[1.4.12]: https://github.com/dave-schmidt-dev/advisor/releases/tag/v1.4.12
