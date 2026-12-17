# with_kernel

Configuration for machines with their own kernel that are capable of booting, as opposed to containers.

## What it does

- Adds the German Colemak layout and configures the keyboard for the console and X11
- Installs [Oh My Posh](https://ohmyposh.dev) and its themes
- Installs `system-notifier`, a service that shows errors from the journal as desktop notifications

Compiling a kernel and setting up ZFS are planned, but not implemented yet.

## Requirements

- `ansible-core` 2.19 or newer
- root privileges (`become: true`) and gathered facts
- systemd on the target, and internet access to GitHub

## Variables

| Variable                          | Default                              | Description                                 |
| --------------------------------- | ------------------------------------ | ------------------------------------------- |
| `with_kernel_user`                | `base_config_user_login`             | Existing user who gets the Oh My Posh theme |
| `with_kernel_ohmyposh_themes_dir` | `/usr/local/share/oh-my-posh/themes` | Directory for Oh My Posh themes             |

`with_kernel_user` is mandatory if `base_config_user_login` is not set.

## Example

```yaml
- name: Configure a bootable machine
  hosts: workstations
  become: true

  roles:
    - role: with_kernel
      vars:
        with_kernel_user: "mbrade"
```

## License

MIT
