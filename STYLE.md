# Python Style Guide

The reference for how MinchinWeb's Python projects are set up. New projects
start from `templates/`; existing projects are audited against this file.

Rules are numbered (e.g. **T1**) so an audit can cite them. "Library" means a
package published to PyPI; "app" means something deployed, not published
(e.g. Django sites); "tooling" means a repo of scripts, plugins or
configuration that is never built or published as a package (see section 8);
"Home Assistant integration" means a custom integration installed through
HACS (see section 9). Rules apply to libraries and apps unless a section says
otherwise.

## 1. Tooling at a glance

| Concern                    | Standard                                                    | Replaces                             |
| -------------------------- | ----------------------------------------------------------- | ------------------------------------ |
| Formatter                  | black                                                       | `ruff format`                        |
| Import sorting             | isort (profile `black`)                                     | `ruff check` rule `I`                |
| Linting                    | `ruff check`, a short list of rules (F3)                    | flake8, ruff's wider rule sets       |
| Dependencies / venv / lock | `uv` (`uv.lock`)                                            | pip-tools, `.requirements/*.in/.txt` |
| Build backend              | setuptools (>= 77)                                          | `setup.py`, `setup.cfg`              |
| Tests                      | pytest (Django `TestCase` for Django apps)                  |                                      |
| Task runner                | invoke (`tasks.py`), shared tasks from `minchin.tasks`      |                                      |
| Release                    | `minchin.releaser` via invoke                               |                                      |
| CI                         | GitHub Actions `format-check.yaml` with `setup-uv`          |                                      |
| Pre-commit                 | not used                                                    |                                      |

## 2. Formatting and linting (black, isort, ruff)

black and isort do the formatting and import sorting: they are settled and
change little between releases. ruff checks only a few rules (F3), because it
changes often and its rule sets go well past uncontroversial formatting.

- **F1** black formats, isort sorts imports, and ruff checks the rules in F3
  and nothing else. No `ruff format`, no ruff `I` rules other than `I002`, no
  `[tool.ruff.format]` table, and no `[tool.flake8]` or flake8 in dependencies.
  `minchin.releaser` also runs isort before a release, from the same
  `[tool.isort]` table. Current black and isort releases need a newer Python
  than many projects support, so where `requires-python` is older than
  3.11, their `dev` entries carry a `python_version >= '3.11'` marker:
  formatting and linting run on the newest Python only, and every project
  gets one black version (and so one style).
- **F2** Line length **88**, set in `[tool.black]` and `[tool.isort]`.
- **F3** `[tool.ruff.lint] select` (not `extend-select`, so ruff's default
  rules are off) is exactly this list, copied from `templates/pyproject.toml`:
  - `CPY001`, the copyright notice (C7); `I002`, the `__future__` import (C1);
    `PTH`, `pathlib` (C3).
  - `F`, pyflakes: undefined names, unused imports, star imports. A port of a
    long-settled tool, so it rarely changes.
  - `DJ`, flake8-django. It only matches Django code (model and form
    subclasses, `render(..., locals())`), so it is harmless in other projects.
  - `N818`, exception names end in `Error`. A deliberate exception gets a
    `noqa` with its reason.
  - These bugbear rules, each a near-certain bug: `B002 B003 B006 B008 B012
    B014 B015 B016 B017 B018 B019 B020 B021 B023 B025 B029 B030 B031 B032 B033
    B035 B039 B904`. Not the rest of `B`: those are opinions (`B007`, `B009`,
    `B028`, ...) or push a change onto every call (`B905`, `B911`, `B912`
    want `strict=`).

  Whole sets (`F`, `DJ`, `PTH`) are named only where ruff seldom adds a rule;
  otherwise rules are listed by code, so a ruff upgrade doesn't switch on new
  ones. Add a rule only if it is stable and uncontroversial, with a comment
  saying what it is.
- **F4** isort uses `profile = "black"` (so the two agree) and keeps the
  historic style: `force_sort_within_sections = true` (so `import x` and
  `from x import y` sort together by module name),
  `known_first_party = ["minchin", ...]`. The Django and Pelican sections are
  standard boilerplate in every `pyproject.toml` (even when unused), via
  `known_django`, `known_pelican` and `sections`, so they never need
  reviewing. Order: future, standard-library, django, pelican, third-party,
  first-party, local-folder.
