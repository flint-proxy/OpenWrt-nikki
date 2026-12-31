include $(TOPDIR)/rules.mk

PKG_NAME:=mihomo-flint
PKG_VERSION:=1.19.36.5
PKG_RELEASE:=1

MIHOMO_VERSION:=1.19.36-flint.5
MIHOMO_HASH_arm64:=1baa695b584559d812143ac6044e903ecb947c0672660837a051020a3bfa2713
MIHOMO_HASH_amd64-compatible:=e6e7fdd7edc633712704ef61b90af1e63ea8d0998e7db215e394f1871ed9be4a
MIHOMO_HASH_armv7:=97c05f7f9b158c1969b65128225d99ffbfa975370981eb682164b90973578ef2
MIHOMO_HASH_mipsle-softfloat:=9fcd2000d0adba21c8bcb2dd4370b8252fbe7988495997c67a503cfc6e6705c1
MIHOMO_HASH_mips-softfloat:=7fffbce4c909cdbcfc67858f795e24bf01d5ad7087c768b03bdf703206255c70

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
