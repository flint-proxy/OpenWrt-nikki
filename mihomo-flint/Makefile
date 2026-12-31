include $(TOPDIR)/rules.mk

PKG_NAME:=mihomo-flint
PKG_VERSION:=1.19.36.3
PKG_RELEASE:=1

MIHOMO_VERSION:=1.19.36-flint.3
MIHOMO_HASH_arm64:=d456267818d85af8986cf121c2a50e75df43b045703acd6a1e729809736f82f0
MIHOMO_HASH_amd64-compatible:=2888822284d75030aa23269992d99d90a0a88ff7ede807972db8d6f14e08e1d6
MIHOMO_HASH_armv7:=3161f57559962de3e517202b196522394211e32965fbc2483cdef68eb3170c55
MIHOMO_HASH_mipsle-softfloat:=8f191949b14a2ed8553975a918534cce1aa71d24051d78252cd6249fe4856327
MIHOMO_HASH_mips-softfloat:=7fd924c4e18950bdb7342e71c9a397efe85b2a3b6379f6240f26ba3f564941d0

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
PKG_SOURCE_URL:=https://github.com/oviron/mihomo/releases/download/v$(MIHOMO_VERSION)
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
  URL:=https://github.com/oviron/mihomo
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