- **F5** black runs with its defaults beyond F2 and F6: it takes its target
  versions from `requires-python`, and keeps each file's line endings, so
  Windows (CRLF working tree) and the Linux CI runner don't fight.
- **F6** Generated code (migrations, submodules, `_build`) is excluded from
  all three tools, including when a path is given explicitly, so a repo-wide
  fix is safe: black `force-exclude`, isort `extend_skip_glob` with
  `filter_files = true` (and `skip_gitignore = true`, as black and ruff skip
  git-ignored files by default), ruff `force-exclude = true` with
  `extend-exclude`.
- **F7** Per-file ignores are listed with a reason in a comment. Prefer a
  per-file ignore over a global one.
- **F8** Before finishing a change: `uv run invoke format`, then
  `uv run invoke check`.
- **F9** `pyproject.toml` itself is linted and formatted: `validate-pyproject`
  checks it against the packaging schemas, and `taplo format` lays it out
  (2-space indent, comments kept). Do not use `pyproject-fmt`: it reorders
  classifiers, breaks the commented menu (P5) and rewrites `name`.

## 3. Dependencies (uv)

- **D1** Direct requirements go in `[project.dependencies]` as static
  strings with a minimum version (`"requests >= 2.32.4"`). A comment gives the
  reason when the minimum is for security or compatibility.
- **D2** No `dynamic = ["dependencies"]` and no `.requirements/` folder. The
  layering is:
  - *direct, runtime* -> `[project.dependencies]`
  - *direct, optional for users* -> `[project.optional-dependencies]` (extras)
  - *direct, development only* -> `[dependency-groups]` (`dev`, `docs`,
    `release`; PEP 735), composed with `{include-group = "..."}`
  - *indirect (transitive)* -> never written by hand; pinned by `uv.lock`
- **D3** `uv.lock` is committed for libraries and apps.
- **D4** Apps pin the interpreter in `.python-version`. Libraries do not.
- **D5** `invoke update` and `invoke upgrade` (from `minchin.tasks`) mirror `apt`:
  - `update`: `uv lock --upgrade`, re-resolve the lock to the newest allowed
    versions. Nothing installed yet.
  - `upgrade`: `uv sync`, install what the lock says into `.venv`.
- **D6** Local sibling checkouts are tried through `[tool.uv.sources]` (a
  commented-out line is fine), never by editing `dependencies`.

## 4. `pyproject.toml`

Start from `templates/pyproject.toml`. Order: `build-system`, `project`,
`project.optional-dependencies`, `project.urls`, `dependency-groups`,
`tool.setuptools.*`, other tools alphabetically (`black`, `isort`, `pytest`,
then `ruff`).

- **P1** `pyproject.toml` is the only packaging file. No `setup.py`,
  `setup.cfg` or `MANIFEST.in` unless a documented need remains
  (`check-manifest` ignore lists live in `[tool.check-manifest]`).
- **P2** `requires = ["setuptools >= 77"]`. `license = "MIT"` (SPDX
  expression) plus `license-files`; no `License ::` classifier.
- **P3** `requires-python` is always set. Policy: support as old as is
  practical, test on the newest stable (3.15 at time of writing), and use
  newer language features where they help. black derives its target versions
  from `requires-python`. Use
  `from __future__ import annotations` so `X | None` hints work on old
  versions.
- **P4** Only `version` and `readme` are dynamic.
  `[tool.setuptools.dynamic] version = {attr = "pkg.__version__"}`, where
  `__version__` is a plain string literal with no imports (static analysis
  must work). Apps may keep it in `constants.py`, which imports nothing local.
  `readme = {file = ["README.rst"], content-type = "text/x-rst"}`.
- **P5** The commented-out classifier menu (Development Status, Python
  versions) stays in each project. Uncomment the active line. Keep the menu
  current as Python releases.
- **P6** `[project.urls]` has at least Bug Tracker, Repository and Changelog.
- **P7** `[project.scripts]` (or `gui-scripts`) for entry points; plugins use
  the framework's entry-point group.

