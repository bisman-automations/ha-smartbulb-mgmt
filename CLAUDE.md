# Smart Bulb Management: notes for Claude and other coding agents

Home Assistant custom integration (`smartbulb_mgmt`), installed through the
Marketplace or HACS. It links a switch or dimmer running in Smart Bulb Mode to
the smart bulbs it powers: pressing the switch drives the bulbs, and bulbs
changed elsewhere (for example by Holiday Lighting) move the switch to match
without bouncing back. Read this before changing anything.

## Layout

- `custom_components/smartbulb_mgmt/`: the integration.
  - `__init__.py`: setup and unload. The entry's `runtime_data` is the
    `SmartBulbSync` for that switch.
  - `sync.py`: `SmartBulbSync`, the switch-to-bulbs and bulbs-to-switch sync,
    and the repairs for a deleted or renamed switch or bulb.
  - `config_flow.py`: setup, reconfigure (change the switch) and options.
  - `diagnostics.py`: the diagnostics download.
  - `const.py`: config keys and defaults.
- `tests/`: pytest.
- `README.md` is user documentation; `CHANGELOG.md` is the release history.

## Checks

The shared checks below. There are no extra core requirements, mypy or Node
tests.

## Conventions

- **No bounce.** Every service call the integration makes (lights, the switch,
  the holiday control entity) goes through `SmartBulbSync._call` with a fresh
  context from `_new_context()`, which is remembered in `own_context_ids`.
  State changes whose context (or parent) is one of ours are ignored by both
  handlers. `SYNC_COOLDOWN_SECONDS` is only a backstop for devices that report
  without the context.
- **Only real changes count.** A switch change from or to `unavailable` or
  `unknown`, or a switch that first appears, is not a press and is ignored.
- **Calls run in the background** (`entry.async_create_background_task`,
  `blocking=True`) so failures are logged as warnings and the tasks are
  cancelled on unload. Tests wait for them with
  `hass.async_block_till_done(wait_background_tasks=True)`.
- **Holiday lighting:** when the holiday entity is `On` and override is off,
  pressing On only turns on bulbs that are off and leaves colors alone.
- **Unique ID** is the switch entity ID. Reconfigure updates it with the
  switch; the entry title follows only if it was still the switch's name.
- **Renames are followed** (0.2.0): a new entity ID for the switch, a bulb or
  a holiday entity (`followed_entities`) is written into the entry's data and
  options where the old one was (and the unique ID, for the switch), then the
  entry reloads (`_async_follow_rename`).
- **Repairs** (`switch_missing`, `bulbs_missing`) are checked once Home
  Assistant has started and on entity registry changes, and removed with the
  entry. They aren't fixable flows: the text points to Reconfigure / Configure.
- **Bulbs to switch** only looks at on/off changes: a bulb that stays on while
  its color or brightness changes is skipped before any other work.

## Open decisions

- None.

<!-- BEGIN bisman-automations shared rules -->
<!-- This block is the same in every bisman-automations repo. Edit it in
     bisman-automations/.github (templates/CLAUDE.shared.md) and copy it to
     every repo; the Validate workflow's "standards" job checks it matches. -->

## Shared rules (every bisman-automations repo)

### Releases

- The version lives in `custom_components/<domain>/manifest.json`. Anything
  else that repeats it is called out in the repo-specific notes below and is
  bumped in the same commit.
