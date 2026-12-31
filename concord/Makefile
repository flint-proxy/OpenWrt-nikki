include $(TOPDIR)/rules.mk

PKG_NAME:=concord
PKG_VERSION:=0.1.1.6
PKG_RELEASE:=1

CONCORD_VERSION:=0.1.1-flint.6
CONCORD_ARCH:=$(if $(filter aarch64,$(ARCH)),arm64-4k,$(if $(filter x86_64,$(ARCH)),amd64))
CONCORD_HASH_arm64-4k:=8ae7636d140220e4400250ba8cd45c1c5e1a75ec22e5dafba6d28b17c4c2510a
CONCORD_HASH_amd64:=0002a78e4d34bd19b6a43e5f8e91ca145f1a75c60b106b1078635f810977a6f9

PKG_SOURCE:=concord-linux-$(CONCORD_ARCH)-v$(CONCORD_VERSION).gz
PKG_SOURCE_URL:=https://github.com/flint-proxy/concord/releases/download/v$(CONCORD_VERSION)
PKG_HASH:=$(CONCORD_HASH_$(CONCORD_ARCH))

PKG_LICENSE:=GPL-3.0-or-later
PKG_MAINTAINER:=oviron <https://github.com/oviron>

# the released binary is static and stripped already
RSTRIP:=:
STRIP:=:

include $(INCLUDE_DIR)/package.mk

define Package/concord
  SECTION:=net
  CATEGORY:=Network
  TITLE:=A rule based proxy in Rust, in place of mihomo.
  URL:=https://github.com/flint-proxy/concord
  DEPENDS:=@(aarch64||x86_64) +ca-bundle +ip-full +kmod-inet-diag +kmod-tun
  PROVIDES:=mihomo
  ALTERNATIVES:=\
    400:/usr/bin/mihomo:/usr/libexec/concord
endef

define Package/concord/description
  A rule based proxy in Rust. It reads the same profile and takes the same command line as mihomo.
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	gzip -d -c $(DL_DIR)/$(PKG_SOURCE) > $(PKG_BUILD_DIR)/concord
endef

define Build/Compile
endef

define Package/concord/install
	$(INSTALL_DIR) $(1)/usr/libexec
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/concord $(1)/usr/libexec/concord
endef

$(eval $(call BuildPackage,concord))
