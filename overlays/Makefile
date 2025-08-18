# your kernel sources
STAGING_KERNEL_DIR ?= $(INSTALL_MOD_PATH)/lib/modules/$(KERNELRELEASE)/source/

# kernel output (if building out-of-tree)
KBUILD_OUTPUT ?= $(STAGING_KERNEL_DIR)

DTC_FLAGS := -@

# we have dtbos in arm and arm64 architecture, set the include paths
# to include both architectures.
KERNEL_INCLUDE = " \
    ${STAGING_KERNEL_DIR}/arch/arm/boot/dts/ \
    ${STAGING_KERNEL_DIR}/arch/arm64/boot/dts/*/ \
"

DTS_INCLUDES := $(patsubst %,-I%,$(dir $(wildcard $(KERNEL_INCLUDE))))

HOSTCC := gcc $(DTS_INCLUDES)

PWD := $(shell pwd)

dtb-y += aquila-am69_adapter_panel-cap-touch-10inch-dsi_overlay.dtbo
dtb-y += aquila-am69_adapter_panel-cap-touch-7inch-dsi_overlay.dtbo
dtb-y += aquila-am69_csi1-ov5640-27mhz_overlay.dtbo
dtb-y += aquila-am69_csi1-ov5640_overlay.dtbo
dtb-y += aquila-am69_csi2-ov5640-27mhz_overlay.dtbo
dtb-y += aquila-am69_csi2-ov5640_overlay.dtbo
dtb-y += aquila-am69_dsi-to-hdmi_overlay.dtbo
dtb-y += aquila-am69_dsi-to-lvds_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += aquila-am69_panel-cap-touch-10inch-dsi_overlay.dtbo
dtb-y += aquila-am69_panel-cap-touch-7inch-dsi_overlay.dtbo
dtb-y += aquila-am69_spi1_spidev_overlay.dtbo
dtb-y += aquila-am69_spi2_spidev_overlay.dtbo
dtb-y += verdin-am62_dsi-to-hdmi_overlay.dtbo
dtb-y += verdin-am62_dsi-to-lvds_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += verdin-am62_mezzanine_can.dtbo
dtb-y += verdin-am62_mezzanine_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += verdin-am62_mezzanine_panel-lvds-dual-channel-1080p_overlay.dtbo
dtb-y += verdin-am62_nau8822-btl_overlay.dtbo
dtb-y += verdin-am62_ov5640-27mhz_overlay.dtbo
dtb-y += verdin-am62_ov5640_overlay.dtbo
dtb-y += verdin-am62_panel-cap-touch-7inch-dsi_overlay.dtbo
dtb-y += verdin-am62_panel-cap-touch-10inch-dsi_overlay.dtbo
dtb-y += verdin-am62_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += verdin-am62_spidev_overlay.dtbo
dtb-y += verdin-am62_uart4-mcu_overlay.dtbo
dtb-y += verdin-am62p_dsi-to-hdmi_overlay.dtbo
dtb-y += verdin-am62p_dsi-to-lvds_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += verdin-am62p_mezzanine_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += verdin-am62p_mezzanine_panel-lvds-dual-channel-1080p_overlay.dtbo
dtb-y += verdin-am62p_nau8822-btl_overlay.dtbo
dtb-y += verdin-am62p_ov5640-27mhz_overlay.dtbo
dtb-y += verdin-am62p_ov5640_overlay.dtbo
dtb-y += verdin-am62p_panel-cap-touch-7inch-dsi_overlay.dtbo
dtb-y += verdin-am62p_panel-cap-touch-10inch-dsi_overlay.dtbo
dtb-y += verdin-am62p_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += verdin-am62p_spidev_overlay.dtbo
dtb-y += verdin-am62p_uart4-mcu_overlay.dtbo

targets += $(dtb-y)
always  := $(dtb-y)

# adopted to dtbo from scripts/Makefile.lib
$(obj)/%.dtbo: $(src)/%.dts $(DTC) FORCE
	$(call if_changed_dep,dtc,dtb)

all:
	make -C $(KBUILD_OUTPUT) M=$(PWD)

clean:
	make -C $(KBUILD_OUTPUT) M=$(PWD) clean
