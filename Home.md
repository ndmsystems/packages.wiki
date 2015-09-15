# NDM Systems Feed

The NDM Systems Feed is an OpenWrt compatible [feed](http://wiki.openwrt.org/doc/devel/feeds) — the collection of open package recipes for the [NDM Systems Buildroot](NDM-Systems-Buildroot).

## Installation

[Install and configure](NDM-Systems-Buildroot) the Buildroot. Make sure the following line is added to the `feeds.conf` (or `feeds.conf.default` when `feeds.conf` does not exist).

    src-git ndmfeed https://github.com/ndmsystems/packages.git

The feed can be utilized through the `scripts/feeds` script. The definitive guide can be found in the [OpenWrt Feeds](http://wiki.openwrt.org/doc/devel/feeds) wiki. The `update` and `install` commands are quite enough to work with the feed.

The `update` command downloads the packages to the `feeds/ndmfeed` directory. It then parses the package information into an index file used by the `list` and `search` commands.

    $ scripts/feeds update -a

Then you need to `install` the packages.

    $ scripts/feeds install -a

Installed packages can be selected in `make menuconfig` and built using `make`.

    $ make menuconfig

![packages menuconfig](https://cloud.githubusercontent.com/assets/12274218/9889000/e91be536-5c00-11e5-9477-ad9702dbe3bd.png)

    $ make

Depending on how many packages you selected, compilation takes up to 30 minutes. Compiled binaries will be compressed into `*.ipk` archives and copied to the `bin/<target>/packages` directory. For example,

    $ ls bin/rt6xxx/packages/
    base-files_117-unknown_kn_rb.ipk    kmod-ppp_2.6.36-1_kn_rb.ipk
    busybox_1.19.3-8_kn_rb.ipk          kmod-pppoe_2.6.36-1_kn_rb.ipk
    dropbear_0.52_kn_rb.ipk             kmod-usb-ohci_2.6.36-1_kn_rb.ipk
    glib2_2.26.1-3_kn_rb.ipk            kmod-usb-printer_2.6.36-1_kn_rb.ipk
    ip_2.6.37-1_kn_rb.ipk               kmod-usb-serial_2.6.36-1_kn_rb.ipk
    kernel-kn_rb-2.6.36-1.img           kmod-usb-serial-ftdi_2.6.36-1_kn_rb.ipk
    kmod-ipsec_2.6.36-1_kn_rb.ipk       kmod-usb-serial-option_2.6.36-1_kn_rb.ipk
    kmod-ipsec4_2.6.36-1_kn_rb.ipk      kmod-usb-serial-pl2303_2.6.36-1_kn_rb.ipk
    ...
    libc_-1_kn_rb.ipk                   opkg_618-2_kn_rb.ipk
    libgcc_-1_kn_rb.ipk                 Packages
    libiconv_7_kn_rb.ipk                Packages.gz
    libndm_2.06.A.2.0-6_kn_rb.ipk       pam_ndm_2.06.A.2.0-6_kn_rb.ipk
    libpam_1.1.8-3_kn_rb.ipk            ttywatch_0.14-1_kn_rb.ipk
    libpopt_1.16-1_kn_rb.ipk            zlib_1.2.8-1_kn_rb.ipk
    libpthread_-1_kn_rb.ipk                    
    librt_-1_kn_rb.ipk
    
## Usage

Copy the `*.ipk` files to the `install` directory of the USB flash disk. Read the [opkg component](Opkg-Component) manual for detailed instructions.