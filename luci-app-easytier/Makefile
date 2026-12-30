#
# Copyright (C) 2008-2014 The LuCI Team <luci@lists.subsignal.org>
#
# This is free software, licensed under the Apache License, Version 2.0 .
#

# Capture this Makefile's own path BEFORE any include: GNU make appends every
# included file to MAKEFILE_LIST, so after "include rules.mk" below the
# lastword would be rules.mk (SDK root) instead of this Makefile.
EASYTIER_SELF:=$(lastword $(MAKEFILE_LIST))

include $(TOPDIR)/rules.mk

# Locate version.mk robustly:
# 1) normal layout: <repo>/<pkg>/Makefile -> <repo>/version.mk
# 2) OpenWrt feeds install per-package symlinks package/feeds/<feed>/<pkg> -> <feed>/<pkg>,
#    where "../version.mk" relative to the symlink path does not exist.
#    $(realpath) resolves the symlink so we can reach the feed root again.
EASYTIER_VERSION_MK:=$(wildcard $(dir $(EASYTIER_SELF))../version.mk)
ifeq ($(EASYTIER_VERSION_MK),)
EASYTIER_VERSION_MK:=$(wildcard $(abspath $(dir $(realpath $(EASYTIER_SELF)))../version.mk))
endif
-include $(EASYTIER_VERSION_MK)

# Diagnostic: make the resolved version visible in build logs (skipped during
# the metadata dump scan so stdout stays parseable by package-metadata.pl).
ifeq ($(DUMP),)
$(info luci-app-easytier: version.mk=[$(EASYTIER_VERSION_MK)] EASYTIER_VERSION=$(if $(EASYTIER_VERSION),$(EASYTIER_VERSION),2.7.0 (fallback)))
endif

PKG_VERSION:=$(or $(EASYTIER_VERSION),2.7.0)
PKG_RELEASE:=1

PKG_PO_VERSION:=$(PKG_VERSION)

LUCI_TITLE:=LuCI support for EasyTier
LUCI_DEPENDS:=+kmod-tun +luci-compat
LUCI_PKGARCH:=all

PKG_NAME:=luci-app-easytier

define Package/$(PKG_NAME)/conffiles
/etc/config/easytier
/etc/easytier/
endef

define Package/$(PKG_NAME)/prerm
#!/bin/sh
if [ -f /etc/config/easytier ] ; then
  echo "备份luci配置文件/etc/config/easytier到/tmp/easytier_backup"
  echo "不重启设备之前再次安装luci-app-easytier 配置不丢失,无需重新配置"
  cp -rf /etc/config/easytier /tmp/easytier_backup
fi

if ls /etc/easytier/* >/dev/null 2>&1; then
  echo "备份easytier配置目录/etc/easytier到/tmp/et_config_backup"
  echo "不重启设备之前再次安装luci-app-easytier 配置不丢失,无需重新配置"
  cp -rf /etc/easytier /tmp/et_config_backup
fi

endef

define Package/$(PKG_NAME)/postinst
#!/bin/sh
chmod +x /etc/init.d/easytier
if [ -f /tmp/easytier_backup ] ; then
  echo "发现luci备份配置文件/tmp/easytier_backup，开始恢复到/etc/config/easytier"
  rm -rf /etc/config/easytier
  mv -f /tmp/easytier_backup /etc/config/easytier
  echo "请前往 VPN - EasyTier 界面进行重启插件"
fi
if [ -d /tmp/et_config_backup ] ; then
  echo "发现easytier备份配置目录/tmp/et_config_backup，开始恢复到/etc/easytier"
  rm -rf /etc/easytier
  mv -f /tmp/et_config_backup /etc/easytier
  echo "请前往 VPN - EasyTier 界面进行重启插件"
fi
endef

include $(TOPDIR)/feeds/luci/luci.mk

# call BuildPackage - OpenWrt buildroot signature
