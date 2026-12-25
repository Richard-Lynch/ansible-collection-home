<!--
Copyright: (c) 2026, Richard Lynch
SPDX-License-Identifier: GPL-3.0-or-later
-->

# richard_lynch.home

Home automation roles and plugins: Home Assistant configuration, dashboards, secrets, updates and backup schedule through its own APIs; declared Zigbee (ZHA) bindings reconciled against the live devices; and a Canon PIXMA printer's settings, password and maintenance jobs through its Remote UI.

## Roles

| Role | Description |
| ---- | ----------- |
| `canon_printer` | Manage a Canon PIXMA printer through its Remote UI admin API |
| `config_zigbee_bindings` | Converge Zigbee direct bindings (switch -> light) via ZHA |
| `homeassistant_backup` | Set Home Assistant's native backup schedule via the websocket API |
| `homeassistant_config` | Deploy Home Assistant's hand-authored YAML from a source directory to HAOS |
| `homeassistant_lovelace` | Deploy Home Assistant Lovelace dashboards in YAML mode, with a drift gate |
| `homeassistant_secrets` | Manage a marked block of Home Assistant's secrets.yaml from 1Password |
| `homeassistant_update` | Update Home Assistant Core, OS or Supervisor, with backup and rollback |

## Install

```sh
ansible-galaxy collection install richard_lynch.home
```

or pin it in `requirements.yml`:

```yaml
collections:
  - name: richard_lynch.home
    version: "1.0.1"
```

Requires ansible-core >=2.19.0.

## Development

```sh
make check                          # every check CI runs, in the devcontainer
make ansible-sanity ansible-test    # ansible-test on its own
# build from a fresh clone: a build in a checkout also packs untracked files
dir="$(mktemp -d)" && git clone --quiet . "$dir" && make -C "$dir" ansible-build   # into $dir/ansible/dist
```

CI, the disclosure gate and releases are the Ansible stack of
[template-core](https://github.com/Richard-Lynch/template-core)
([docs/template/ansible.md](docs/template/ansible.md)). A release is a merged pull
request that bumps `version` in `galaxy.yml` and adds the matching
`CHANGELOG.md` section. `export.manifest` lists every tracked path; update it in
the same commit as any file added or removed.

## Licence

GPL-3.0-or-later. See [LICENSE](LICENSE).

## module_utils

`homeassistant` (REST client behind `homeassistant_info`), `canon_rui` (Canon printer RUI client) and
`ha_websocket` (an authenticated Home Assistant WebSocket client for the registry, zones and helpers).
