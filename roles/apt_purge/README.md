# apt_purge

Purges packages, but shows first what would be removed and asks for confirmation. The other roles use it for their
`<role>_packages_purge` lists.

## What it does

Purging also removes every automatically installed package that nothing needs anymore. The role therefore shows the
packages of each host and asks once per role for all hosts, if at least one of them has something to purge:

- If the answer is `yes`, the packages are purged on all hosts.
- With any other answer, nothing is purged, and the play stops on the hosts that have something to purge. The packages in
  `apt_purge_restore_manual` are marked as manually installed again, so a caller that marked them as automatically
  installed before can undo that. The next run asks again.
- Without a terminal, for example in CI, nobody can answer, and the play stops as well. Set
  `apt_purge_confirm: false` to purge without being asked.
- With `--check`, the role doesn't ask. Nothing is marked either, so the list can be shorter than in a real run.

APT logs what was purged in `/var/log/apt/history.log` on the host.

## Variables

| Variable                   | Required | Default                                | Description                                          |
| -------------------------- | -------- | -------------------------------------- | ---------------------------------------------------- |
| `apt_purge_unwanted`       | yes      |                                        | Packages to purge                                    |
| `apt_purge_confirm`        | no       | `true`                                 | Ask before purging                                   |
| `apt_purge_restore_manual` | no       | `[]`                                   | Packages to mark as manual again if you decline      |

Set `apt_purge_confirm` in the inventory, in the play, or with `-e`: it applies to all roles.

## Example

```yaml
- name: Purge unwanted packages
  ansible.builtin.import_role:
    name: apt_purge
  vars:
    apt_purge_unwanted:
      - nano
```

## Tests

`molecule test -s apt_purge`, see [molecule/README.md](../../molecule/README.md).

## License

MIT
