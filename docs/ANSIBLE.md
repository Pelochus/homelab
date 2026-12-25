# Ansible

Ansible automates the OS layer and the service deploy.

## Playbooks (`ansible/*.yml`)

- `os-config.yml` → role `config`: `.bashrc` block, system packages, unattended upgrades,
  timezone, hardware watchdog, refresh timer
- `software-deploy.yml` → role `deploy`: docker user/group, compose state ownership, ksmbd
  share, `homelab` network, stacks present
- `docker-refresh.yml` → inline tasks: pull every stack, prune old images
- `backup.yml` → role `backups`: **stub**, the script layer does the work
- `bc250.yml` → roles `config` + `bc250`, then the node's Docker stacks and the AI stack:
  the BC-250 end to end — packages, OS settings, hardware tuning, beszel agent, and the
  `docker/bc250/ai/` Hermes+QuarkStar compose on the `panaderia` network

```bash
cd /home/pelochus/homelab/ansible && sudo ansible-playbook os-config.yml
```

## Roles (`ansible/roles/`)

- `config`, `deploy`, `backups` (stub), `bc250`
- Role-level vars carry the role prefix (`config_*`, `deploy_*`, `backups_*`);
  `group_vars/all.yml` vars do not.

## Facts live in group_vars, not in roles

- `ansible/group_vars/all.yml` — shared facts: `user`, `homelab_root`, `compose_stacks`,
  `apt_cache_valid_time_installs`, `docker_prune_filter`
- `ansible/group_vars/<node>.yml` — per-node facts; `bc250.yml` carries the node shell,
  package list and tuning facts; the commented `backups_paths` and `backups_dest`
  show the backups shape
- `ansible/roles/<role>/defaults/main.yml` — the role-prefixed facts (`deploy_samba_share`,
  `config_timezone`), overridden by a group file
- `ansible/hosts` — `[master]` = `serverbollo`; `[bc250]` = `panaderia` (AMD node);
  `[containers]` commented out
- `ansible/ansible.cfg` — `inventory = hosts`, `pipelining = True`
- `ansible/requirements.yml` — `community.docker` collection, so
  `ansible-playbook -r ansible/requirements.yml` resolves the FQCNs

## Cadence

- config: once per node
- deploy: once per node
- refresh: monthly, by `homelab-refresh.timer`
- backup: monthly, by the script layer

## Gotchas

- The node has no `ansible`, `ansible-lint` or `yamllint`; install them outside the repo.
- No `NOPASSWD` in sudoers → run playbooks with `sudo`.
- systemd units name absolute executables (`/usr/bin/ansible-playbook`).
- `ansible-lint` reads `.ansible-lint*` from the current directory → run
  `ansible-lint ansible` from the repo root; inside `ansible/` it silently uses the
  default ruleset.
- A bare-string `when` is rejected ("Conditionals must have a boolean result") → write
  `x != ''`.
- Derived `<taskname>_<key>` result variables are undefined; never guard on `_changed`.

## Related

- [Docs index](README.md)
- [OS layer owned by the config role](OS.md)
- [Docker stacks and refresh](DOCKER.md)
