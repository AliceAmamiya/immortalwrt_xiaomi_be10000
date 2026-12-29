include $(TOPDIR)/rules.mk

PKG_NAME:=immortal-mirror
PKG_VERSION:=1.0
PKG_RELEASE:=1
PKG_LICENSE:=MIT

include $(INCLUDE_DIR)/package.mk

define Package/immortal-mirror
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=Switch the apk feed mirror for ImmortalWrt
  PKGARCH:=all
endef

define Package/immortal-mirror/description
  Shell script to switch /etc/apk/repositories.d/distfeeds.list between
  the official ImmortalWrt downloads and its public mirrors.
endef

define Build/Compile
endef

define Package/immortal-mirror/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) ./files/immortal-mirror $(1)/usr/bin/immortal-mirror
endef

$(eval $(call BuildPackage,immortal-mirror))
