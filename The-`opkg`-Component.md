The `opkg` component must be installed on the target to use open packages (`*.ipk`).

The component will:
 * provide configuration commands
 * mount a selected filesystem to `/opt`
 * inflate `*.ipk` files from the `/opt/install` directory
 * execute hook scripts

## Configuration

The `opkg disk` command is used to specify the `/opt` filesystem. The filesystem can be identified by either UUID, or a volume label. For example,

    (config)> opkg disk OPT_LABEL
    Opkg::Manager: Disk is set to: OPT_LABEL.
    (config)> system configuration save

NTFS and EXT2/3 filesystems are supported. Once the `opkg disk` is configured and the storage is attached,
the `opkg` component will:

 1. Mount the `OPT_LABEL` filesystem to `/opt`.
 2. If the `/opt/install` directory exists, inflate all `/opt/install/*.ipk` files to `/opt`.
 3. Execute `/opt/etc/init.d/*` scripts in alphabetic order.

## Hook Scripts

`PATH` and `LD_LIBRARY_PATH` variables are predefined for selection of executables and dynamic libraries from `/opt`:

    PATH=/opt/bin:/opt/usr/bin:/opt/sbin:/opt/usr/sbin:/bin:/sbin:/usr/bin:/usr/sbin
    LD_LIBRARY_PATH=/opt/lib:/opt/usr/lib:/lib:/usr/lib

### /opt/etc/init.d

### /opt/etc/ndm/wan.d

### /opt/etc/ndm/user.d

### /opt/etc/ndm/netfilter.d

### /opt/etc/ndm/time.d