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

dtb-y += apalis-imx8_ar0521_overlay.dtbo
dtb-y += apalis-imx8_hdmi_overlay.dtbo
dtb-y += apalis-imx8_mezzanine_can_overlay.dtbo
dtb-y += apalis-imx8_mezzanine_ov5640-27mhz_overlay.dtbo
dtb-y += apalis-imx8_mezzanine_ov5640_overlay.dtbo
dtb-y += apalis-imx8_mezzanine_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += apalis-imx8_nau8822-btl_overlay.dtbo
dtb-y += apalis-imx8_ov5640-27mhz_overlay.dtbo
dtb-y += apalis-imx8_ov5640_overlay.dtbo
dtb-y += apalis-imx8_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += apalis-imx8_panel-lvds-dual-channel-1080p_overlay.dtbo
dtb-y += apalis-imx8_resistive-touch_overlay.dtbo
dtb-y += apalis-imx8_spi1_spidev_overlay.dtbo
dtb-y += apalis-imx8_spi2_spidev_overlay.dtbo
dtb-y += aquila-imx95_adapter_panel-cap-touch-10inch-dsi_overlay.dtbo
dtb-y += aquila-imx95_adapter_panel-cap-touch-7inch-dsi_overlay.dtbo
dtb-y += aquila-imx95_csi1-ov5640-27mhz_overlay.dtbo
dtb-y += aquila-imx95_csi1-ov5640_overlay.dtbo
dtb-y += aquila-imx95_csi2-ov5640-27mhz_overlay.dtbo
dtb-y += aquila-imx95_csi2-ov5640_overlay.dtbo
dtb-y += aquila-imx95_dsi-to-hdmi_overlay.dtbo
dtb-y += aquila-imx95_dsi-to-lvds_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += aquila-imx95_panel-cap-touch-10inch-dsi_overlay.dtbo
dtb-y += aquila-imx95_panel-cap-touch-7inch-dsi_overlay.dtbo
dtb-y += aquila-imx95_reserve-cm7-uart_overlay.dtbo
dtb-y += aquila-imx95_spi1_spidev_overlay.dtbo
dtb-y += aquila-imx95_spi2_spidev_overlay.dtbo
dtb-y += colibri-imx8x_disable-cm40-uart_overlay.dtbo
dtb-y += colibri-imx8x_dsihdmi_overlay.dtbo
dtb-y += colibri-imx8x_hmp_overlay.dtbo
dtb-y += colibri-imx8x_ov5640_overlay.dtbo
dtb-y += colibri-imx8x_panel-cap-touch-7inch_overlay.dtbo
dtb-y += colibri-imx8x_panel-cap-touch-7inch_adapter_overlay.dtbo
dtb-y += colibri-imx8x_panel-res-touch-7inch_overlay.dtbo
dtb-y += colibri-imx8x_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += colibri-imx8x_vga-640x480_overlay.dtbo
dtb-y += colibri-imx8x_spidev_overlay.dtbo
dtb-y += lino-imx93_panel-cap-touch-7inch-dsi_overlay.dtbo
dtb-y += lino-imx93_panel-cap-touch-10inch-dsi_overlay.dtbo
dtb-y += lino-imx93_dsi-to-hdmi_overlay.dtbo
dtb-y += lino-imx93_dsi-to-lvds_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += lino-imx93_ov5640_overlay.dtbo
dtb-y += lino-imx93_ov5640-27mhz_overlay.dtbo
dtb-y += lino-imx93_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += lino-imx93_spi1_spidev_overlay.dtbo
dtb-y += lino-imx93_spi2_spidev_overlay.dtbo
dtb-y += toradex-osm-imx93_adapter_panel-cap-touch-7inch-dsi_overlay.dtbo
dtb-y += toradex-osm-imx93_adapter_panel-cap-touch-10inch-dsi_overlay.dtbo
dtb-y += toradex-osm-imx93_dsi-to-hdmi_overlay.dtbo
dtb-y += toradex-osm-imx93_dsi-to-lvds_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += toradex-osm-imx93_ov5640_overlay.dtbo
dtb-y += toradex-osm-imx93_ov5640-27mhz_overlay.dtbo
dtb-y += toradex-osm-imx93_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += toradex-osm-imx93_spia_spidev_overlay.dtbo
dtb-y += toradex-osm-imx93_spib_spidev_overlay.dtbo
dtb-y += toradex-smarc-imx8mp_csi0-ov5640-27mhz_overlay.dtbo
dtb-y += toradex-smarc-imx8mp_csi0-ov5640_overlay.dtbo
dtb-y += toradex-smarc-imx8mp_csi1-ov5640-27mhz_overlay.dtbo
dtb-y += toradex-smarc-imx8mp_csi1-ov5640_overlay.dtbo
dtb-y += toradex-smarc-imx8mp_dsi-to-hdmi_overlay.dtbo
dtb-y += toradex-smarc-imx8mp_panel-cap-touch-10inch-dsi_overlay.dtbo
dtb-y += toradex-smarc-imx8mp_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += toradex-smarc-imx8mp_panel-cap-touch-7inch-dsi_overlay.dtbo
dtb-y += toradex-smarc-imx8mp_panel-lvds-dual-channel-1080p_overlay.dtbo
dtb-y += toradex-smarc-imx8mp_spi0-cs0_spidev_overlay.dtbo
dtb-y += toradex-smarc-imx8mp_spi0-cs1_spidev_overlay.dtbo
dtb-y += toradex-smarc-imx8mp_spi1-cs0_spidev_overlay.dtbo
dtb-y += toradex-smarc-imx8mp_spi1-cs1_spidev_overlay.dtbo
dtb-y += toradex-smarc-imx95_csi0-ov5640-27mhz_overlay.dtbo
dtb-y += toradex-smarc-imx95_csi0-ov5640_overlay.dtbo
dtb-y += toradex-smarc-imx95_csi1-ov5640-27mhz_overlay.dtbo
dtb-y += toradex-smarc-imx95_csi1-ov5640_overlay.dtbo
dtb-y += toradex-smarc-imx95-v1-0_csi1-ov5640-27mhz_overlay.dtbo
dtb-y += toradex-smarc-imx95-v1-0_csi1-ov5640_overlay.dtbo
dtb-y += toradex-smarc-imx95_dsi-to-hdmi_overlay.dtbo
dtb-y += toradex-smarc-imx95_panel-cap-touch-10inch-dsi_overlay.dtbo
dtb-y += toradex-smarc-imx95_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += toradex-smarc-imx95_panel-lvds-dual-channel-1080p_overlay.dtbo
dtb-y += toradex-smarc-imx95_spi0-cs0_spidev_overlay.dtbo
dtb-y += toradex-smarc-imx95_spi0-cs1_spidev_overlay.dtbo
dtb-y += toradex-smarc-imx95_spi1-cs0_spidev_overlay.dtbo
dtb-y += toradex-smarc-imx95_spi1-cs1_spidev_overlay.dtbo
dtb-y += toradex-smarc-imx95_panel-edp-142mhz_overlay.dtbo
dtb-y += toradex-smarc-imx95_reserve-cm7-uart_overlay.dtbo
dtb-y += verdin-imx8mm_20mhz_can1.dtbo
dtb-y += verdin-imx8mm_disable_can1.dtbo
dtb-y += verdin-imx8mm_dsi-to-hdmi_overlay.dtbo
dtb-y += verdin-imx8mm_dsi-to-lvds_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += verdin-imx8mm_hmp_overlay.dtbo
dtb-y += verdin-imx8mm_nau8822-btl_overlay.dtbo
dtb-y += verdin-imx8mm_ov5640_overlay.dtbo
dtb-y += verdin-imx8mm_panel-cap-touch-7inch-dsi_overlay.dtbo
dtb-y += verdin-imx8mm_panel-cap-touch-10inch-dsi_overlay.dtbo
dtb-y += verdin-imx8mm_spidev_overlay.dtbo
dtb-y += verdin-imx8mp_dsi-to-hdmi_overlay.dtbo
dtb-y += verdin-imx8mp_dsi-to-lvds_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += verdin-imx8mp_dsi-to-lvds_panel-lvds-dual-channel-1080p_overlay.dtbo
dtb-y += verdin-imx8mp_hdmi_overlay.dtbo
dtb-y += verdin-imx8mp_hmp_overlay.dtbo
dtb-y += verdin-imx8mp_mezzanine_ov5640-27mhz-alt-jumpers_overlay.dtbo
dtb-y += verdin-imx8mp_mezzanine_ov5640-27mhz-default-jumpers_overlay.dtbo
dtb-y += verdin-imx8mp_mezzanine_ov5640-alt-jumpers_overlay.dtbo
dtb-y += verdin-imx8mp_mezzanine_ov5640-default-jumpers_overlay.dtbo
dtb-y += verdin-imx8mp_mezzanine_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += verdin-imx8mp_mezzanine_panel-lvds-dual-channel-1080p_overlay.dtbo
dtb-y += verdin-imx8mp_nau8822-btl_overlay.dtbo
dtb-y += verdin-imx8mp_ov5640-27mhz_overlay.dtbo
dtb-y += verdin-imx8mp_ov5640_overlay.dtbo
dtb-y += verdin-imx8mp_panel-cap-touch-7inch-dsi_overlay.dtbo
dtb-y += verdin-imx8mp_panel-cap-touch-10inch-dsi_overlay.dtbo
dtb-y += verdin-imx8mp_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += verdin-imx8mp_spidev_overlay.dtbo
dtb-y += verdin-imx95_dsi-to-hdmi_overlay.dtbo
dtb-y += verdin-imx95_dsi-to-lvds_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += verdin-imx95_mezzanine_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += verdin-imx95_mezzanine_panel-lvds-dual-channel-1080p_overlay.dtbo
dtb-y += verdin-imx95_nau8822-btl_overlay.dtbo
dtb-y += verdin-imx95_ov5640-27mhz_overlay.dtbo
dtb-y += verdin-imx95_ov5640_overlay.dtbo
dtb-y += verdin-imx95_panel-cap-touch-7inch-dsi_overlay.dtbo
dtb-y += verdin-imx95_panel-cap-touch-10inch-dsi_overlay.dtbo
dtb-y += verdin-imx95_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += verdin-imx95_reserve-cm7-uart_overlay.dtbo
dtb-y += verdin-imx95_spidev_overlay.dtbo

targets += $(dtb-y)
always  := $(dtb-y)

# adopted to dtbo from scripts/Makefile.lib
$(obj)/%.dtbo: $(src)/%.dts $(DTC) FORCE
	$(call if_changed_dep,dtc,dtb)

all:
	make -C $(KBUILD_OUTPUT) M=$(PWD)

clean:
	make -C $(KBUILD_OUTPUT) M=$(PWD) clean
