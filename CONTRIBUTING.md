# Contributing

The `glodrik.report` collection is under the GPL-3.0-or-later ([`LICENSE`](LICENSE)). Every source file starts with
its license lines:

```python
# SPDX-FileCopyrightText: 2026 René Koch
# SPDX-License-Identifier: GPL-3.0-or-later
```

## Tests

`ansible-test` wants the collection at `ansible_collections/glodrik/report`:

```sh
mkdir -p ~/src/ansible_collections/glodrik
git clone https://github.com/glodrik-forge/ansible-collection-glodrik.report.git ~/src/ansible_collections/glodrik/report
cd ~/src/ansible_collections/glodrik/report
ansible-test sanity --docker default
```

The CI also runs the linters of `requirements-lint.txt` (`ruff`, `yamllint`, `ansible-lint`, `reuse lint`, ...).
Glodrik's own repository tests the collection against a real Glodrik (`tests/system/test_external_runs.py`): with
this repository next to Glodrik's, its development setup serves this checkout.

## Changes

Each pull request adds a short note for the release notes: a file in `changelogs/fragments/`, such as
`changelogs/fragments/my-change.yml`. The headings to choose from are in `changelogs/config.yaml`.

## Releases

Run the **Release** workflow on `main` with `RELEASE_VERSION`, such as `1.0.2`. It needs a green `ci-ok`. It writes
the version into `galaxy.yml` and the plugin, writes `CHANGELOG.md` from the fragments, commits and tags that, builds
the collection and makes the GitHub release with it. Glodrik serves a pinned version of the collection; Renovate
proposes the new one there.
