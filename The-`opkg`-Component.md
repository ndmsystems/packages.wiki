The `opkg` component must be installed on the target to use open packages.

The component will:
 * add `opkg` configuration commands
 * mount a USB filesystem to `/opt`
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

Hook scripts are located in:
 * `/opt/etc/init.d/` — startup scripts
 * `/opt/etc/ndm/*.d/` — event handlers

Script directories and environment variables are described in specific sections below.

`PATH` and `LD_LIBRARY_PATH` variables are predefined for selection of executables and dynamic libraries from `/opt`:

    PATH=/opt/bin:/opt/usr/bin:/opt/sbin:/opt/usr/sbin:/bin:/sbin:/usr/bin:/usr/sbin
    LD_LIBRARY_PATH=/opt/lib:/opt/usr/lib:/lib:/usr/lib

The `/opt` prefix is always implied in the hook script shebang. That is, both `#!/bin/sh` and `#!/opt/bin/sh` will execute the `/opt/bin/sh` interpreter.

### init.d

Initialization scripts are executed from `/opt/etc/init.d/` right after `/opt` is mounted. They can generate initial data, such as SSH secret keys, and start background processes.

For example, [dropbear](https://matt.ucc.asn.au/dropbear/dropbear.html) startup script might be:

```sh
#!/bin/sh

if [ ! -d /opt/etc/dropbear ]; then
    mkdir /opt/etc/dropbear
fi

if [ ! -f /opt/etc/dropbear/dropbear_dss_host_key ]; then
    dropbearkey -t dss -f /opt/etc/dropbear/dropbear_dss_host_key
fi

if [ ! -f /opt/etc/dropbear/dropbear_rsa_host_key ]; then
    dropbearkey -t rsa -f /opt/etc/dropbear/dropbear_rsa_host_key
fi

dropbear
```

### ndm/wan.d

`/opt/etc/ndm/wan.d/` event scripts are executed once a new internet connection is available.

| Variable     | Description |
|--------------|-------------|
| `$interface` | WAN interface, such as `ppp0` |
| `$address`   | interface IP address |
| `$mask`      | interface subnet mask |
| `$gateway`   | WAN gateway IP address |

When the internet connection is down, the `wan.d` scripts are executed with all above variables undefined.

If the internet connection has been established before mounting `/opt`, the `wan.d` scripts are executed right after `init.d`.

### ndm/user.d

### ndm/netfilter.d

### ndm/time.d