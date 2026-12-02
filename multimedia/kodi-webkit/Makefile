include $(TOPDIR)/rules.mk

PKG_NAME:=kodi-webkit
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/dangowrt/kodi-webkit.git
PKG_SOURCE_DATE:=2026-12-02
PKG_SOURCE_VERSION:=6d06722553a5aa2a06e8c2f67dc08c7486f82a10
PKG_MIRROR_HASH:=b7acf51adf35bfa20330f75fd74e7a69cd736b33efe322f6830e77c71c897bec

PKG_LICENSE:=GPL-2.0-or-later
PKG_LICENSE_FILES:=LICENSE
PKG_MAINTAINER:=Daniel Golle <daniel@makrotopia.org>

PKG_BUILD_DEPENDS:=wayland/host

include $(INCLUDE_DIR)/package.mk

define Package/kodi-webkit
  SECTION:=multimedia
  CATEGORY:=Multimedia
  TITLE:=WPE WebKit client for Kodi web apps
  URL:=https://github.com/dangowrt/kodi-webkit
  DEPENDS:=+libwpewebkit +libgio-gnutls +libgst1audio +libgst1video +libgst1allocators \
	+bubblewrap +xdg-dbus-proxy +USE_MUSL:gcompat +kmod-dma-buf-heap-system
endef

define Package/kodi-webkit/description
 kodi-webview, the program Kodi starts to show web app add-ons. It runs
 as a Wayland client of Kodi and drives one WPE WebKit view per web app
 over Kodi's kodi_web_v1 protocol, the compiler that turns Adblock Plus
 filter lists into WebKit content filters, a GStreamer audio sink that
 plays the pages' audio through Kodi's audio engine, and a GStreamer
 video sink that shows the pages' video on Kodi's video plane.
endef

MAKE_FLAGS += \
	PKG_CONFIG="$(PKG_CONFIG)" \
	WAYLAND_SCANNER="$(STAGING_DIR_HOSTPKG)/bin/wayland-scanner" \
	$(if $(CONFIG_USE_MUSL),WIDEVINE_PRELOAD=/lib/libgcompat-ifunc.so.0)

define Package/kodi-webkit/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/kodi-webview $(1)/usr/bin/
	$(INSTALL_DIR) $(1)/usr/libexec
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/kodi-webview-filter $(1)/usr/libexec/
	$(INSTALL_DIR) $(1)/usr/lib/gstreamer-1.0
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/libgstkodiaudiosink.so $(1)/usr/lib/gstreamer-1.0/
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/libgstkodivideosink.so $(1)/usr/lib/gstreamer-1.0/
	$(INSTALL_DIR) $(1)/usr/share/kodi-webkit/scripts
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/scripts/*.js $(1)/usr/share/kodi-webkit/scripts/
endef

$(eval $(call BuildPackage,kodi-webkit))