- Versions follow [Semantic Versioning](https://semver.org): patch for fixes,
  translations, docs and CI; minor for new features, options or entities;
  major when something users rely on is removed or renamed (entities,
  services, events, options) or setup has to be redone.
- Check what is released before choosing a version:
  `git ls-remote --tags origin | awk -F/ '{print $3}' | sort -V | tail -1`
  (`sort -V`: plain sorting puts `v1.10.0` before `v1.9.0`). Never add
  changes to a released version. If the manifest version has no tag yet,
  add to its CHANGELOG section instead of bumping again.
- Every push to `main` ships as a release. In that same commit, named
  `Release X.Y.Z`, bump the manifest version and write the notes directly
  under a new `## [X.Y.Z] - YYYY-MM-DD` heading in `CHANGELOG.md` (Keep a
  Changelog: Added, Changed, Deprecated, Removed, Fixed, Security), with
  that version's compare link at the bottom. There is no `## [Unreleased]`
  section and no `[Unreleased]:` compare link. New work is not collected
  under a holding heading and moved later; the release commit is where the
  heading and the entries are written. The standards check fails if a
  `## [Unreleased]` heading is present.
- Ask Donavan before every push. Push fast-forward only: never force-push,
  rebase or amend anything already pushed, or rewrite history in any other
  way. Rewriting history orphans the release tags (it broke drafting in
  ha-button-actions).
- Pushing to `main` runs **Draft release**, which creates or refreshes a
  draft `vX.Y.Z` with that version's CHANGELOG section as the notes, the
  commits since the last release and `<domain>.zip`. **Donavan publishes
  the draft himself**, and publishing creates the tag. Never create or push
  tags, publish releases, or edit published releases.
- Publishing runs **Release check**: the tag must match the manifest version
  and the CHANGELOG, and be on `main`. If it fails, fix it with a new patch
  release, not by moving the tag.

### Commits

- Author commits as `Donavan Becker <donavan.becker@icloud.com>` (set
  `git config user.name` / `user.email` in the clone). HACS's
  default-repository check needs the submitter to have a fair share of the
  commits. Credit an AI assistant with a `Co-Authored-By:` trailer if you
  like, never as the author.
- Subject lines are plain, imperative and say what changed for the user
  ("Show Pico remotes as unavailable when Lutron isn't running"). No
  `fix:`/`feat:` prefixes. Release commits are "Release X.Y.Z".
- Commit and push only when asked.

### CI (shared workflows)

- `.github/workflows/` holds four thin callers of the reusable workflows in
  [bisman-automations/.github](https://github.com/bisman-automations/.github):
  `test.yml` (lint, frontend, pytest on the oldest supported and the newest
  Home Assistant, plus the upcoming one as information only), `validate.yml`
  (hassfest, HACS, standards), `draft-release.yml` and `release-check.yml`.
  Don't add jobs to the callers. Use the shared workflow's inputs, or change
  the shared workflow so every repo gets the improvement.
- `requirements_test.txt` leaves `pytest-homeassistant-custom-component`
  unpinned (newest Home Assistant) and pins ruff (and mypy where used).
  `requirements_test_min.txt` pins the harness release for the minimum in
  `hacs.json`: the newest harness release of that month. CI fails if they
  drift apart.
- Raising the minimum Home Assistant means changing, together: `hacs.json`,
  `requirements_test_min.txt`, `python-min` in `test.yml` (3.13 up to
  2026.2, 3.14 from 2026.3), the README's Home Assistant badge, and a
  CHANGELOG entry.
- Home Assistant 2026.3 and newer need Python 3.14 (3.14.2+).
- The published hassfest rejects `categories` in `manifest.json` and Pillow
  in `requirements`. Leave both out.
- Dependabot (`.github/dependabot.yml`) proposes action and pinned-tool
  updates weekly. It ignores the test harness on purpose.
- Test and Validate also run every Thursday, the day after Home Assistant's
  betas come out. The **next** test job (newest pre-release harness) is
  information only: when it fails, fix the cause before that release ships.

### Before saying work is done

Run from the repo root, in a Python 3.14 venv with `requirements_test.txt`
installed:

```
ruff check .
ruff format --check .
pytest
```

Also run `node --test tests/*.mjs` when the repo has Node tests, mypy when
the repo-specific notes list it, and the tests in a second venv with
`requirements_test_min.txt` when a change could behave differently on the
oldest supported Home Assistant. The standards check (also in CI) is
`python <path to bisman-automations/.github>/scripts/check_repo.py .`.

### Code and docs

- Support every Home Assistant from the `hacs.json` minimum to the newest
  release. Check for deprecations in the newest release and the beta.
- Keep entity IDs, unique IDs, service names and event names stable. When
  one has to change, migrate it and say so under Changed in the CHANGELOG.
- `strings.json` and `translations/en.json` hold the same keys. Home
  Assistant reads only `translations/`, so change both in the same commit.
- Never put personal details in the repo (README, CHANGELOG, code, tests,
  screenshots): no names, addresses, account or device identifiers, or real
  entity IDs. Use placeholders such as `light.living_room`.
- `README.md` is user documentation with the standard header (badges, HACS
  and "add integration" My buttons) and sections Installation, Setup, ...,
  Troubleshooting, Development, License. Use plain language and show names,
  not entity IDs, wherever the UI does.
<!-- END bisman-automations shared rules -->
