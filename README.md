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

Global configuration written to `~/.config/opencode/opencode.jsonc` (mode `0600`, previous
file backed up as `opencode.jsonc.<timestamp>~`).

Empty by default: an existing configuration file is never touched.

```yaml
opencode_config:
  model: "opencode-go/deepseek-v4.1-flash"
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

### `opencode_skills_dir` (string)

Source directory deployed recursively to `~/.config/opencode/skills/`. Empty by default:
nothing is deployed. The repository wins when a file already exists on the target.

```yaml
opencode_skills_dir: "{{ playbook_dir }}/data/opencode/skills"
```

### `opencode_rules_dir` (string)

Source directory deployed to `~/.config/opencode/rules/` (files `0644`). Empty by default.
Rules load only when the `instructions` array of the OpenCode configuration references
them, for example `"~/.config/opencode/rules/*.md"`.

```yaml
opencode_rules_dir: "{{ playbook_dir }}/data/opencode/rules"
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
```

### With skills, rules and plugins

```yaml
- hosts: servers
  roles:
    - role: opencode
      opencode_users:
        - username: fabrizio
      opencode_skills_dir: "{{ playbook_dir }}/data/opencode/skills"
      opencode_rules_dir: "{{ playbook_dir }}/data/opencode/rules"
      opencode_plugins:
        - "oh-my-opencode-slim@latest"
```

## Files Deployed

| File | Purpose |
|------|---------|
| `~/.opencode/bin/opencode` | OpenCode CLI (official installer) |
| `~/.bashrc` | `PATH` entry for `~/.opencode/bin` |
| `~/.config/opencode/opencode.jsonc` | Global configuration, only when `opencode_config` is set |
| `~/.config/opencode/skills/` | Skills copied from `opencode_skills_dir`, when set |
| `~/.config/opencode/rules/` | Rules copied from `opencode_rules_dir`, when set |
| npm package cache | Plugins added by `opencode plugin add`, when `opencode_plugins` is set |

The role never modifies `~/.local/share/opencode` (sessions, storage) or any project-level
configuration.

## License

MIT

## Author Information

Fabrizio Colonna [colofabrix@tin.it](mailto:colofabrix@tin.it)

## Contributors

Pull requests are also welcome. Please create a topic branch for your proposed changes.
