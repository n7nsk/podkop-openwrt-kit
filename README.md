# Podkop OpenWrt kit (preview)

A GitHub-hosted package bundle for Xiaomi AX3000T (MediaTek) running **OpenWrt 25.12.7**, kernel **6.12.122**, Podkop **0.7.24**, and sing-box **1.13.21**. It is not a general-purpose installer or an updater.

Status: experimental. Dependency resolution was simulated offline with a copy of the router's package database after removing Podkop and its dependencies. A real clean installation after a factory reset has not been tested. Back up your router first.

## Install (preview)

```sh
wget -O /tmp/podkop-install.sh https://github.com/n7nsk/podkop-openwrt-kit/releases/download/v0.7.24-25.12.7/install.sh
sh /tmp/podkop-install.sh
```

The installer downloads one archive from GitHub Releases, verifies its SHA-256, skips packages already installed by name, and installs the remaining local APK files with networking disabled. Package signatures are not independently validated: `--allow-untrusted` is required. Review the script and package provenance before use. Versions already present are not upgraded or checked for compatibility. No personal subscription or configuration is included.

Podkop: https://github.com/itdoginfo/podkop (GPL-2.0-or-later). OpenWrt packages: https://downloads.openwrt.org/releases/25.12.7/. Each included package retains its own licence; see upstream source packages for licence details.

Do not install this on a different OpenWrt or kernel version. Kernel modules match a particular kernel ABI. This project is not affiliated with OpenWrt or Podkop.
