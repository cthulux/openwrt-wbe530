include $(TOPDIR)/rules.mk

PKG_NAME:=ath12k-firmware-wbe530
PKG_RELEASE:=1

PKG_LICENSE:=Proprietary
PKG_LICENSE_FILES:=LICENSE

include $(INCLUDE_DIR)/package.mk

RSTRIP:=:
STRIP:=:

define Package/ath12k-firmware-wbe530
  SECTION:=firmware
  CATEGORY:=Firmware
  TITLE:=Custom ath12k firmware and BDF for Zyxel WBE530
  DEPENDS:=+kmod-ath12k
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
endef

define Build/Compile
endef

define Package/ath12k-firmware-wbe530/install
	# Instalar archivos para el chip AHB (2.4GHz)
	$(INSTALL_DIR) $(1)/lib/firmware/ath12k/IPQ5332/hw1.0/
	$(INSTALL_DATA) \
		$(CURDIR)/src/IPQ5332/hw1.0/* \
		$(1)/lib/firmware/ath12k/IPQ5332/hw1.0/

	# Instalar archivos para el chip PCIe (5/6GHz)
	$(INSTALL_DIR) $(1)/lib/firmware/ath12k/QCN9274/hw2.0/
	$(INSTALL_DATA) \
		$(CURDIR)/src/QCN9274/hw2.0/* \
		$(1)/lib/firmware/ath12k/QCN9274/hw2.0/
endef

$(eval $(call BuildPackage,ath12k-firmware-wbe530))
