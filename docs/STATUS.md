# Pragu status

Last updated: 2026-11-20 (GitHub integration fix); before that 2026-11-04, M1 session 5. **M0 approved. M1 in progress:** Pragu Bench covers two fixtures (React Native and Jetpack Compose); agent hardening mostly done; all five planned M1 error rules have landed (`input/missing-label`, `state/not-exposed`, `name/image-missing`, `focus/unreachable`, `text/scaling-truncation`).

## Decisions made

The full register is [docs/decisions.md](decisions.md) (2026-11-03, 45 decisions across product, rules, evaluation, architecture, platforms, releases, GitHub, security, docs and later milestones), with ADR-012 to ADR-016. The list below is the history before it.


- Repo `FlorentLatifi/Pragu`; free options only; Apache-2.0 with DCO; pnpm 12, TypeScript 6.0.3, Node >= 22.18 for TypeScript config loading (ADR-002, ADR-005).
- Capture via Instrumentation + UiAutomation; the agent talks only through adb (ADR-001, ADR-006).
- Label suggestions (M4): local by default, own API key only as an opt-in. No Mac, so iOS waits.
- M1 plan approved (`docs/plans/m1.md`).
- `target/size` is a warning until Pragu can see React Native's `hitSlop` (M4), then returns to error (ADR-007, Florent, 2026-10-28).
- The agent reports every window; rules judge only the app's topmost window, skip covered elements and leave WebView content to web tools (ADR-008).
- Compose is read the way TalkBack reads it: a role on a child is not a control of its own, text size is bounded by the element's height, and `target/size` stays silent where two Compose touch areas meet (ADR-009).
- Protocol 3 captures `labeledBy`. `input/missing-label` reports fields with no label at all. Placeholder-only labels wait for `input/placeholder-label`, which needs typing during a crawl (ADR-010).
- `state/not-exposed` reports controls whose role promises a state they do not expose. Home-made toggles with no role need a tap to see and wait for the crawler (M3).
- `text/scaling-truncation` runs only with `--check-font-scale`, which changes and always restores the device's font scale (Florent chose opt-in, ADR-011). It reports the ellipsis only; boxed text is a known miss.
- Report design: direction B (Signal: Atkinson Hyperlegible, black-on-yellow plates) with A's measurement labels on callouts (Florent, 2026-10-29).
- Commits carry no AI attribution lines (Florent rewrote `main` to remove them).

## Decisions needed (Florent)

Section L of [docs/decisions.md](decisions.md) has each one with a recommendation. The most urgent:

- The `@pragu` npm organisation is reserved (F-1) and private vulnerability reporting is on (F-6), both 2026-11-04.
- First release (F-5): the release keystore and its four secrets are set; `pragu`, `@pragu/core` and `@pragu/report` exist on npm as hand-published `0.0.0` placeholders (npm only trusts a publisher for a package that exists), with `release.yml` and the `release` environment as their trusted publisher (2026-11-04). **0.1.0 is published** (2026-11-04): all three packages on npm with provenance, a GitHub Release with the signed agent APK, SHA-256 sums and a CycloneDX SBOM, and the `v0` tag for the action. The first two runs failed at signing ("keystore password was incorrect"; the keystore was remade with a generated ASCII password and the secrets set with `--body`, not a pipe). Left for Florent: `npm deprecate` the `0.0.0` placeholders.
- Merge the three green Dependabot PRs once each release is a week old (F-10).

## Done

### M0 (approved)

Walking skeleton on the emulator, CI, docs (PRD, technical design, ADR-001 to 006, threat model, test strategy), design directions. Details in git history.

### M1 so far