## 5. Folder structure

- **L1** Flat layout. Libraries in the `minchin.*` family use an implicit
  namespace: `minchin/<name>/__init__.py` at the repo root, with **no**
  `minchin/__init__.py`. `[tool.setuptools.packages.find] include =
  ["minchin*"]`.
- **L2** Apps use a single top-level package named after the project
  (`my_app/`), with Django subpackages beneath it.
- **L3** Tests live inside the package, in `minchin/<name>/tests/` (named
  `tests`, not `test`), so they ship with the library and mirror its layout.
  A top-level `tests/` (or `test/`) is excluded from the distribution by
  `[tool.setuptools.packages.find] exclude`, which matches top-level names
  only, so `minchin.<name>.tests` is kept. `pytest` config is in
  `pyproject.toml` with `testpaths = ["minchin"]`.
- **L4** Repo root contains: `pyproject.toml`, `uv.lock`, `README.rst` (or
  `README.md` for apps), a changelog (L5), `LICENSE.txt`, `tasks.py`, `invoke.yaml`,
  `.editorconfig`, `.gitignore`, `.gitattributes`,
  `.github/workflows/format-check.yaml` and `test.yml`. Docs in `docs/`.
  The audit checks the **exact casing** of these names (e.g. `CHANGELOG.rst`,
  not `changelog.rst`; `README.rst`, not `Readme.rst`; `LICENSE.txt`, not
  `License.txt`, `LICENSE` or `LICENSE.rst`; the `.txt` opens in Windows).
  Windows and the default git config are case-insensitive, so
  fix a wrong case with a two-step `git mv` (to a temporary name, then the
  right one). Build output (`build/`, `dist/`) and `.venv/` are
  git-ignored. No `env/` folder: `.venv/` only.
- **L5** The changelog is in the `releases` (Sphinx) format, which
  `minchin.releaser` edits, and there is exactly **one** copy. It lives at
  either `CHANGELOG.rst` (repo root, the default) or `docs/changelog.rst`
  (when the project has Sphinx docs: lower case, because the file name becomes
  the page URL). Never both, and no links or copies: Git doesn't track hard
  links, and symlinks are unreliable on Windows checkouts. If the file is in
  `docs/`, the README and `[project.urls] Changelog` link to the docs page, and
  `invoke.yaml` (`releaser: changelog:`) names the real path.
- **L6** Releases are tagged `vMAJOR.MINOR.PATCH` (annotated), e.g. `v1.0.0`,
  on the `[release] x.y.z` commit. The `v` is always present; the changelog's
  `:release:` lines and `pyproject`/`__version__` stay bare (`1.0.0`).

## 6. Code

- **C1** Type hints on new and touched code; `from __future__ import
  annotations` at the top of each module (after the module docstring). Ruff
  enforces this (`required-imports`, rule `I002`; `--fix` adds it, empty files
  are skipped). Excluded generated code (F6, e.g. migrations) is exempt, as
  are settings files with nothing to annotate (Sphinx `docs/conf.py`, Pelican
  `pelicanconf.py` and `publishconf.py`), via per-file ignores (F7).
- **C2** Google-style docstrings (`Args:`, `Returns:`, `Raises:`), with the
  summary on the first line after the opening quotes or on its own line, kept
  consistent within a module.
- **C3** `pathlib` over `os.path` (ruff `PTH`).
- **C4** Prefer newer constructs where `requires-python` allows: f-strings,
  `match`, `X | None`, `dataclass`, `tomllib`.
- **C5** `logging`, not `print`, for anything that isn't CLI output.
- **C6** Tests are pytest functions with plain `assert`.
- **C7** Every module starts with a copyright notice, e.g. `# Copyright (c)
  2026 Name`, personal projects included. Ruff's `CPY001` enforces it (a
  preview-only rule, so the template sets `preview = true` with
  `explicit-preview-rules = true`). The notice goes above the module docstring
  and the `__future__` import. Excluded generated code (F6) is exempt.
