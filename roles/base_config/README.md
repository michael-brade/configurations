# base_config

The base configuration for every Debian-based host.

## What it does

The tasks run in this order:

| File               | Purpose                                                                                   |
| ------------------ | ----------------------------------------------------------------------------------------- |
| `apt.yml`          | Configure APT, mark dependencies as automatically installed, install and purge packages   |
| `line_endings.yml` | Look for Windows line endings in `/etc` (currently disabled)                              |
| `etckeeper.yml`    | Turn off etckeeper's own daily and pre-install commits                                    |
| `localization.yml` | Set the time zone and generate the locales                                                |
| `shell.yml`        | Configure Readline and Bash for all users                                                 |
| `neovim.yml`       | Make Neovim the default editor and install its plugins                                    |
| `htop.yml`         | Install the system-wide htop configuration                                                |
| `git.yml`          | Configure Git system-wide, including aliases and LFS                                      |
| `users.yml`        | Create or rename the main user, give it sudo rights, and lock the root password           |

The packages to install and to purge are listed in `vars/main.yml`.

Manually installed packages that another package needs are marked as automatically installed, so APT can remove them
when nothing needs them anymore. Packages that nothing else needs, and those in the `<role>_packages` variables of
the roles in the play, stay marked as manual.

Before it purges anything, the role shows the packages and asks, see [apt_purge](../apt_purge/README.md). Set
`apt_purge_confirm: false` for unattended runs.

## Requirements

- `ansible-core` 2.19 or newer and the `community.general` collection
- root privileges (`become: true`) and gathered facts
- a current APT package cache
- systemd on the target

## Variables

| Variable                      | Required | Default                      | Description                                  |
| ----------------------------- | -------- | ---------------------------- | -------------------------------------------- |
| `base_config_user_login`      | yes      |                              | Login name of the main user                  |
| `base_config_user_pw`         | yes      |                              | Password hash of the main user               |
| `base_config_user_name`       | yes      |                              | Full name, used as Git's `user.name`         |
| `base_config_user_email`      | yes      |                              | Email address, used as Git's `user.email`    |
| `base_config_system_timezone` | no       | `Europe/Berlin`              | Time zone                                    |
| `base_config_locales`         | no       | `de_DE.UTF-8`, `en_US.UTF-8` | Locales to generate                          |

## The main user

The main user has the uid 1000:

- If the login already exists, the account is kept.
- If another account has uid 1000, it is renamed and its home directory is moved.
- Otherwise the user is created.

The user is added to the `sudo` group. sudo asks for the password, so `base_config_user_pw` must be the hash of
a real password. With `"*"` the user cannot use sudo.

An account cannot be renamed while it has running processes. If Ansible logs in as the account with uid 1000,
the rename fails. In this case connect as root or another user once, or create the account with the right name
from the beginning, for example with cloud-init.

## Example

```yaml
- name: Configure the base system
  hosts: all
  become: true

  roles:
    - role: base_config
      vars:
        base_config_user_login: "mbrade"
        base_config_user_pw: "{{ vault_user_pw }}"
        base_config_user_name: "Michael Brade"
        base_config_user_email: "brade@example.org"
```

## License

MIT