- **Pragu Bench v1** (`bench/`): deep-linked fixture screens with labelled barriers and correct twins; real recordings committed; precision, recall, F1 and MCC per rule; CI re-scores every rule on every PR without an emulator and fails when results differ from `bench/results.json`.
- **Agent hardening:** idle timeout (5 minutes); every window captured (ADR-008), with dialogs, the keyboard and WebViews verified on the emulator; `labeledBy` captured (protocol 3).
- **`target/size` demoted to warning** (ADR-007).
- **Jetpack Compose fixture** (`fixtures/android-compose`, ADR-009): its first scan gave 12 issues where 5 were real. Three general fixes followed:
  - role children are no longer controls;
  - unknown text size is bounded by the element's height;
  - meeting touch areas are left alone.
  Held presses on the emulator settled the labels. The 20 dp icons Compose enlarges are twins, while touching 16 dp stars are real barriers that Pragu misses. The bench publishes them as a known blind spot. CI builds the fixture.
- **Report:** every finding shows the React Native, Compose and Android Views fix (it showed only React Native's before).
- **`input/missing-label`** (ADR-010): flags text fields with no label and names the visible text that should be connected. Seeds and twins in both fixtures, including an `aria-labelledby` twin that proves the `labeledBy` capture.
- **`state/not-exposed`**: flags a checkbox, switch or radio button that never says whether it is checked or on (a role with no state). Seeds and twins on the rn-shop cart and Compose checkout. The two home-made checkboxes with no role stay published as misses.
- **`name/image-missing`**: flags images TalkBack stops on but can only call "Image". Images it skips are left alone, since telling decoration from content would be a guess. Seed and twins (named, decorative) on the rn-shop product screen.
- **`focus/unreachable`**: flags controls that work by touch but are hidden from assistive technology, unless a row around them is one accessible control. Compose's `hideFromAccessibility()` looks like off-screen content and stays a published miss.
- **`text/scaling-truncation`** (ADR-011): `--check-font-scale` captures each screen again at 200% text and restores the setting (tested with 1.15 on the device). Protocol 4 reports characters an ellipsis hides. New `summary` screens in both fixtures; the bench records every screen at both sizes, and the recorder rejects blank screenshots.
- **Report v1** in the Signal direction (DESIGN.md, ADR-003 amended): Atkinson Hyperlegible embedded, black-on-yellow signs carrying each marker's number and measurement, laid out so they never overlap, contrast-tested tokens in both themes. Reviewed in the browser in light and dark, at phone and desktop widths, and with the keyboard.
- **Config, schema, doctor, baselines** (rest of work packages 7 and 8):
  - `pragu.config.ts` with `defineConfig()` and `pragu init`: rule off/severity, ignores with a required reason (counted in reports), defaults that flags override; loaded with Node's own type stripping (Node 22.18+).
  - `pragu-result.schema.json` (JSON Schema 2020-12, strict), validated in tests against every bench result; result schema 0.9.0 (0.9.0 added the fixed issues to the baseline summary).
  - `pragu doctor`: Node, adb, device and API level, agent, config, each with an exact fix.
  - Baselines: `pragu baseline create|update` and `--baseline`, so only new issues fail; fingerprint v1 with fast-check property tests (ADR-004).
  - SARIF: brief and test checklist ready for Florent's owner task (`docs/plans/owner-task-sarif.md`).
- **CI on a real emulator** (work package 9): every push and PR records all bench screens live on a fresh API 36 emulator (`.github/workflows/e2e.yml`), and the bench must reproduce the published results exactly. This is the end-to-end test of the agent and capturer. Green on the first run. Budgets set from measurements: 20 s per scan (slowest measured 7.6 s), 300 KB per one-screen report; CLI cold start about 150 ms (docs/testing/strategy.md). Its first runs found two real problems, both fixed: an agent signed on another machine could not be updated in place (the CLI now reinstalls it; never the user's app), and a stopped agent showed as "unexpected error" (now a Pragu error with next steps; the recorder retries once visibly and CI keeps the device log).
- **`name/duplicate`** (warning): several controls with the same name, like rows whose delete buttons are all "Remove". No false alarms on the eight existing screens; seeds and twins in Compose settings. The other M1 warning rules are Florent's owner tasks (briefs ready); `focus/order`, `name/role-in-label` and `structure/no-headings` moved to M2 per the plan.
- **Screen-reader transcript** (work package 5): each report screen shows what TalkBack would say swiping through it, in order ("Gift wrap this order, Checkbox" where the state is missing; "Unlabelled" where a control is silent), labelled as an approximation, with finding numbers on the lines they affect. Checked against the fixtures by reading. A comparison with real TalkBack 16 on the emulator (2026-10-29) did not get past the first stop: TalkBack's focus outline can be found in screenshots and matched to the recorded element, but neither `adb shell input` swipes (60–450 ms), chained motion events nor Alt+Right moved its focus, and TalkBack logs no speech. Order and wording are therefore still unverified; TalkBack was turned off and the original settings restored.
- **Report views** (rest of work package 6, ADR-003 second amendment):
  - a rule index, worst and most frequent first, linking to the numbered cards;
  - filters by severity and, with a baseline, "New only". Filtered cards and outlines hide and their signs turn grey and dashed; without scripts everything shows;
  - a baseline diff: "New" and "In baseline" tags, and a "Fixed since the baseline" list (result schema 0.9.0).
  - `pnpm report:a11y` runs axe-core (WCAG 2.2 A/AA) in Chrome on real reports in CI: 20 runs over light and dark, phone and desktop, filtered and not. Its first run found three real problems in the report; the numbered signs are now the links and the outlines only drawings.
  - New dev dependencies: `axe-core` 4.14.0 and `playwright-core` 1.64.1 (uses the browser on the runner; full Playwright would download one each run).
- Checks: 267 TypeScript tests (plus 18 owner-task todos), 26 JVM tests, lint, typecheck, bench gate, report axe check.

### M2 so far

- **Decision register** (`docs/decisions.md`) and ADR-012 to ADR-016; M2 plan and D-16 approved by Florent (2026-11-03).
- **Release hardening** (finding A-03 of the 2026-11-20 project audit; Florent chose to land it before 0.1.1), on branch `ci/release-order`:
  - `release.yml` publishes `@pragu/core`, then `@pragu/report`, then `pragu`. 0.1.0 published `pragu` first, which a failed later publish would have left pointing at versions npm did not have.
  - Before publishing, it installs the exact tarballs, signed agent included, into an empty folder: `check-package-install.mjs --tarballs <dir> --require-agent`.
  - Only version tags start it, so moving `v0` no longer fails a release run.
  - The GitHub Release notes are this version's changelog section only.
  - A manual run is a dry run: no secrets, the agent signed with the debug key, nothing published.
  - Checked locally: the new mode passes on release-like tarballs, and fails on a missing agent, a wrong checksum and a folder without tarballs; the notes extraction was run on the real changelog. Not run on GitHub yet: after merging, run the dry run on `main`, then tag 0.1.1.
- **Several screens per scan** (work package 1, first part; D-02): `screens: [{ name, deepLink?, waitFor? }]` in `pragu.config.ts`. One scan opens each screen on a fresh start, in one agent session, and waits for the `waitFor` element so a splash screen is never checked under the screen's name. `--screen <name>` picks one. With `--check-font-scale` the scale changes once and every screen is opened again at 200%. Captures and a `capture/screens.json` stay next to the report, so `--from-capture` re-runs the whole scan without a device.
  - On the emulator (2026-11-03), all five rn-shop screens in one scan took 42 s on an emulator still settling after boot (load average 8) and found the 18 issues the bench finds on those screens; with the 200% pass, 93 s and 19 issues, the 19th the seeded truncation; the font scale was back at 1.0 afterwards. A bad deep link and a missing `waitFor` element each stop the scan with a fix.
  - The five-screen report is 777 KB, about 155 KB per screen: screenshot downscaling (D-20, work package 2) is next.
- **The rest of work package 1:** `pragu rules [--explain <id>]` (from rule metadata); `pragu report <pragu-result.json>` (re-renders from a result and its kept screenshots; refuses another schema version and says how to re-analyse); `--verbose` (each adb command and agent request with its duration, checked on the emulator); the report lists the screens with their counts when a scan has several, and counts issues per WCAG principle. The axe check now includes a three-screen report (24 runs, passing).
- Checks: 283 TypeScript tests (plus 18 owner-task todos), lint, typecheck, bench, report axe check.
- **Work package 2 (honest edges):**
  - Screenshots are embedded at 720 px without alpha (D-20): the five-screen report went from 777 KB to 618 KB, so 20 screens come to about 2.3 MB. pngjs compresses worse than Android, which is why the gain is smaller than the pixel count suggests.
  - A scan warns when the report folder is inside OneDrive, Dropbox, iCloud Drive or Google Drive (D-34).
  - The report says when a screen scrolls and only its visible part was checked (D-04; `PamNode.scrollable`, result schema 0.10.0). Checked on the emulator's Settings app.
  - `FLAG_SECURE` screens (D-03): Android 16 paints a secure window black instead of refusing the screenshot. When every visible text sits on pure black, Pragu checks the screen by its tree alone, skips contrast and says why; the agent (0.0.5) also sends the tree alone if a device does refuse. Checked on the emulator with the Compose fixture's new `composeshop://secure`: 4 issues, no contrast check, the note in the report.
  - `--redact` (D-33, the wider scope Florent approved): covered screenshots in `screenshots/`, `[redacted]` for the app's text in the result and report, no `capture/`, `redacted: true` in the result (schema 0.11.0). On the emulator, five rn-shop screens: none of the app texts checked ("Hand-thrown", "Free shipping", "Ceramic", "Prishtina") is left in the JSON or the HTML, and the report is 337 KB. Those screens had no dialog, no quotes in app text and configured names, so the check missed three leaks; fixed on 2026-11-20 (below).
  - **`--redact` leaks fixed (2026-11-20, from the project audit):** text behind a card-sized dialog stayed readable in the screenshot (nodes marked not visible were skipped), app text with a double quote broke the quote pass (`"[redacted]"Gold"[redacted]"`), and a screen named after its window title kept that title. Now every text and hint in every app window is covered, visible or not; each app string the result holds (names, texts, hints, window titles) is replaced where it occurs, longest first, before the quote pass; a screen named after its window title becomes `Screen N`, also in the baseline's fixed issues; Pragu's own role words stay in either case ("Button", "button"). `pragu baseline create|update` refuses a redacted result, since a baseline needs real screen names and messages. Fingerprints are unchanged. Checked with `scan --from-capture bench/recordings/rn-shop/cart.json --redact`: none of the cart's 21 app strings is left in the JSON or the HTML. Still redacted: the state words `state/not-exposed` quotes ("checked", "on").
- Checks: 296 TypeScript tests (plus 18 owner-task todos), 26 JVM tests, lint, typecheck, bench, report axe check (24 runs). After work packages 6, 7 and 4: 303 TypeScript tests (plus 28 owner-task todos).
- **Launch readiness (2026-11-04):** a README for each npm package; `pnpm package:check` installs the packed tarballs with npm into an empty folder and runs them (in CI on Linux, Windows and macOS); the threat model reviewed for the GitHub Action and release pipeline (D-38), with a test that app text cannot inject Markdown or HTML into the pull-request comment; a real report screenshot in the README; `docs/launch/checklist.md` ticked where there is evidence. **What is left before v0.1 needs Florent:** accounts and secrets (npm organisation, trusted publishing, keystore, Pages, private vulnerability reporting, code-of-conduct contact), blind labelling of the real bench (20 screens, D-16), the TalkBack check on a phone (D-14), the trademark search, design partners and the launch posts.
- **The owner tasks, built by Claude at Florent's request (2026-11-03; walkthrough: `docs/plans/owner-tasks-walkthrough.md`):**
  - Wilson 95% intervals on every precision and recall in the bench, widened outward.
  - The Pragu score (ADR-012, result schema 0.12.0) in the CLI, report and pull-request comment, with property tests and the ADR's worked example.
  - SARIF 2.1.0 (`--format sarif`), validated against the official schema, each result located on the line of the project's code that names its testID (all five rn-shop cart barriers land in `CartScreen.tsx`).
  - `name/generic`, `contrast/non-text` and `target/platform-size`, each 0 false positives on the bench; a Compose 40 dp Box first labelled a barrier turned out not to be one (Compose enlarges and reports a 48 dp touch area) and is now a twin.
- Zero budget (Florent, 2026-11-03): no paid domain, no Mac; only free tools and services.
- **Work package 9 (launch), everything that needs no account:** `CODE_OF_CONDUCT.md` (adopts the Contributor Covenant 2.1 by reference; its contact waits for Florent), `GOVERNANCE.md` (D-41), issue templates (false alarm, bug), a pull-request template, a DCO check for outside pull requests (`dco.yml`), the first-release changeset (0.1.0), a comparison page on the docs site with sources checked on 2026-11-03 (ATF, Apple's audit, BrowserStack, Deque, Accessibility Insights for Android), the launch checklist (`docs/launch/checklist.md`) and post drafts for Show HN, r/reactnative and Expo (`docs/launch/posts.md`), not posted.
- **Work package 8 (docs site), first version:** `apps/docs` with Astro Starlight (D-39) in the Signal tokens and the report's Atkinson Hyperlegible fonts: home, getting started, React Native and Expo, pull requests on GitHub, what checks miss, baselines, how Pragu is measured, Accessibility 101, CLI and config reference, FAQ, and one page per rule generated from rule metadata at build time (never committed, so it cannot drift). `pnpm docs:a11y` runs axe on 6 pages in light and dark at phone and desktop width: its first run found code blocks that scrolled sideways without keyboard access, so code now wraps; 24 runs pass. `docs.yml` builds and checks it on every change and deploys to GitHub Pages once Florent turns Pages on (source: GitHub Actions) and sets the repository variable `DOCS_DEPLOY` to `true`. Not yet: the honest comparison page (needs competitors re-checked with sources, work package 9) and the README GIF.
- **Work package 5 (rules), part one:** `name/role-in-label` (info, best practice) and `structure/no-headings` (info, low confidence), each with unit tests and a barrier and twin on the Compose fixture's new `composeshop://help` screen; both 1 TP and no false positive on the 9 bench screens, and nothing else on the bench changed. `focus/order` still waits for the transcript check on a phone (D-14).
- **Work package 4 (real-app bench), the tooling; the labelling is Florent's:**
  - `bench/real/PROTOCOL.md`: choosing apps, recording, blind labelling for every rule, a second labeller on 20% with Cohen's kappa, and when the test half may be scored.
  - `bench/real/<app>/expected.json` with labels keyed by node id (real apps rarely have ids), licence, source and `dev`/`test` split; `evaluate --real dev|test` scores one half.
  - `record-real --app --package --screen [--large-text]` captures the screen on show and writes a labelling page that shows the tree and the screenshot but none of Pragu's findings; clicking marks an element as barrier or correct for the chosen rule and builds the JSON. Checked on the emulator's Settings app (recording then deleted).
  - No app is labelled yet: choosing the apps and each APK download need Florent.
- **Work package 7 (GitHub integration):**
  - `pragu comment <result> [--base <main result>] [--report-url <url>]`: the pull-request comment in Markdown, golden-tested. It lists only new barriers (not in the main branch's latest scan, or, without one, not in the baseline), each with the screen, element, what the screen reader says, and folded fixes; at most 10, then a count.
  - `action.yml` at the repository root, a composite action with no bundled JavaScript: finds the newest completed push run of the default branch that kept a `pragu-report` artifact, whatever its conclusion, with `gh`; runs the Pragu version it was released with unless the `pragu` input says otherwise; writes the comment to the job summary, keeps one comment per pull request up to date (same-repository pull requests only; forks get the summary), uploads the report (7 days), and uploads SARIF when present.
  - `pragu init --github` writes a starter workflow: emulator, a scan pinned to the CLI's version (`--fail-on never` on pushes; `--redact` and SARIF on public repositories), then the action.
  - CI runs the action on a recorded screen on every push: on 2026-11-03 it wrote the summary and uploaded a 79 KB redacted report. The pull-request path was checked on a test pull request (FlorentLatifi/Pragu#7, closed): the action found the main branch's latest report, listed the 8 barriers the branch added (the product screen instead of the cart), and a second push updated the same comment. With every fix folded in per issue, a long list makes a long comment; worth shortening once real pull requests show how it reads. `@v0` points at v0.1.0 since 2026-11-04.
- **Main-branch comparison fixed (2026-11-20, from the project audit):** the action looked for the main branch's last *successful* run, but the starter workflow failed every push to an app with error-level barriers, so pull requests listed every existing barrier as new. Now the action takes the newest completed run that kept the report artifact (ADR-014: a scan that found barriers is still a completed scan), and the starter scans pushes with `--fail-on never`. Also: the action and the starter run a pinned Pragu instead of npm's latest; the starter writes SARIF on public repositories only (it requested `security-events: write` but never wrote SARIF); SARIF results with no source line point at a committed file instead of report output. Tests in `packages/cli/test/github-integration.test.ts`. **Not checked on GitHub yet:** the manual test repository run (main with one error, a pull request adding one barrier, a comment listing exactly that one). Threat-model rows wait for the docs-drift task (A-19).
- **Work package 6 (distribution), everything that needs no account of Florent's:**
  - The agent ships inside the `pragu` package with its SHA-256 (`scripts/bundle-agent.mjs`); the CLI refuses a bundled APK that does not match, and installs the agent only when the device's copy differs (compared by SHA-256 on the device). On the emulator: a repeat scan runs two checks of about 150 ms instead of a 1.1 s install; a changed APK is refused. A packed `pragu` tarball is 700 KB with the agent.
  - Agent compile and target SDK 37; lint's SDK warning is gone.
  - CI: unit tests, build and bench on Windows and macOS; CodeQL and OpenSSF Scorecard (`security.yml`); a weekly emulator run on API 30 that must keep the 0.90 bar (`bench evaluate --bar-only`). The first API 30 run (2026-11-03, started by hand) found no false alarm in any error rule (every one at precision 1.00 where it reported), but `text/scaling-truncation` found none of its 4 seeded cut-off texts on Android 11: it was verified on Android 16 only. The weekly check now fails only on false alarms and warns about rules that go silent.
  - Release pipeline (`release.yml`, on a version tag): every check, the agent signed with the release key from secrets, bundled, packed, published with npm trusted publishing and provenance, and a GitHub Release with the APK, `SHA256SUMS` and a CycloneDX SBOM. Changesets keeps the three packages on one version. **Not run yet:** it needs the keystore secrets and the npm setup (F-1, F-5). Signing with a release key could not be tried locally: a hook blocks any command touching a keystore file, so the first release run is its first test.


## Bench results (9 screens: rn-shop, android-compose)

| Rule | Severity | TP | FP | FN | TN | Precision | Recall |
|---|---|---|---|---|---|---|---|
| `name/interactive-missing` | error | 8 | 0 | 0 | 17 | 1.00 | 1.00 |
| `name/image-missing` | error | 1 | 0 | 0 | 2 | 1.00 | 1.00 |
| `input/missing-label` | error | 2 | 0 | 0 | 4 | 1.00 | 1.00 |
| `state/not-exposed` | error | 2 | 0 | 2 | 5 | 1.00 | 0.50 |
| `focus/unreachable` | error | 1 | 0 | 1 | 3 | 1.00 | 0.50 |
| `contrast/text` | error | 6 | 0 | 0 | 11 | 1.00 | 1.00 |
| `text/scaling-truncation` | error | 2 | 0 | 2 | 6 | 1.00 | 0.50 |
| `target/size` | warning | 3 | 1 | 3 | 11 | 0.75 | 0.50 |
| `name/duplicate` | warning | 2 | 0 | 0 | 2 | 1.00 | 1.00 |
| `name/generic` | warning | 1 | 0 | 0 | 1 | 1.00 | 1.00 |
| `contrast/non-text` | warning | 1 | 0 | 0 | 1 | 1.00 | 1.00 |
| `target/platform-size` | info | 2 | 0 | 0 | 3 | 1.00 | 1.00 |
| `name/role-in-label` | info | 1 | 0 | 0 | 1 | 1.00 | 1.00 |
| `structure/no-headings` | info | 1 | 0 | 0 | 3 | 1.00 | 1.00 |

All error rules meet the 0.90 bar. Known misses stay published: home-made checkboxes with no role (`state/not-exposed`), Compose `hideFromAccessibility()` (`focus/unreachable`), text cut by fixed-height boxes (`text/scaling-truncation`), React Native `hitSlop` and crowded Compose targets (`target/size`). Small sample: early signals, not final quality figures. Full page: `docs/bench/results.md`.

## Next

1. **Florent:** the decisions in section L of `docs/decisions.md`; the M1 walkthrough and its three questions (`docs/plans/m1-walkthrough.md`).
2. **Florent:** check the transcript on a phone with TalkBack's "Display speech output" (D-14): rn-shop cart and Compose checkout, every spoken line written down.
3. **Florent:** read `docs/plans/owner-tasks-walkthrough.md` (the owner tasks, built by Claude) and answer its questions; SARIF writer (`docs/plans/owner-task-sarif.md`); `target/size` platform tier, `name/generic`, `contrast/non-text` (`docs/plans/owner-tasks-rules.md`).
4. **Claude** (the M2 plan was approved on 2026-11-03), in its order, without touching the owner tasks' files: the launch checklist's items that need no account (package READMEs, the README GIF, a clean-machine quickstart run once `pragu` is on npm); `focus/order` once D-14 is done.

## Notes and risks

- `main` was rewritten on GitHub on 2026-10-28 (same content, new hashes). A clone made before then has no merge base: replay local work with `git rebase --onto origin/main <old tip>`, never force-push.
- Once, on CI, the agent stopped mid-capture on the first React Native screen and has not recurred; if it does, the e2e artifact now holds the device log.
- The local emulator's host-GPU driver crashes app render threads at random ("app died", black screenshots); it is not Pragu. Start it with `-gpu swiftshader_indirect`, as CI does.
- The emulator died once while idle Gradle and Kotlin daemons held about 4 GB. Stop them after fixture builds. After a forced restart its graphics failed (black screenshots, apps dying in their render threads); a cold boot (`-no-snapshot-load`) fixed it, and it needs a few minutes before it is responsive.
- Disk: about 15 GB free on `C:`.
- Agent lint warnings to clear: compile and target SDK 37 available; `dataExtractionRules`; app icon.
- Dependabot PR #1 (TypeScript 7, `@types/node` 26) is ruled out by ADR-002; Florent can close it.
- For SECURITY.md to work, Florent enables private vulnerability reporting in the repo settings.
- The home network drops DNS lookups under load; build scripts cache lookups per JVM.
- The Android CLI collects metrics by default: always `--no-metrics`.
- Local toolchain: JDK 17 in `C:\dev\tools\jdk-17` (fixture builds); Android SDK in `%LOCALAPPDATA%\Android\Sdk`; emulator `medium_phone`.
