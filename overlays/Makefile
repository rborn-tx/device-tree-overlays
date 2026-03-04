# your kernel sources
STAGING_KERNEL_DIR ?= $(INSTALL_MOD_PATH)/lib/modules/$(KERNELRELEASE)/source/

# kernel output (if building out-of-tree)
KBUILD_OUTPUT ?= $(STAGING_KERNEL_DIR)

DTC_FLAGS := -@

# we have dtbos in arm and arm64 architecture, set the include paths
# to include both architectures.
KERNEL_INCLUDE = " \
    ${STAGING_KERNEL_DIR}/arch/arm/boot/dts/ \
    ${STAGING_KERNEL_DIR}/arch/arm/boot/dts/nxp/imx/ \
    ${STAGING_KERNEL_DIR}/arch/arm64/boot/dts/*/ \
"

DTS_INCLUDES := $(patsubst %,-I%,$(dir $(wildcard $(KERNEL_INCLUDE))))

HOSTCC := gcc $(DTS_INCLUDES)

PWD := $(shell pwd)

dtb-y += apalis-imx6_adv7280_overlay.dtbo
dtb-y += apalis-imx6_hdmi_overlay.dtbo
dtb-y += apalis-imx6_nau8822-btl_overlay.dtbo
dtb-y += apalis-imx6_ov5640-v11a_overlay.dtbo
dtb-y += apalis-imx6_ov5640-27mhz_overlay.dtbo
dtb-y += apalis-imx6_ov5640_overlay.dtbo
dtb-y += apalis-imx6_panel-cap-touch-7inch_overlay.dtbo
dtb-y += apalis-imx6_panel-cap-touch-10inch_overlay.dtbo
dtb-y += apalis-imx6_panel-edt-5.7inch_overlay.dtbo
dtb-y += apalis-imx6_panel-edt-7inch_overlay.dtbo
dtb-y += apalis-imx6_panel-res-touch-7inch_overlay.dtbo
dtb-y += apalis-imx6_spi1_spidev_overlay.dtbo
dtb-y += apalis-imx6_spi2_spidev_overlay.dtbo
dtb-y += apalis-imx6_tc358743_overlay.dtbo
dtb-y += apalis-imx6_vga-640x480_overlay.dtbo
dtb-y += apalis-imx8_spi1_spidev_overlay.dtbo
dtb-y += apalis-imx8_spi2_spidev_overlay.dtbo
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
dtb-y += colibri-imx6_hdmi_overlay.dtbo
dtb-y += colibri-imx6_panel-cap-touch-7inch_adapter_overlay.dtbo
dtb-y += colibri-imx6_panel-cap-touch-7inch_overlay.dtbo
dtb-y += colibri-imx6_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += colibri-imx6_panel-res-touch-7inch_overlay.dtbo
dtb-y += colibri-imx6_spidev_overlay.dtbo
dtb-y += colibri-imx6_vga-640x480_overlay.dtbo
dtb-y += colibri-imx6ull_panel-cap-touch-7inch_adapter_overlay.dtbo
dtb-y += colibri-imx6ull_panel-cap-touch-7inch_overlay.dtbo
dtb-y += colibri-imx6ull_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += colibri-imx6ull_panel-res-touch-7inch_overlay.dtbo
dtb-y += colibri-imx6ull_spidev_overlay.dtbo
dtb-y += colibri-imx6ull_vga-640x480_overlay.dtbo
dtb-y += colibri-imx7_panel-cap-touch-7inch_overlay.dtbo
dtb-y += colibri-imx7_panel-cap-touch-7inch_adapter_overlay.dtbo
dtb-y += colibri-imx7_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += colibri-imx7_panel-res-touch-7inch_overlay.dtbo
dtb-y += colibri-imx7_spidev_overlay.dtbo
dtb-y += colibri-imx7_vga-640x480_overlay.dtbo
dtb-y += colibri-imx8x_hmp_overlay.dtbo
dtb-y += toradex-smarc-imx8mp_csi0-ov5640-27mhz_overlay.dtbo
dtb-y += toradex-smarc-imx8mp_csi1-ov5640-27mhz_overlay.dtbo
dtb-y += toradex-smarc-imx8mp_csi0-ov5640_overlay.dtbo
dtb-y += toradex-smarc-imx8mp_csi1-ov5640_overlay.dtbo
dtb-y += toradex-smarc-imx8mp_dsi-to-hdmi_overlay.dtbo
dtb-y += toradex-smarc-imx8mp_panel-cap-touch-10inch-dsi_overlay.dtbo
dtb-y += toradex-smarc-imx8mp_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += toradex-smarc-imx8mp_panel-cap-touch-7inch-dsi_overlay.dtbo
dtb-y += toradex-smarc-imx8mp_spi0-cs0_spidev_overlay.dtbo
dtb-y += toradex-smarc-imx8mp_spi0-cs1_spidev_overlay.dtbo
dtb-y += toradex-smarc-imx8mp_spi1-cs0_spidev_overlay.dtbo
dtb-y += toradex-smarc-imx8mp_spi1-cs1_spidev_overlay.dtbo
dtb-y += toradex-smarc-imx95_reserve-cm7-uart_overlay.dtbo
dtb-y += toradex-smarc-imx95_spi0-cs0_spidev_overlay.dtbo
dtb-y += toradex-smarc-imx95_spi0-cs1_spidev_overlay.dtbo
dtb-y += toradex-smarc-imx95_spi1-cs0_spidev_overlay.dtbo
dtb-y += toradex-smarc-imx95_spi1-cs1_spidev_overlay.dtbo
dtb-y += verdin-am62_dsi-to-hdmi_overlay.dtbo
dtb-y += verdin-am62_dsi-to-lvds_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += verdin-am62_nau8822-btl_overlay.dtbo
dtb-y += verdin-am62_ov5640-27mhz_overlay.dtbo
dtb-y += verdin-am62_ov5640_overlay.dtbo
dtb-y += verdin-am62_panel-cap-touch-7inch-dsi_overlay.dtbo
dtb-y += verdin-am62_panel-cap-touch-10inch-dsi_overlay.dtbo
dtb-y += verdin-am62_spidev_overlay.dtbo
dtb-y += verdin-am62p_nau8822-btl_overlay.dtbo
dtb-y += verdin-am62p_ov5640-27mhz_overlay.dtbo
dtb-y += verdin-am62p_ov5640_overlay.dtbo
dtb-y += verdin-am62p_spidev_overlay.dtbo
dtb-y += verdin-imx8mm_dsi-to-hdmi_overlay.dtbo
dtb-y += verdin-imx8mm_dsi-to-lvds_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += verdin-imx8mm_hmp_overlay.dtbo
dtb-y += verdin-imx8mm_nau8822-btl_overlay.dtbo
dtb-y += verdin-imx8mm_ov5640-27mhz_overlay.dtbo
dtb-y += verdin-imx8mm_ov5640_overlay.dtbo
dtb-y += verdin-imx8mm_panel-cap-touch-7inch-dsi_overlay.dtbo
dtb-y += verdin-imx8mm_panel-cap-touch-10inch-dsi_overlay.dtbo
dtb-y += verdin-imx8mm_spidev_overlay.dtbo
dtb-y += verdin-imx8mp_dsi-to-hdmi_overlay.dtbo
dtb-y += verdin-imx8mp_dsi-to-lvds_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += verdin-imx8mp_nau8822-btl_overlay.dtbo
dtb-y += verdin-imx8mp_ov5640-27mhz_overlay.dtbo
dtb-y += verdin-imx8mp_ov5640_overlay.dtbo
dtb-y += verdin-imx8mp_panel-cap-touch-7inch-dsi_overlay.dtbo
dtb-y += verdin-imx8mp_panel-cap-touch-10inch-dsi_overlay.dtbo
dtb-y += verdin-imx8mp_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += verdin-imx8mp_spidev_overlay.dtbo

targets += $(dtb-y)
always  := $(dtb-y)

# adopted to dtbo from scripts/Makefile.lib
$(obj)/%.dtbo: $(src)/%.dts $(DTC) FORCE
	$(call if_changed_dep,dtc,dtb)

all:
	make -C $(KBUILD_OUTPUT) M=$(PWD)

clean:
	make -C $(KBUILD_OUTPUT) M=$(PWD) clean
