# podman

Installs Podman with `crun`, Netavark, and `pasta`, and removes the tools they replace (`runc`, CNI plugins,
`slirp4netns`, `fuse-overlayfs`).

By default, the role also sets up rootless Podman: subordinate uid and gid ranges and systemd lingering.

## Requirements

- `ansible-core` 2.19 or newer
- root privileges (`become: true`) and gathered facts

## Variables

| Variable              | Default | Description                                                             |
| --------------------- | ------- | ----------------------------------------------------------------------- |
| `podman_rootful_only` | `false` | Skip the rootless setup and remove the packages only rootless mode needs |

## Known limitation

The rootless setup applies to the user the facts were gathered for. With `become: true` on the play, that is
root and not the login user.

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
