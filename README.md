

[![Build](https://github.com/anyvm-org/ghostbsd-builder/actions/workflows/build.yml/badge.svg)](https://github.com/anyvm-org/ghostbsd-builder/actions/workflows/build.yml)

Latest: v2.0.9


The image builder for `ghostbsd`


All the supported releases are here:



| Release | x86_64 |
|---------|---------|
| 26.2 | ✅ (rsync,scp,sshfs,nfs,tar) |
| 26.1 | ✅ (rsync,scp,sshfs,nfs,tar) |

<!-- desktop-table: 26.1-xfce -->
<!-- desktop-table: 26.1-gershwin -->
<!-- desktop-table: 26.2-xfce -->
<!-- desktop-header: GhostBSD desktop variant images (x86_64): -->
GhostBSD is published as amd64 (x86_64) only. The releases above are the official
MATE images (`26.1`, `26.2`).

How the images are built:

Each image is built automatically in the
[anyvm-org/ghostbsd-builder](https://github.com/anyvm-org/ghostbsd-builder)
repo's GitHub Actions: it downloads the official GhostBSD desktop ISO
(MATE / XFCE / Gershwin), boots the live desktop in QEMU, drives its
installer (pc-sysinstall) automatically, enables ssh, pre-installs the
packages listed in the conf, and exports the installed disk as a
compressed qcow2 image.

Upstream install media: the official GhostBSD ISOs from
https://download.ghostbsd.org/releases/ (download page:
https://www.ghostbsd.org/download).



GhostBSD desktop variant images (x86_64):

| Release | x86_64 |
|---------|---------|
| 26.2-xfce | ✅ (rsync,scp,sshfs,nfs,tar) |
| 26.1-xfce | ✅ (rsync,scp,sshfs,nfs,tar) |
| 26.1-gershwin | ✅ (rsync,scp,sshfs,nfs,tar) |

These are the community XFCE images (`26.1-xfce`, `26.2-xfce`) and the
community GNUstep "Gershwin" preview (`26.1-gershwin`; upstream ships no
Gershwin ISO for 26.2). The default MATE images (`26.1`, `26.2`) are listed
in the main table.


How to build:

1. Use the [manual.yml](.github/workflows/manual.yml) to build manually.
   
    Run the workflow manually, you will get a view-only webconsole from the output of the workflow, just open the link in your web browser.
   
    You will also get an interactive VNC connection port from the output, you can connect to the vm by any vnc client.

2. Run the builder locally on your Ubuntu machine.

    Just clone the repo. and run:
    ```bash
    python3 build.py conf/ghostbsd-26.2.conf
    ```
   
