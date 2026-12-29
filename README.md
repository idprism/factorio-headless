# factorio-headless

Ansible role for a Factorio 2.x headless dedicated server on Rocky Linux 9/10 or Fedora.

**Requirements:** Ansible 2.14+ and collection `ansible.posix` (`ansible-galaxy collection install -r requirements.yml`).

**Vault:** `group_vars/factorio_account.yml` is plain YAML with an inline `!vault` token only. Ansible does not need a vault password unless you load that file. For portal mods, pass `-e @group_vars/factorio_account.yml --ask-vault-pass`. For account fields in `server-settings.json`, set `factorio_apply_account_to_server_settings: true` with the same `-e @…` file.

**Without portal mods or account server settings:** run the play with no account file (no vault prompt). Example overrides: `ci/no-portal-overrides.yml` (`factorio_portal_mods: []`).

**Built-in mods:** `factorio_builtin_mods` overlays `factorio_builtin_mods_defaults` (unset built-ins stay at role defaults); unmanaged mods already on disk are kept in `mod-list.json`.

**Portal mod syntax example:** `factorio_portal_mods: [{name: bobsmods, version: "2.0.3", enabled: true}]`

**Built-in mod syntax example:** `factorio_builtin_mods: {quality: {enabled: false}}`

## Run

```bash
ansible-playbook -i inventory factorio-localhost.yml -K --diff --check
ansible-playbook -i inventory factorio-localhost.yml -K --diff
```

Update server only (`update` tag):

```bash
ansible-playbook -i inventory factorio-localhost.yml -K --diff --check --tags update
ansible-playbook -i inventory factorio-localhost.yml -K --diff --tags update
```

Mods only (`mods` tag):

```bash
ansible-playbook -i inventory factorio-localhost.yml -K --diff --check --tags mods
ansible-playbook -i inventory factorio-localhost.yml -K --diff --tags mods
```

Config only (`config` tag):

```bash
ansible-playbook -i inventory factorio-localhost.yml -K --diff --check --tags config
ansible-playbook -i inventory factorio-localhost.yml -K --diff --tags config
```

Portal mods (example):

```bash
ansible-playbook -i inventory factorio-localhost.yml -K --diff \
  -e @group_vars/factorio_account.yml --ask-vault-pass
```

## Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `factorio_version` | `latest` | Pin (e.g. `2.1.28`), or `latest` / `stable` (newest stable headless via [latest-releases API](https://factorio.com/api/latest-releases)), or `experimental` (`.experimental.headless`) |
| `factorio_portal_mods` | `[]` | Portal mods: `name`, optional `version`, `enabled` |
| `factorio_builtin_mods` | `{}` | Overrides merged onto `factorio_builtin_mods_defaults` in `mod-list.json` |
| `factorio_manage_firewalld` | `false` | Open UDP `34197` when true |
| `factorio_install_root` | `/opt/factorio` | `versions/`, `current`, `config/`, `saves/`, `mods/` |

Before switching `current` to a new Factorio version, the role backs up `saves/` and `mods/` under `/var/backups/factorio/` and blocks the switch if any configured portal mod lacks a release for the target major.minor (override with `factorio_update_ignore_incompatible_mods: true`).

## Migration

Legacy **factorio-init** flat installs under `/opt/factorio` are detected automatically; saves and mods stay put, settings/lists are copied into `config/`, and a timestamped backup is written to `/var/backups/factorio/`. After you verify the server, set `factorio_remove_legacy: true` and run again to remove old helper checkouts.

## License

BSD-3-Clause — see [LICENSE](LICENSE).