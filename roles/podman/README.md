# podman

Installs Podman with `crun`, Netavark, and `pasta`, and removes the tools they replace (`runc`, CNI plugins,
`slirp4netns`, `fuse-overlayfs`).

By default, the role also sets up rootless Podman: subordinate uid and gid ranges and systemd lingering.

## Requirements

- `ansible-core` 2.19 or newer
- root privileges (`become: true`) and gathered facts

## Variables

| Variable               | Default                  | Description                                                              |
| ---------------------- | ------------------------ | ------------------------------------------------------------------------ |
| `podman_rootful_only`  | `false`                  | Undo the rootless setup and remove the packages only rootless mode needs |
| `podman_rootless_user` | `base_config_user_login` | Existing user who runs rootless containers                               |

`podman_rootless_user` is mandatory unless `podman_rootful_only` is `true`.

## Example

```yaml
- name: Set up Podman
  hosts: all
  become: true

  roles:
    - role: podman
      vars:
        podman_rootful_only: true
```

## License

MIT
