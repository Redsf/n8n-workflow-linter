# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/), and the project aims to follow
[Semantic Versioning](https://semver.org/).

## [1.0.0] - 2026-11-25

First stable release. The `n8n-lint` CLI flags, the rule IDs, the
`.n8nlintrc.json` format, the `github` and `json` output formats, and the
GitHub Action inputs are now a stable interface: a breaking change to any of
them will require a 2.0.0. The `v1` tag now points at this release, so
`uses: Redsf/n8n-workflow-linter@v1` picks up everything since 0.1.0.

### Release

- Package status raised from Beta to Production/Stable.
- Pinned install commands (`@v1.0.0`) in the README, and the pre-commit
  example now uses `rev: v1.0.0`.
- Terminal demo GIF in the README.
- CI test job pinned to `ubuntu-24.04`, which still provides Python 3.9;
  `ubuntu-latest` (26.04) no longer does.

### Changed

- **The web report is now shaped like an inspection certificate** rather than a
  dashboard. A card grid presents eleven findings as eleven equal tiles, when the
  information is that two of them expose a credential and six are naming nits.
  The page now leads with a colophon recording who issued the check and against
  what, states the verdict in the largest type on the page, and lists findings as
  a numbered schedule, worst first, separated by hairlines.
- One rule governs the palette: the only colour on the page is a finding. Buttons
  and links are ink, focus is a system blue, nothing is tinted for atmosphere.
- No web fonts, which is principle more than craft: the page claims nothing is
  requested while you use it, and a font call would be a footnote on that claim.
- Fixed rem type scale in place of fluid clamps, which suit pages read at
  arbitrary widths rather than a tool read at a desk.

### Fixed

- The paste panel was open on page load: a class setting `display` outranks the
  user-agent rule for `[hidden]`.
- Fix steps that open with a lead-in sentence swept that sentence into the list
  as step 1, pushing every real step down a number.
- The pre-formatted cost block widened the whole page on mobile instead of
  scrolling inside itself, because grid children default to `min-width: auto`.
- The record block held 375px of non-wrapping labels on a 320px screen.

### Added

- `PRODUCT.md` recording the register, the two audiences the page serves, and the
  principles it was built against.
- A print stylesheet. The output is a document, so it should survive being
  printed like one.
- **A browser build**, deployed to GitHub Pages. Drop a workflow export on the
  page and get the same 17 rules, verdict, and plain-language explanations with
  no Python and no terminal.
  - Runs the real package compiled to WebAssembly via Pyodide. The workflow file
    is never uploaded — a tool for finding leaked credentials should not ask you
    to send those credentials to a server, and the page invites you to confirm it
    in the Network tab.
  - CI rebuilds the wheel the page installs on every push to `main`, so the site
    cannot drift from the CLI. A rule added to the package is live on the page
    without anyone editing JavaScript.
  - A sample workflow is bundled, so the page is useful to someone who does not
    have an n8n export to hand — the most likely first visitor.
  - Info-level findings are collapsed by default. With 17 rules, minor notes
    otherwise bury the errors.
  - Plain/technical toggle, copy and download of the report.
- `n8n_linter.api` — `analyze()`, `analyze_json()`, and `rule_catalogue()`, for
  callers that hold the JSON as a string and want structured results rather than
  printed text. Returns plain dicts and lists, so `json.dumps` on the result is
  valid; a test asserts the round trip, since on the far side it is JavaScript.
  A second test asserts this parser and the CLI loader agree on what counts as a
  valid workflow, so the two front ends cannot disagree about a file.
- `scripts/build-web.sh` — builds the wheel and writes the manifest naming it.

## [0.2.0] — 2026-07-31

### Added

- **Cost rules.** Three rules that ask a question no other n8n linter asks: what
  will this workflow spend, and is that the cheapest way to get the job done.
  - `expensive-model-high-frequency` (warning) — a frontier-tier model on a
    schedule firing more than hourly. Reports an estimated monthly range, names
    cheaper models with the saving for each, and prints every assumption behind
    the number.
  - `polling-trigger-cost` (warning) — a schedule firing more often than every
    five minutes, where a webhook would be both cheaper and faster.
  - `llm-cost-unbounded` (info) — an LLM node with no `maxTokens`.
- `pricing.py` — per-model prices, capability tiers, and a `LAST_VERIFIED` date,
  covering OpenAI, Anthropic, Google, DeepSeek, Moonshot, Zhipu, MiniMax,
  Alibaba, xAI, Mistral and Groq-hosted open weights. Each row records whether
  its price came from the vendor's own page or a third-party tracker, and the
  distinction is surfaced in the output. Reports go stale loudly after 90 days
  rather than continuing to sound confident.
- `RuleHit.detail` — per-finding computed context, rendered by `--format plain`
  and omitted from the one-line formats.

### Changed

- Cost suggestions never claim a cheaper model is good enough for the task. They
  step down at most one capability tier, prefer the same vendor first (no new
  account or credential to add), and route the quality question to an eval
  harness.

### Calibration

Measured against 59 published workflows, one rule at a time:

- `expensive-model-high-frequency` 0%, `polling-trigger-cost` 0% — no false
  positives, but the corpus contains no case that triggers them, so these are
  covered by fixtures rather than production evidence.
- `llm-cost-unbounded` 85% — **failed the documented bar and was downgraded from
  warning to info.** n8n sets no token cap by default, so flagging it as a
  warning describes a preference rather than a defect.
- Price-table coverage across the corpus is 66% of LLM nodes; the rest set no
  model parameter and inherit the node default, which a file cannot reveal. An
  earlier pass measured 28% and looked like a clean result — it was a gap in the
  table, not an absence of expensive models.

## [0.1.1] — 2026-07-30

### Added

- Five new rules, taking the set from 9 to 14:
  - `embedded-secret` (error) — entropy-based detection of credentials assigned
    inside Code nodes or header/query parameters. Complements `hardcoded-secret`,
    which only recognises known vendor key formats and therefore misses internal
    and customer keys.
  - `credential-in-url` (error) — an API key passed in a URL query string, where
    it ends up in logs nobody can clean.
  - `missing-timeout` (warning) — an HTTP Request with no timeout, falling back
    to n8n's 5-minute default.
  - `error-output-swallowed` (warning) — a node continuing on its normal output
    after a failure, so the run reports success while passing empty data on.
    `continueErrorOutput` is correctly treated as the good setting.
  - `default-node-names` (info) — three or more nodes still named `Code2`,
    `HTTP Request1`.
- `shannon_entropy` helper, used to separate real credentials from placeholders
  sitting in credential-shaped fields.
- A documented calibration bar in the README, with measured false-positive rates
  for every new rule against a 59-workflow corpus.

- `--format plain` (and its shorthand `--explain`): a non-technical report that
  leads with a share/do-not-share verdict, explains what each finding actually
  means, and gives the fix as steps to click in the n8n UI rather than edits to
  the JSON. Findings are grouped by rule, so an explanation appears once however
  many nodes tripped it.
- Every rule now carries `plain_title`, `plain_meaning`, and `plain_fix` copy,
  enforced by a test so a new rule cannot ship without them.

## [0.1.0] — 2026-07-24

Initial release.

### Added

- Nine rules across three categories: security (`real-credential-id`,
  `hardcoded-secret`, `hardcoded-resource-id`), reliability (`no-error-trigger`,
  `missing-retry`, `orphan-node`), and hygiene (`pinned-data`,
  `unauthenticated-webhook`, `disabled-node`).
- `n8n-lint` CLI with `text`, `github`, and `json` output formats.
- Per-rule severity configuration via `.n8nlintrc.json` and `--disable`.
- `--strict` mode to fail CI on warnings.
- Composite GitHub Action and a pre-commit hook.
- Zero runtime dependencies — standard library only.
