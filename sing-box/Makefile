#
# This is free software, licensed under the GNU General Public License v3.
# See /LICENSE for more information.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=sing-box
PKG_VERSION:=1.14.10
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/SagerNet/sing-box/tar.gz/v$(PKG_VERSION)?
PKG_HASH:=c7c296e8fd4dea034a05faf1e6b745bf7fb3575558fdf8c76924e9113a8b7056

PKG_LICENSE:=GPL-3.0-or-later
PKG_LICENSE_FILES:=LICENSE

PKG_BUILD_DEPENDS:=golang/host
PKG_BUILD_PARALLEL:=1
PKG_USE_MIPS16:=0
PKG_BUILD_FLAGS:=no-mips16

GO_PKG:=github.com/sagernet/sing-box
GO_PKG_BUILD_PKG:=$(GO_PKG)/cmd/sing-box
GO_PKG_LDFLAGS:=-checklinkname=0
GO_PKG_LDFLAGS_X:= \
	$(GO_PKG)/constant.Version=$(PKG_VERSION) \
	internal/godebug.defaultGODEBUG=multipathtcp=0

include $(INCLUDE_DIR)/package.mk
include $(TOPDIR)/feeds/packages/lang/golang/golang-package.mk

define Package/$(PKG_NAME)
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=Web Servers/Proxies
  TITLE:=The universal proxy platform.
  URL:=https://sing-box.sagernet.org
  DEPENDS:=$(GO_ARCH_DEPENDS) \
    +ca-bundle \
    +kmod-inet-diag \
    +kmod-netlink-diag \
    +kmod-nft-nat \
    +kmod-nft-queue \
    +kmod-tun
endef

define Package/$(PKG_NAME)/description
  Sing-box is a universal proxy platform which supports hysteria, SOCKS,
  Shadowsocks, ShadowTLS, Tor, trojan, VLess, VMess, WireGuard and so on.
endef

GO_PKG_TARGET_VARS:=$(filter-out CGO_ENABLED=%,$(GO_PKG_TARGET_VARS)) CGO_ENABLED=1

define Package/$(PKG_NAME)/config
  menu "Customizing build tags"
    depends on PACKAGE_sing-box

    config SING_BOX_BADLINKNAME
      bool "Enable go:linkname access to internal standard library functions"
      default y
      help
        Required because the Go standard library does not expose many low-level APIs needed by this project, 
        and reimplementing them externally is impractical.
        Used for kTLS (kernel TLS offload) and raw TLS record manipulation.

    config SING_BOX_TFOGO_CHECKLINKNAME0
      bool "Companion to badlinkname"
      default y
      help
        Go 1.23+ enforces go:linkname restrictions via the linker;
        this tag signals the build uses -checklinkname=0 to bypass that enforcement.

    config SING_BOX_WITH_ACME
      bool "Build with ACME TLS certificate issuer support"
      default n

    config SING_BOX_WITH_CCM
      bool "Build with Claude Code Multiplexer service support"
      default n

    config SING_BOX_WITH_CLASH_API
      bool "Build with Clash API support (EXPERIMENTAL!!!)"
      default y

    config SING_BOX_WITH_CLOUDFLARED
      bool "Build with Cloudflare Tunnel inbound support"
      default n

    config SING_BOX_WITH_DHCP
      bool "Build with DHCP support"
      default y

    config SING_BOX_WITH_GRPC
      bool "Build with standard gRPC support"
      default n
      help
        sing-box has better performance gun-lite gRPC built-in by default.
        This standard gRPC has better compatibility but poor performance.

    config SING_BOX_WITH_GVISOR
      bool "Build with gVisor support"
      default y

    config SING_BOX_WITH_OCM
      bool "Build with OpenAI Codex Multiplexer service support"
      default n

    config SING_BOX_WITH_QUIC
      bool "Build with QUIC support"
      default y
      help
        Required by HTTP3 DNS transports, Naive inbound,
        Hysteria inbound / outbound, and v2ray QUIC transport.

    config SING_BOX_WITH_TAILSCALE
      bool "Build with Tailscale support"
      default y

    config SING_BOX_WITH_UTLS
      bool "Build with uTLS support for TLS outbound"
      default y

    config SING_BOX_WITH_V2RAY_API
      bool "Build with V2Ray API support (EXPERIMENTAL!!!)"
      default n

    config SING_BOX_WITH_WIREGUARD
      bool "Build with WireGuard support"
      default y

  endmenu
