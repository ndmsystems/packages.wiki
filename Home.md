# The NDM Systems Feed

This is an OpenWrt compatible [feed](http://wiki.openwrt.org/doc/devel/feeds) — the collection of open package recipes for the [NDM Systems Buildroot](/ndmsystems/packages/wiki/The-NDM-Systems-Buildroot).

## Installation

Install and [configure the Buildroot](/ndmsystems/packages/wiki/The-NDM-Systems-Buildroot#Configuration). Make sure the following line is added to the `feeds.conf` (or `feeds.conf.default` when `feeds.conf` does not exist):

    src-git ndmfeed https://github.com/ndmsystems/packages.git

The `scripts/feeds update` command downloads the packages from this repository to `feeds/ndmfeed`. It then parses the package information into an index file used by the list and search commands:

    $ scripts/feeds update -a

The `scripts/feeds install` command installs the applicable packages and any packages on which the applicable packages depend. All packages can be installed using:

    $ scripts/feeds install -a

Installed packages can be selected in `make menuconfig` and built using `make`. Compiled binaries and the other files are compressed into `*.ipk` archives and copied to the `bin/<target>/packages` directory. For example,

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

[The opkg component](https://github.com/ndmsystems/packages/wiki/The-opkg-component) must be installed on the target to use open packages.