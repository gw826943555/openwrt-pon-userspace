# SPDX-License-Identifier: GPL-2.0-only

include $(TOPDIR)/rules.mk

PKG_NAME:=airoha-pon-daemons
PKG_VERSION:=0.3.0
PKG_RELEASE:=6
PKG_URL:=https://github.com/pbs05/openwrt-pon-userspace/tree/main/airoha-pon-daemons

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION)-vendor.tar.zst
PKG_SOURCE_URL:=@OPENWRT
PKG_SOURCE_PROTO:=cargo-vendor-github
PKG_VENDOR_REPO:=pbs05/openwrt-pon-userspace
PKG_VENDOR_TAG:=c5c145a5dd551d78ae6384627b3257d3809ffdff
PKG_VENDOR_SUBDIR:=airoha-pon-daemons/src
PKG_VENDOR_HASH:=84c732f500bec89d7ee6fbccf51254a7cf747ac293d60941eb931f065de257fa
PKG_HASH:=7cc830b2582c72f2787f4ce5d99d4bb27b676cb23b6017dc59e4563daac0440f

PKG_LICENSE:=GPL-2.0-only
PKG_LICENSE_FILES:=airoha-pon-daemons/src/LICENSE
PKG_BUILD_PARALLEL:=1

# Cargo project lives under the monorepo path inside the vendor tarball
MAKE_PATH:=airoha-pon-daemons/src

# Prefer OpenWrt core Rust (tools/rust); fall back to packages feed lang/rust
RUST_PACKAGE_MK:=$(firstword $(wildcard \
	$(INCLUDE_DIR)/rust-package.mk \
	$(TOPDIR)/feeds/packages/lang/rust/rust-package.mk))
ifeq ($(RUST_PACKAGE_MK),)
$(error Missing rust-package.mk (need OpenWrt tools/rust or feeds/packages lang/rust))
endif
# packages-feed toolchain needs rust/host; core rust-package.mk adds its own deps
ifeq ($(RUST_PACKAGE_MK),$(TOPDIR)/feeds/packages/lang/rust/rust-package.mk)
PKG_BUILD_DEPENDS+=rust/host
endif

include $(INCLUDE_DIR)/package.mk
include $(RUST_PACKAGE_MK)

define Package/airoha-pond
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=PON
  TITLE:=Airoha OMCI and OAM agent
  DEPENDS:=$(or $(RUST_PKG_DEPENDS),$(RUST_ARCH_DEPENDS)) +kmod-airoha-xpon +ip-full
endef

define Package/airoha-pond/description
 OMCI and OAM protocol agent for Airoha PON interfaces.
endef

define Package/airoha-pond/install
	$(INSTALL_DIR) $(1)/usr/sbin
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/bin/airoha-pond $(1)/usr/sbin/
	$(INSTALL_DIR) $(1)/usr/bin
	$(LN) /usr/sbin/airoha-pond $(1)/usr/bin/pondctl
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/airoha-pond.init $(1)/etc/init.d/airoha-pond
endef

$(eval $(call RustBinPackage,airoha-pond))
$(eval $(call BuildPackage,airoha-pond))