endef

PKG_CONFIG_DEPENDS:= \
	CONFIG_SING_BOX_BADLINKNAME \
	CONFIG_SING_BOX_TFOGO_CHECKLINKNAME0 \
	CONFIG_SING_BOX_WITH_ACME \
	CONFIG_SING_BOX_WITH_CCM \
	CONFIG_SING_BOX_WITH_CLASH_API \
	CONFIG_SING_BOX_WITH_CLOUDFLARED \
	CONFIG_SING_BOX_WITH_DHCP \
	CONFIG_SING_BOX_WITH_GRPC \
	CONFIG_SING_BOX_WITH_GVISOR \
	CONFIG_SING_BOX_WITH_OCM \
	CONFIG_SING_BOX_WITH_QUIC \
	CONFIG_SING_BOX_WITH_TAILSCALE \
	CONFIG_SING_BOX_WITH_UTLS \
	CONFIG_SING_BOX_WITH_V2RAY_API \
	CONFIG_SING_BOX_WITH_WIREGUARD

GO_PKG_TAGS:=$(subst $(space),$(comma),$(strip \
	$(if $(CONFIG_SING_BOX_BADLINKNAME),badlinkname) \
	$(if $(CONFIG_SING_BOX_TFOGO_CHECKLINKNAME0),tfogo_checklinkname0) \
	$(if $(CONFIG_SING_BOX_WITH_ACME),with_acme) \
	$(if $(CONFIG_SING_BOX_WITH_CCM),with_ccm) \
	$(if $(CONFIG_SING_BOX_WITH_CLASH_API),with_clash_api) \
	$(if $(CONFIG_SING_BOX_WITH_CLOUDFLARED),with_cloudflared) \
	$(if $(CONFIG_SING_BOX_WITH_DHCP),with_dhcp) \
	$(if $(CONFIG_SING_BOX_WITH_GRPC),with_grpc) \
	$(if $(CONFIG_SING_BOX_WITH_GVISOR),with_gvisor) \
	$(if $(CONFIG_SING_BOX_WITH_OCM),with_ocm) \
	$(if $(CONFIG_SING_BOX_WITH_QUIC),with_quic) \
	$(if $(CONFIG_SING_BOX_WITH_TAILSCALE),with_tailscale) \
	$(if $(CONFIG_SING_BOX_WITH_UTLS),with_utls) \
	$(if $(CONFIG_SING_BOX_WITH_V2RAY_API),with_v2ray_api) \
	$(if $(CONFIG_SING_BOX_WITH_WIREGUARD),with_wireguard) \
))

define Package/$(PKG_NAME)/conffiles
/etc/config/sing-box
/etc/sing-box/
endef

define Package/$(PKG_NAME)/install
	$(call GoPackage/Package/Install/Bin,$(1))

	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/sing-box.init $(1)/etc/init.d/sing-box

	$(INSTALL_DIR) $(1)/etc/config
	$(INSTALL_CONF) ./files/sing-box.conf $(1)/etc/config/sing-box

	$(INSTALL_DIR) $(1)/etc/sing-box
	$(INSTALL_CONF) ./files/config.json.example $(1)/etc/sing-box/config.json.example

	$(INSTALL_DIR) $(1)/usr/share/sing-box

endef

$(eval $(call GoBinPackage,sing-box))
$(eval $(call BuildPackage,sing-box))
