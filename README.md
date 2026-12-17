# Configuration of Workstations and Servers

This repo holds Ansible roles and playbooks to configure essentials I want to have on all my systems I manage
or work with.

## Roles

| Role                                        | Purpose                                                        |
| ------------------------------------------- | -------------------------------------------------------------- |
| [base_config](roles/base_config/README.md)  | Packages, etckeeper, locales, shell, Neovim, Git, and the user |
| [with_kernel](roles/with_kernel/README.md)  | Machines that boot their own kernel: keyboard, notifications   |
| [podman](roles/podman/README.md)            | Podman, rootful and rootless                                   |
| [network](roles/network/README.md)          | Network tools (work in progress)                               |
| [apt_purge](roles/apt_purge/README.md)      | Used by the other roles: ask before purging packages           |

## Requirements

- `ansible-core` 2.19 or newer
- The collections in [requirements.yml](requirements.yml): `ansible-galaxy collection install -r requirements.yml`

The [dev container](.devcontainer/devcontainer.json) contains everything that is needed.

## Detailed commits in /etc

Plays with `strategy: etckeeper_linear` commit `/etc` with etckeeper after every task that changed something, using
the task name as the commit message. The strategy is in [strategy_plugins](strategy_plugins/etckeeper_linear.py).
With `--check`, nothing is committed.

## Development

Run `ansible-lint` before committing; CI runs it on every push and pull request. The tests are described in
[molecule/README.md](molecule/README.md), the coding guidelines in [AGENTS.md](AGENTS.md).

## License

[MIT](LICENSE)
