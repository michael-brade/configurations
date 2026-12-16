# network

Work in progress. The role installs network tools and removes `ifupdown`. It does **not** configure the network
yet; the open points are listed in `tasks/main.yml`.

Do not run it on a host that gets its network from `ifupdown`: without another configuration, the host has no
network after a reboot.

## Variables

None. The packages are listed in `vars/main.yml`.

## License

MIT
