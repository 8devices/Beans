#
# Custom ath10k firmware container for QCA9377 USB (beans), assembled from
# the raw qcacld-2.0 firmware components (athwlan.bin + otp.bin) with the
# ath10k-fwencoder tool from qca-swiss-army-knife, as described in
# https://lists.infradead.org/pipermail/ath10k/2018-May/011478.html
#
include $(TOPDIR)/rules.mk

PKG_NAME:=ath10k-firmware-qca9377-usb-custom
PKG_VERSION:=1.0
PKG_RELEASE:=1

PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-$(PKG_VERSION)

include $(INCLUDE_DIR)/package.mk

QCACLD_FW_DIR:=$(PKG_BUILD_DIR)/usb

define Package/ath10k-firmware-qca9377-usb-custom
  SECTION:=firmware
  CATEGORY:=Firmware
  TITLE:=ath10k QCA9377 USB firmware built from qcacld blobs
  CONFLICTS:=ath10k-firmware-qca9377
  DEPENDS:=+ath10k-board-qca9377
endef

define Package/ath10k-firmware-qca9377-usb-custom/description
  Alternative ath10k firmware-usb-5.bin container for the QCA9377 USB
  bean modules.  Wraps the raw qcacld-2.0 athwlan.bin and otp.bin into
  an ath10k FW API 5 container (WMI/HTT op version TLV,
  ignore-otp-result) using ath10k-fwencoder from qca-swiss-army-knife.
  Use instead of the default ath10k-firmware-qca9377 package.
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	$(CP) ./src/* $(PKG_BUILD_DIR)/
endef

define Build/Compile
	cd $(PKG_BUILD_DIR) && python3 ./ath10k-fwencoder --create \
		--otp=$(QCACLD_FW_DIR)/otp.bin \
		--firmware=$(QCACLD_FW_DIR)/athwlan.bin \
		--set-wmi-op-version=tlv \
		--set-htt-op-version=tlv \
		--set-fw-api=5 \
		--features=ignore-otp-result \
		--firmware-version=WLAN.TF.1.1.1-qcacld-custom
endef

define Package/ath10k-firmware-qca9377-usb-custom/install
	$(INSTALL_DIR) $(1)/lib/firmware/ath10k/QCA9377/hw1.0
	$(INSTALL_DIR) $(1)/lib/firmware/ath10k/QCA9377/hw1.1
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/firmware-5.bin \
		$(1)/lib/firmware/ath10k/QCA9377/hw1.0/firmware-usb-5.bin
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/firmware-5.bin \
		$(1)/lib/firmware/ath10k/QCA9377/hw1.1/firmware-usb-5.bin
endef

$(eval $(call BuildPackage,ath10k-firmware-qca9377-usb-custom))