- **C8** Every test suite includes an always-pass smoke test, in its own
  `tests/test_setup.py`. It proves the runner, discovery and CI wiring work
  even when no real tests exist yet, and it stays once real tests exist. Don't
  delete it when replacing a placeholder `tests.py` with a `tests/` package.
  For pytest projects (C6):

  ```python
  def test_always_pass() -> None:
      """Should always pass. Shows test runner is working."""
      assert True
  ```

  Django apps use a `TestCase` instead: `class TestSetup(TestCase)` with the
  same `test_always_pass` method calling `self.assertTrue(True)`.

## 7. CI and automation

- **A1** `.github/workflows/format-check.yaml` (formatting and linting
  only), from `templates/.github/workflows/format-check.yaml`. On every push
  to a branch it runs ruff `--fix` (only if the repo configures ruff: without
  a config it would check ruff's defaults, not F3's rules; it goes first
  because it adds the `__future__` import), isort, black, then
  `taplo format` on every tracked `.toml` file. Each tool commits its own
  fixes (`🤖 isort auto-applied` and so on), then one push, so a run can add
  up to four commits. It then fails the run on what no tool could fix:
  leftover ruff problems, and a `pyproject.toml` that `validate-pyproject`
  rejects. With a `uv.lock` the tools come from the `dev` group (the
  versions `invoke format` uses); without one, from `uvx` at versions pinned
  in the workflow, so a repo not set up with uv runs it too. Pull requests
  from forks run it but are not pushed to (their token is read-only): their
  run fails if any tool changed something. Pull requests from the repo
  itself are covered by their pushes. It replaces the older `check.yml`
  and `isort.yml`; don't keep either alongside it, or two runs push fixes
  to the same branch.
- **A2** `.github/workflows/test.yml` is a separate run: a `detect` job looks
  for test files, and the `test` job (a Python version matrix) runs only when
  there are some. Commits made by `format-check.yaml` use `GITHUB_TOKEN`, so
  they do not start new runs: the tests run on the commit as pushed (the
  fixes are style-only).
- **A3** No pre-commit.
- **A4** Dependabot (`.github/dependabot.yaml`) for `uv` and `github-actions`
  ecosystems. (Assumed: see open items.)
- **A5** Merged into A1.

## 8. Tooling repos

A tooling repo holds scripts, Claude plugins, automation or similar. It is not
installed as a package. It keeps the formatting, dependency, task and CI
standards, and drops the packaging ones.

- **K1** Declared with `[tool.python-style] kind = "tooling"` in
  `pyproject.toml`. Without that marker a repo is audited as a library.
- **K2** Start from `templates/pyproject-tooling.toml`: a minimal `[project]`
  table (`name`, `version = "0"`, `requires-python`, `dependencies`), the
  `[dependency-groups]`, `[tool.uv] package = false`, and the same black,
  isort, ruff and pytest config as a library (with `testpaths = ["tests"]`).
