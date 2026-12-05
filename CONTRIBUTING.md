# Contributing

The `glodrik.report` collection is under the GPL-3.0-or-later ([`LICENSE`](LICENSE)). Every source file starts with
its license lines:

```python
# SPDX-FileCopyrightText: 2026 René Koch
# SPDX-License-Identifier: GPL-3.0-or-later
```

## Contributor License Agreement

Before a contribution can be merged, its authors sign the
[Glodrik Contributor License Agreement](https://github.com/glodrik-forge/cla/blob/main/CLA.md) (CLA) with the
copyright holder, René Koch. It lets the project offer the collection under other terms as well (a later license
version, a commercial license) while every contribution stays available under the GPL.

You sign once, for all Glodrik projects. When the **CLA** check asks you to sign, read the agreement it links to
and post the signing sentence from its comment.

If GitHub shows **CLA — Expected** and there are no signing instructions, post `recheck` as a new comment on the
pull request. This asks the checker to run again and either confirm your existing signature or post the signing
instructions. If the status stays **Expected**, open the repository's [CLA workflow
runs](https://github.com/glodrik-forge/ansible-collection-glodrik.report/actions/workflows/cla.yml)
and ask a maintainer to review the latest run. See the [CLA guide](https://github.com/glodrik-forge/cla) for details.

## Tests

`ansible-test` wants the collection at `ansible_collections/glodrik/report`:

```sh
mkdir -p ~/src/ansible_collections/glodrik
git clone https://github.com/glodrik-forge/ansible-collection-glodrik.report.git ~/src/ansible_collections/glodrik/report
cd ~/src/ansible_collections/glodrik/report
ansible-test sanity --docker default
```

The CI also runs the linters of `requirements-lint.txt` (`ruff`, `yamllint`, `ansible-lint`, `reuse lint`, ...).

## Changes

Each pull request adds a short note for the release notes: a file in `changelogs/fragments/`, such as
`changelogs/fragments/my-change.yml`. The headings to choose from are in `changelogs/config.yaml`.
