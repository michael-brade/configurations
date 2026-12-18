# Molecule tests

## Scenario: default

This creates Podman test containers where the tasks (roles) defined in the converge playbook will be executed.
`sshd` is not needed in the containers since the connection is done using podman. The downside is that things
like `molecule login` won't work without `ssh`.

Using the DevContainer, this means that the containers run inside the DevContainer (podman-in-podman).


## Scenario: apt_purge

This tests the `apt_purge` role and the package marking of `base_config` in two Podman containers: one has `vim` and
`vim-runtime` installed manually, the other has nothing to purge.

```shell
molecule test -s apt_purge
```

The steps are:

| Step          | Playbook             | Purpose                                                                           |
| ------------- | -------------------- | --------------------------------------------------------------------------------- |
| `prepare`     | `prepare.yml`        | Bring the containers into the state the test starts from                          |
| `side_effect` | `side_effect.yml`    | Run `converge.yml` with `--check`, then twice with a question nobody answers      |
| `verify`      | `verify_decline.yml` | Nothing was purged, and the manual marks are as before                            |
| `converge`    | `converge.yml`       | Run the role, purging without a question                                          |
| `idempotence` | `converge.yml`       | Run it again: this fails if any task reports a change                             |
| `verify`      | `verify.yml`         | The unwanted packages are gone, the wanted ones are installed and marked manual   |

While working on a test, run the steps one by one, for example `molecule converge -s apt_purge` and
`molecule verify -s apt_purge`. The containers stay until `molecule destroy -s apt_purge`.


## Scenario: libvirt

This creates full virtual machines with the host user's libvirt socket (libvirt session connection). Base images
are the Debian cloud-init images, the connection can only be done using `ssh`. The network bridge on the host
needs to be called `vlanbr`, `chmod u+s /usr/lib/qemu/qemu-bridge-helper` needs to be executed,
and `/etc/qemu/bridge.conf` must contain `allow vlanbr`.

Using the DevContainer, the VMs run under libvirtd on the host, KVM on the host is used and not needed in the
container. However, the libvirt group needs to be created inside the container with the same GID as on the host,
and the socket as well as the images directory need to be bind mounted into the container.
