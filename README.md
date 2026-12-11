# Codex Advisor

Codex Advisor automatically adds a fresh, read-only second opinion when Codex
identifies a material technical decision. The consultation child is launched in
a read-only sandbox and instructed to use zero tools; after execution the
launcher inspects the recorded runtime and rejects the result if it observes
any tool call. This is a post-execution acceptance check, not preventive tool
isolation. Rejection cannot undo information already processed through a
prohibited tool call. Advisor does not implement, deploy, or make the final decision.

## Install

Install [**Codex Advisor** from the official Plugins Directory](https://chatgpt.com/plugins/plugins_6a984f37e9c88191a2a777998f7b0521). It requires
**Codex CLI** or **Codex desktop** and `python3` 3.11 or newer (the launcher
uses the standard-library `tomllib` module); generic ChatGPT is not a supported runtime.

Advisor uses Standard (Terra/high) for ordinary bounded material architecture,
interface, data-model, and generic-advisor decisions. It uses Specialist (GPT-6.2 Sol/high)
only when targeted evidence still leaves a cross-module/system design, compatibility
or concurrency boundary, competing diagnosis, security/trust boundary, recovery,
irreversible migration, or data-loss decision unresolved. Project importance,
security adjacency, or an ordinary architecture question alone stays Standard. It
leaves factual, mechanical, and explicitly no-delegation work alone.

## Links

- [Support](https://zerodelta.dev/advisor/support/)
- [Privacy Policy](https://zerodelta.dev/advisor/privacy/)
- [Terms of Service](https://zerodelta.dev/advisor/terms/)
- [Public listing draft](docs/public-listing.md) and [1.4.12 site walkthrough](docs/site-walkthrough-1.4.12.md)

## Development

```sh
sh plugins/advisor/scripts/verify.sh --static
```

### Important files

- `plugins/advisor/scripts/advisor_config.py` is the CLI facade. Its siblings are `advisor_state.py`, `advisor_catalog.py`, `advisor_settings.py`, `advisor_journal.py`, `advisor_discovery.py`, `advisor_canary.py`, and `advisor_doctor.py`.
- `plugins/advisor/scripts/advisor_process.py`, `run-advisor.sh`, and `advisor-config.sh` provide bounded process, consultation, and configuration transport.
- `tests/verify/` contains the repository-level shell checks sourced by `plugins/advisor/scripts/verify.sh`; `scripts/check_file_size.py` enforces source and test file limits.

### Git hooks

`pre-commit install` installs both stages (`pre-commit` and `pre-push`).
- `pre-commit` runs Ruff linting (`ruff-check`), Vulture dead-code detection (`vulture`), and `file-size` (`python3 scripts/check_file_size.py --staged`).
- `pre-push` runs `file-size-all` (`python3 scripts/check_file_size.py --all`), `repo-tests` (`python3 -m unittest discover -s tests -p 'test_*.py'`), and the full verification suites: `advisor-verify` (`sh plugins/advisor/scripts/verify.sh`), `upload-readiness-tests` (`python3 -m unittest public-release/test_upload_readiness.py`), and `site-playwright` (`npm --prefix web-tests test`).
- `.file-size-exceptions` records a reason for each existing file over the 800-line limit; files above 500 lines receive a warning.
- `web-tests` needs `npm --prefix web-tests ci` once. Every page links the shared Zero Delta shell at root-absolute `/assets/site-shell.css` before `assets/style.css`, and uses `/assets/zd-mark.png`. The shell supplies the tokens, frame, header, shared footer, headings, cards, buttons, links, focus rings, the 680px breakpoint and reduced motion; `site/assets/style.css` keeps only documentation components. The tests (`web-tests/tests/site.spec.js` for content, `shell.spec.js` for the shared header, footer and inset, fixtures in `site-fixtures.js`) serve those two files from a sibling `../zero-delta-dev/assets` checkout (override with `ZERO_DELTA_SHELL_DIR`). On the live site, deploy zero-delta-dev first and then this site right after: the shell change restyles live Advisor pages as soon as it is published. Both in one step:

  ```sh
  cd ~/Documents/Projects/zero-delta-dev && ./deploy.sh && cd ../advisor && ./deploy-site.sh
  ```

  Claude Code's auto-mode safety check has blocked agent-run deploys. Run the commands yourself, or add the allow rules `Bash(./deploy.sh)` and `Bash(./deploy-site.sh)`.

The implementation contract is in the [plugin skill](plugins/advisor/skills/consultation/SKILL.md),
[SPEC.md](SPEC.md), and [INVARIANTS.md](INVARIANTS.md).

Before releasing a version, follow [the release process](docs/release-process.md):
update descriptions and deploy and verify the reviewed website, then commit and push
the exact source. Create or update the matching GitHub `vVERSION` release with the
exact marketplace ZIP, verify its tag/source and downloaded asset SHA-256 separately,
then run `public-release/verify-upload-ready.sh` immediately before the owner uploads.
Completion requires the website, descriptions, GitHub release, and owner-confirmed
marketplace publication; a ZIP alone is only a candidate.

The candidate inventory gate requires byte-exact plugin copies of the root
`LICENSE` and `NOTICE.md` at `plugins/advisor/LICENSE` and
`plugins/advisor/NOTICE.md`, so the tracked plugin archive always ships the
upstream copyright and permission notice; a missing or tampered plugin notice
copy fails the gate.

## Selection and discovery

New consultations use `--tier standard|specialist`. The installed live file
`advisor.toml`, beside the loaded skill, is authoritative: Standard defaults to
Terra/high and Specialist to GPT-6.2 Sol/high. Edit its two documented TOML sections and the
next consultation uses the changed pair. No discovery, catalog registration, canary,
state setup, or file copy is required. A future syntactically valid selector is
permitted subject to account/runtime support; changing Specialist to Astra opts into
its higher usage. Plugin updates or reinstalling can replace in-place edits.
Advisor freezes the model, effort, content-digest source revision, transport contract,
and 30–900 second total deadline before launch, so retries do not choose a newer model
or fallback. The legacy `--role advisor-terra` and `--role advisor-sol` aliases remain
fixed Terra/high and GPT-6.2 Sol/high routes and do not follow `advisor.toml`.
The explicit `--role advisor-astra` alias is a separate opt-in GPT-6.3 Astra/high route; it is
never chosen by Standard/Specialist defaults or trigger selection and does not change
tier defaults.

The installed copy includes `scripts/advisor-config.sh`. `show` and `doctor` display
the actual `advisor.toml` pairs, path, and source revision. Its catalog, preset, and
canary commands are retained advanced tools under Codex home; they do not select a
normal `--tier` consultation. `set` and `reset` reject with that guidance, while
`restore` reports that it restores legacy local state only.

The catalog records `codex-cli 0.153.2` only as tested provenance; it is not an
eligibility pin. A CLI update does not invalidate a canary receipt or the built-in
defaults. The transport's runtime identity, effort, read-only, zero-tool, and schema
checks remain the acceptance boundary. That observed CLI's app-server rejects the
isolation flags discovery requires, so refresh safely returns unavailable and leaves
state unchanged; adding a selector is the manual path. It does not establish that a
real model inference has passed. Actual model canaries require explicit usage
authorization and remain pending for this candidate.

The optional content-free usage journal is disabled by default. `journal enable`,
`journal status`, `journal disable`, and `journal clear` control it. On a later journal
write, Advisor prunes records older than 30 days and keeps the bounded local count; it
does not run a background deletion service.

## Response contract

The wrapper accepts model output only as one object matching its installed JSON Schema,
the sole supported wrapper model-output format. Direct/native role invocation is unsupported and is not schema-validated. After
runtime inspection, wrapper-owned semantic validation renders the accepted object as
the canonical eight-line `ADVISOR RESPONSE` receipt. A runtime-valid
response-validation failure exposes only a redacted failure class and field and gets
one fresh corrective retry, with at most two children. Runtime, identity,
isolation, provenance, or tool failures are terminal. Rejected content remains private
to the mode-0700 consultation directory, is never emitted or copied into a retry
prompt, and is removed by cleanup on handled exits.

During local directory creation and permission setup, cancellation is recorded and
handled after those filesystem operations return, so ownership is established before
cleanup removes anything. Setup failures keep their failure result; a cancellation
after successful setup returns the cancellation result. A stalled filesystem can delay
this startup cancellation, and an uncatchable kill or abrupt shutdown can leave an
empty directory before ownership is recorded. Cleanup preserves preexisting directories.

When the Codex shell tool returns a nonempty `session_id`, that is nonterminal
progress, not an Advisor result. The caller drains that exact handle with
`write_stdin`, accumulates all returned tool output, waits for terminal exit, and
then extracts exactly one schema-v3 envelope and explicitly emits it from the
enclosing call before rendering a receipt. Outer waits and heartbeats are not result
evidence.
