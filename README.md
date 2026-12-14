# :satellite: Glodrik Ansible Collection

**Send the results of your local Ansible runs to Glodrik.**

`glodrik.report` provides a callback plugin for your existing Ansible setup. Enable it on the machine that runs
`ansible-playbook` to send results from successful and failed runs to [Glodrik](https://github.com/glodrik-forge/glodrik).
Glodrik logs each reported playbook run in your team's job history as an **external run**, with task output, per-host
results, and the play recap.

Keep running playbooks from your laptop, a CI runner, or a standalone Ansible controller. Use Glodrik to see what ran,
where it ran, and which tasks or hosts failed.

## :toolbox: Included plugin

| Plugin | Type | What it does |
| --- | --- | --- |
| [`glodrik.report.report`](https://github.com/glodrik-forge/ansible-collection-glodrik.report/blob/main/plugins/callback/report.py) | Notification callback | Streams playbook events and results to Glodrik as the run progresses. |

**Requirements:** `ansible-core` 2.15 or later, a reachable Glodrik instance, and a team reporting token. There are no
additional Python packages or Ansible collections to install.

## :wrench: Install

Install the collection on every controller or runner you want to report from. Your Glodrik instance serves the
collection version it was tested with. Replace `https://glodrik.example.com` with that instance's URL.

```sh
ansible-galaxy collection install https://glodrik.example.com/api/external/collection
```

If you manage collections with `requirements.yml`, add this entry and run
`ansible-galaxy collection install -r requirements.yml`.

```yaml
collections:
  - name: https://glodrik.example.com/api/external/collection
    type: url
```

You can also install it from [Ansible Galaxy](https://galaxy.ansible.com/ui/repo/published/glodrik/report/):

```sh
ansible-galaxy collection install glodrik.report
```

## :rocket: Connect your Ansible setup

1. Ask a team admin to create a **reporting token** under **Organization → External runs** in Glodrik. The token can
   report runs into its own team.
2. On the controller, set the Glodrik URL and the reporting token, then enable the callback. Add
   `glodrik.report.report` to your list if you already have other callbacks enabled.

   ```sh
   export GLODRIK_REPORT_URL=https://glodrik.example.com
   export GLODRIK_REPORT_TOKEN=glodrik_rt_...
   export ANSIBLE_CALLBACKS_ENABLED=glodrik.report.report
   ```

   You can also keep the URL and callback in `ansible.cfg`. Supply the token through the environment and keep it
   out of configuration files and version control.

   ```ini
   [defaults]
   callbacks_enabled = glodrik.report.report

   [callback_glodrik_report]
   url = https://glodrik.example.com
   # ca_file = /etc/pki/glodrik-ca.pem
   ```

3. Run a playbook as usual. On successful delivery, the callback prints a link to the run. You can also find it
   under **Jobs** by choosing **External runs** in the **Template** filter.

   ```text
   Glodrik: reported as external run #1852: https://glodrik.example.com/jobs/…
   ```

## :gear: Configuration

| Option | Environment variable | `ansible.cfg` under `[callback_glodrik_report]` | Default |
| --- | --- | --- | --- |
| Glodrik URL | `GLODRIK_REPORT_URL` | `url` | Required |
| Team reporting token | `GLODRIK_REPORT_TOKEN` | — | Required |
| Trusted CA certificate (PEM) | `GLODRIK_REPORT_CA_FILE` | `ca_file` | System trust store |
| Verify TLS certificates | `GLODRIK_REPORT_VALIDATE_CERTS` | `validate_certs` | `true` |
| Request timeout in seconds | `GLODRIK_REPORT_TIMEOUT` | `timeout` | `10` |
| Final delivery wait in seconds | `GLODRIK_REPORT_FLUSH_TIMEOUT` | `flush_timeout` | `60` |

A custom CA file is trusted in place of the system trust store. Run
`ansible-doc -t callback glodrik.report.report` for the installed plugin's reference.

## :clipboard: What Glodrik records

- **Run details** including the playbook path, controller, user, working directory, Ansible version, inventory
  source names, limit, tags, and check or diff mode. Git-backed playbooks also include the branch, commit,
  remote URL with embedded HTTPS credentials stripped, and whether tracked files have uncommitted changes.
- **Play and task events** including per-host outcomes, task output, and the final recap. External runs can trigger
  the team's configured failure notifications.
- **Output filtering.** The callback omits gathered facts and module invocation arguments and doesn't send a
  separate dump of playbook variables. Ansible still censors results for `no_log` tasks. Treat regular task output
  as reportable data.

Glodrik's own jobs already log their results. The callback stays inactive in those jobs, so you can share the same
project configuration with your local controllers.

## :signal_strength: If reporting is interrupted

The callback buffers events and sends batches in the background. It retries temporary delivery failures while the
playbook continues. At the end, it waits up to `flush_timeout` seconds for outstanding events and warns if reporting
is incomplete. Permanent errors such as a rejected token stop reporting with a warning. A Ctrl+C interruption is
reported as an error when reachable. Glodrik marks a run as errored after ten minutes without contact.

## :robot: AI attribution

[AIA Primarily AI, New content, Human-initiated, Reviewed, Claude Opus 5.5, GPT-6.2 Sol v1.0](https://aiattribution.github.io/)

This collection is written with AI. Human authors decide what is built, and review and approve every change.

## :handshake: Contributing and license

Use the [issue chooser](https://github.com/glodrik-forge/ansible-collection-glodrik.report/issues/new/choose) to ask a
question or report a callback problem. See
[Contributing](https://github.com/glodrik-forge/ansible-collection-glodrik.report/blob/main/CONTRIBUTING.md) to make
changes, [Security](https://github.com/glodrik-forge/ansible-collection-glodrik.report/blob/main/SECURITY.md) for private
vulnerability reporting, and the
[changelog](https://github.com/glodrik-forge/ansible-collection-glodrik.report/blob/main/CHANGELOG.md) for release notes.

This collection is licensed under the
[GNU General Public License v3.0 or later](https://github.com/glodrik-forge/ansible-collection-glodrik.report/blob/main/LICENSE).
