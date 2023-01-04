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
dtb-y += apalis-imx8_mezzanine_ov5640_overlay.dtbo
dtb-y += apalis-imx8_mezzanine_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += apalis-imx8_ov5640_overlay.dtbo
dtb-y += apalis-imx8_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += apalis-imx8_panel-lvds-dual-channel-1080p_overlay.dtbo
dtb-y += apalis-imx8_resistive-touch_overlay.dtbo
dtb-y += apalis-imx8_spi1_spidev_overlay.dtbo
dtb-y += apalis-imx8_spi2_spidev_overlay.dtbo
dtb-y += colibri-imx8x_ad7879_overlay.dtbo
dtb-y += colibri-imx8x_atmel-mxt-adapter_overlay.dtbo
dtb-y += colibri-imx8x_atmel-mxt-connector_overlay.dtbo
dtb-y += colibri-imx8x_disable-cm40-uart_overlay.dtbo
dtb-y += colibri-imx8x_display-lcdif_overlay.dtbo
dtb-y += colibri-imx8x_dsihdmi_overlay.dtbo
dtb-y += colibri-imx8x-eval_spidev_overlay.dtbo
dtb-y += colibri-imx8x_ov5640_overlay.dtbo
dtb-y += colibri-imx8x_parallel-rgb-lvds_overlay.dtbo
dtb-y += colibri-imx8x_parallel-rgb_overlay.dtbo
dtb-y += display-dpi-lt170410_overlay.dtbo
dtb-y += display-edt5.7_overlay.dtbo
dtb-y += display-edt7_overlay.dtbo
dtb-y += display-fullhd-imx6_overlay.dtbo
dtb-y += display-fullhd_overlay.dtbo
dtb-y += display-lt161010_overlay.dtbo
dtb-y += display-lt170410_overlay.dtbo
dtb-y += display-vga_overlay.dtbo
dtb-y += verdin-imx8mm_20mhz_can1.dtbo
dtb-y += verdin-imx8mm_disable_can1.dtbo
dtb-y += verdin-imx8mm_dsi-to-hdmi_overlay.dtbo
dtb-y += verdin-imx8mm_dsi-to-lvds_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += verdin-imx8mm_hmp_overlay.dtbo
dtb-y += verdin-imx8mm_nau8822-btl_overlay.dtbo
dtb-y += verdin-imx8mm_ov5640_overlay.dtbo
dtb-y += verdin-imx8mm_spidev_overlay.dtbo
dtb-y += verdin-imx8mp_dsi-to-hdmi_overlay.dtbo
dtb-y += verdin-imx8mp_dsi-to-lvds_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += verdin-imx8mp_dsi-to-lvds_panel-lvds-dual-channel-1080p_overlay.dtbo
dtb-y += verdin-imx8mp_hdmi_overlay.dtbo
dtb-y += verdin-imx8mp_mezzanine_ov5640-alt-jumpers_overlay.dtbo
dtb-y += verdin-imx8mp_mezzanine_ov5640-default-jumpers_overlay.dtbo
dtb-y += verdin-imx8mp_mezzanine_panel-cap-touch-10inch-lvds_overlay.dtbo
dtb-y += verdin-imx8mp_mezzanine_panel-lvds-dual-channel-1080p_overlay.dtbo
dtb-y += verdin-imx8mp_nau8822-btl_overlay.dtbo
dtb-y += verdin-imx8mp_ov5640_overlay.dtbo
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
