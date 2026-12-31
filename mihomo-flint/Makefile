include $(TOPDIR)/rules.mk

PKG_NAME:=mihomo-flint
PKG_VERSION:=1.19.36.4
PKG_RELEASE:=1

MIHOMO_VERSION:=1.19.36-flint.4
MIHOMO_HASH_arm64:=815a780bf918ecac3022c8697ff7dd2ae5f312fb60e99510a333efa425e9d573
MIHOMO_HASH_amd64-compatible:=54c40219a341c638d78e31c6d30f7b69b6d3a5425c37cf2d7031e975d88d4cbe
MIHOMO_HASH_armv7:=1f2ecbd21335472db9fb4ab693ca8463062fe57a5ef07d7cb751a45cfc4bd5f4
MIHOMO_HASH_mipsle-softfloat:=97a2a69ae579fd82af46697efb86e6b9a8a2e3e515faa1774f4e02511fd74c29
MIHOMO_HASH_mips-softfloat:=c8dbfe1c7b47a84ad2df55226866f9348c826915381189b0fd971057ebaa20e1

ifeq ($(ARCH),aarch64)
  MIHOMO_ARCH:=arm64
else ifeq ($(ARCH),x86_64)
  MIHOMO_ARCH:=amd64-compatible
else ifeq ($(ARCH),mipsel)
  MIHOMO_ARCH:=mipsle-softfloat
else ifeq ($(ARCH),mips)
  MIHOMO_ARCH:=mips-softfloat
else ifneq ($(findstring vfpv,$(ARCH_PACKAGES)),)
  MIHOMO_ARCH:=armv7
endif

PKG_SOURCE:=mihomo-linux-$(MIHOMO_ARCH)-v$(MIHOMO_VERSION).gz
PKG_SOURCE_URL:=https://github.com/flint-proxy/mihomo/releases/download/v$(MIHOMO_VERSION)
PKG_HASH:=$(MIHOMO_HASH_$(MIHOMO_ARCH))

PKG_LICENSE:=GPL-3.0-or-later
PKG_MAINTAINER:=oviron <https://github.com/oviron>

# the released binary is static and stripped already
RSTRIP:=:
STRIP:=:

include $(INCLUDE_DIR)/package.mk

define Package/mihomo-flint
  SECTION:=net
  CATEGORY:=Network
  TITLE:=mihomo with current browser fingerprints.
  URL:=https://github.com/flint-proxy/mihomo
  DEPENDS:=@(aarch64||x86_64||mipsel||mips||arm) +ca-bundle +ip-full +kmod-inet-diag +kmod-tun
  PROVIDES:=mihomo
  ALTERNATIVES:=\
    350:/usr/bin/mihomo:/usr/libexec/mihomo-flint
endef

define Package/mihomo-flint/description
  mihomo with the TLS fingerprints of current browsers and fixes for Xray-core servers.
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	gzip -d -c $(DL_DIR)/$(PKG_SOURCE) > $(PKG_BUILD_DIR)/mihomo
endef

define Build/Compile
endef

define Package/mihomo-flint/install
	$(INSTALL_DIR) $(1)/usr/libexec
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/mihomo $(1)/usr/libexec/mihomo-flint
endef

$(eval $(call BuildPackage,mihomo-flint))
