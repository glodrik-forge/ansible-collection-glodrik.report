# AGENTS.md: the glodrik.report collection

Rules for anyone, human or agent, changing this collection. What it does is in [`README.md`](README.md), how to
contribute in [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Rules

- One callback plugin (`plugins/callback/report.py`) that reports `ansible-playbook` runs to Glodrik. It runs on
  users' controllers, with every ansible-core `meta/runtime.yml` allows (also before 2.19) and the Python those
  support: standard library and what ansible-core brings only. No new dependencies.
- It must never break or slow down a playbook: a Glodrik that's down or answers with an error costs a warning, not a
  failed run.
- Reporting tokens and secrets in events never go into output or logs. Requests honour the plugin's TLS options
  (`ca_file`, `validate_certs`).
- The API side is `api/src/glodrik_api/external.py` in the glodrik repository: the event format is shared. A change
  of it needs a matching change there, and glodrik's `tests/system/test_external_runs.py` must still pass.
- The plugin's documentation (`DOCUMENTATION`) is what users read on Galaxy: options, their environment variables
  and ansible.cfg keys stay complete.
- New files start with the same copyright and license lines as the others (GPL-3.0-or-later). A change users notice
  gets a fragment in `changelogs/fragments/`; `CHANGELOG.md` is generated, don't edit it.
- `galaxy.yml`'s `version` changes only through the release workflow.

## Checks

```sh
python3 -m venv /tmp/report-lint && /tmp/report-lint/bin/pip install --require-hashes -r requirements-lint.txt
PATH=/tmp/report-lint/bin:$PATH
ruff check . && ruff format --check . && yamllint . && ansible-lint && reuse lint && antsibull-changelog lint
```

`ansible-test sanity --docker default` from a checkout at `ansible_collections/glodrik/report` (`CONTRIBUTING.md`);
CI runs it for ansible-core 2.20, 2.21, 2.22 and devel; glodrik's system tests run the plugin with an
ansible-core before 2.19 too.