- **K3** Not required: build backend, `license-files`, classifiers, project
  URLs, a `minchin/` package. Still required: F1-F9, D1-D5, `README`,
  a changelog (L5), `LICENSE.txt`, `tasks.py`, `.editorconfig`, `.gitignore`,
  `.gitattributes`, `.github/workflows/format-check.yaml`. (`invoke.yaml` only
  configures `minchin.releaser`, so tooling repos don't need it.)
- **K4** Tests live in a top-level `tests/` (nothing ships), run by
  `test.yml` when present.
- **K5** `requires-python` is the minimum the scripts are run on, not a
  published promise: use the oldest Python on any machine that runs them.

## 9. Home Assistant integrations

A custom integration (a "custom component") is copied into Home Assistant's
`config/custom_components/` by HACS. Like a tooling repo it is never built or
published as a package, so it keeps the formatting, dependency, task and CI
standards and drops the packaging ones; Home Assistant and HACS add their own
requirements on top.

- **H1** Declared with `[tool.python-style] kind = "homeassistant"` in
  `pyproject.toml`. Start from `templates/pyproject-homeassistant.toml`: a
  minimal `[project]` table, `[tool.uv] package = false`, the same black, isort
  and ruff config as a library, and Home Assistant's pytest settings. K3's
  list of what is and isn't required applies, with the changes below.
- **H2** Layout: the integration lives in `custom_components/<domain>/` (HACS
  requires this path), with `manifest.json`, `__init__.py`, `config_flow.py`,
  `constants.py`, `strings.json`, `translations/en.json` and `icons.json`.
  `hacs.json` is at the repo root. `known_first_party = ["custom_components"]`
  replaces `minchin` (F4).
- **H3** The version lives only in `manifest.json` (`"version"`), which HACS
  and Home Assistant read. `pyproject.toml` has `version = "0"`, and there is
  no `__version__`. `minchin.releaser` only bumps a Python version string, so
  there is no `invoke.yaml`; to release, update `manifest.json` and the
  changelog's `:release:` line, tag `vX.Y.Z` (L6), and publish a **GitHub
  release** from the tag (HACS offers releases to users, not bare tags).
- **H4** `requires-python` is the minimum Python of the Home Assistant release
  the tests run against (`pytest-homeassistant-custom-component` pins one
  exact `homeassistant`), and CI tests that one Python (A2). Separately,
  `hacs.json` `"homeassistant"` is the oldest Home Assistant release the code
  supports; raise it when the code starts using a newer API.
- **H5** Dependencies (D1, D2): Home Assistant provides most of what an
  integration needs, so `[project.dependencies]` is usually empty. A real
  runtime requirement goes in both `manifest.json` `requirements` (where Home
  Assistant installs it from) and `[project.dependencies]` (so tests and the
  lock see it). The `dev` group adds `pytest-homeassistant-custom-component`
  in place of a direct `homeassistant` requirement, since it pins the matching
  release.
- **H6** Tests live in a top-level `tests/` (K4), with a `conftest.py` that
  turns on the `enable_custom_integrations` fixture for every test (see
  `templates/homeassistant/conftest.py`). Test through config entries and the
  config flow (`MockConfigEntry`, `hass.config_entries.flow`), not by
  constructing entities by hand, so the test fails when Home Assistant
  couldn't load the integration. The pytest plugin needs Linux (`fcntl`): on
  Windows, run the tests under WSL with `UV_PROJECT_ENVIRONMENT` pointing at a
  Linux-side venv, so it doesn't clash with the Windows `.venv`.
- **H7** Keep the maths and parsing in modules that don't import Home
  Assistant, so they're easy to test and reason about; the platform modules
  only adapt them to entities.
- **H8** Follow Home Assistant's current integration conventions: setup
  through a config flow only (no YAML), state in `entry.runtime_data`,
  `_attr_has_entity_name = True` with a `translation_key`, entity names and
  form text in `strings.json`. Custom integrations only read
  `translations/`, which can't use `[%key:...%]` references, so
  `translations/en.json` is `strings.json` with them resolved, checked by a
  test.
- **H9** CI: `format-check.yaml` and `test.yml` (A1, A2), plus
  `validate.yml`, which runs the HACS action (`hacs/action`, category
  `integration`) and `hassfest`. See `templates/homeassistant/validate.yml`.
- **H10** Root files: as K3, with `README.md` (HACS renders it as the
  integration's page) rather than `README.rst`.
- **H11** `README.md` has an "Install to my Home Assistant" button near the
  top: a My Home Assistant link that opens the repository on the reader's
  own Home Assistant, ready to download. Use the `marketplace_repository`
  redirect: Home Assistant 2026.11 and later open the repository in the
  Marketplace. (The older `hacs_repository` redirect is for Home Assistant
  releases before 2026.11, which the Marketplace replaces.) Always set
  `category=integration`: for a repository not in the catalog, that is what
  lets the link offer to add it as a custom repository. Follow it with a
  `config_flow_start` button for setting the integration up after the
  restart. Start from `templates/homeassistant/README-install.md`; for
  `owner=minchinweb`, `repository=ha-example`, domain `example`:

  ```markdown
  [![Open your Home Assistant instance and open this repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=minchinweb&repository=ha-example&category=integration)

  [![Open your Home Assistant instance and start setting up this integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=example)
  ```

## 10. Open items

- Type checker (mypy or ty) not yet required.
- `format-check.yaml` pushes straight to the branch; protected branches would
  need a bot token or a change of approach.
- `.gitattributes` text normalization (`* text=auto`) is not yet standard.
