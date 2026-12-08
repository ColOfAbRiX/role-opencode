# opencode

Ansible role to install the OpenCode AI coding agent CLI and configure it per user.

## Requirements

* Ubuntu 22.04 or later
* `curl` and `tar` (installed by the role when missing)

## Role Variables

### `opencode_version` (string)

Version of the OpenCode CLI.

* `latest` (default) installs the current release **only when OpenCode is missing** and
  leaves an existing installation untouched.
* An exact version (e.g. `"2.4.1"`) reinstalls whenever the installed version differs.

```yaml
opencode_version: "latest"
```

### `opencode_config` (dict)

Global configuration rendered into `~/.config/opencode/opencode.jsonc` (mode `0600`,
previous file backed up as `opencode.jsonc.<timestamp>~`).

Empty by default: an existing configuration file is never touched. Provider credentials
stay as `{file:...}` references — the referenced files live under
`~/.config/opencode/secrets/` and are never deployed by the role.

```yaml
opencode_config:
  model: "opencode-go/deepseek-v4.1-flash"
```

### `opencode_cli_config` (dict)

CLI preferences rendered into `~/.config/opencode/cli.json` (mode `0600`, backed up).

Empty by default: an existing file is never touched.

```yaml
opencode_cli_config:
  leader:
    timeout: 2000
```

### `opencode_data_dir` (string)

Source root deployed into `~/.config/opencode/`. Empty by default: nothing is deployed.

```yaml
opencode_data_dir: "{{ playbook_dir }}/data/opencode"
```

### `opencode_deploy_dirs` (list)

Directories of `opencode_data_dir` copied recursively to `~/.config/opencode/<name>/`
(source modes preserved). The repository wins when a file already exists on the target.

```yaml
opencode_deploy_dirs: [commands, rules, skills]
```

### `opencode_deploy_files` (list)

Single files of `opencode_data_dir` copied to `~/.config/opencode/<name>` (mode `0644`).

```yaml
opencode_deploy_files: [AGENTS.md]
```

### `opencode_plugins` (list)

Package plugins installed from the network with `opencode plugin add`, one spec per entry
(npm name with version/tag/range, or git package spec). Already-installed specs are skipped.
The CLI appends them to the `plugins` array of `~/.config/opencode/opencode.jsonc`; the role
never rewrites that file.

```yaml
opencode_plugins:
  - "oh-my-opencode-slim@latest"
```

### `opencode_users` (list)

Users to install OpenCode for. Each user gets the CLI in `~/.opencode/bin`, the directory
added to `PATH` in `~/.bashrc`, and optionally the configuration above.

```yaml
opencode_users:
  - username: fabrizio
```

## Example Playbook

```yaml
- hosts: servers
  roles:
    - role: opencode
      opencode_users:
        - username: fabrizio
      opencode_data_dir: "{{ playbook_dir }}/data/opencode"
      opencode_deploy_dirs: [commands, rules, skills]
      opencode_deploy_files: [AGENTS.md]
      opencode_plugins:
        - "oh-my-opencode-slim@latest"
```

## Files Deployed

| File | Purpose |
|------|---------|
| `~/.opencode/bin/opencode` | OpenCode CLI (official installer) |
| `~/.bashrc` | `PATH` entry for `~/.opencode/bin` |
| `~/.config/opencode/opencode.jsonc` | Rendered from `opencode_config`, only when set and keys are defined |
| `~/.config/opencode/cli.json` | Rendered from `opencode_cli_config`, only when set |
| `~/.config/opencode/<entry>` | Directories and files from `opencode_data_dir`, per the allowlists |
| npm package cache | Plugins added by `opencode plugin add`, when `opencode_plugins` is set |

The role never modifies `~/.local/share/opencode` (sessions, storage), local plugins under
`~/.config/opencode/plugins/`, or any project-level configuration.

## License

MIT

## Author Information

Fabrizio Colonna [colofabrix@tin.it](mailto:colofabrix@tin.it)

## Contributors

Pull requests are also welcome. Please create a topic branch for your proposed changes.
