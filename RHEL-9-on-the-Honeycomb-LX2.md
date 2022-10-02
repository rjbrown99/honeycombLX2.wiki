
The following kernel options were required to be enabled on a default RHEL 9 kernel for full hardware support. Tested with 5.14.0-70.26.1. Note that other options are necessary (CONFIG_PHYLINK and CONFIG_PHYLIB for two examples) but in the case of RHEL they were enabled by default.

Here is both the 'make menuconfig' path to the options as well as what actually is turned on in the config file. The letter in parenthesis below (e) is the hotkey to use in the visual menu to jump right to that config item. IE in the Device Drivers menu, hit "B" to jump right to "Bus Devices".

- Platform Selection -> ARMv8 based Freescale Layerscape SoC family -> enable
  - Enables ARCH_LAYERSCAPE
- Device Drivers -> Bus Devices (b) -> QorIQ DPAA2 fsl-mc bus driver (q) -> enable
  - Enables CONFIG_FSL_MC_BUS
- Device Drivers -> Bus Devices (b) -> Management Complex (MC) userspace support -> enable (appears after the option above is enabled)
  - Enables CONFIG_FSL_MC_UAPI_SUPPORT
- Device Drivers -> Network device support (e) -> Ethernet driver support (e) -> Freescale DPAA2 Ethernet -> enable
  - Enables CONFIG_FSL_DPAA2_ETH
- Device Drivers -> Network device support (e) -> PHY Device support and infrastructure (p) -> SFP cage support -> enable
  - Enables SFP
- Device Drivers -> EDAC (Error Detection And Correction) reporting (e) -> Freescale Layerscape DDR -> enable
  - Enables CONFIG_EDAC_LAYERSCAPE
- Device Drivers -> IOMMU Hardware Support (i) -> Default to disabling bypass on ARM SMMU v1 and v2 -> enable
  - Enables CONFIG_ARM_SMMU_DISABLE_BYPASS_BY_DEFAULT
- Device Drivers -> SOC (System On Chip) Specific Drivers (s) -> NXP/Freescale QorIQ SoC drivers -> QorIQ DPAA2 DPIO driver -> enable
  - Enables CONFIG_FSL_MC_DPIO
- Cryptographic API (c) -> Hardware crypto devices (a) -> QorIQ DPAA2 CAAM (DPSECI) driver (q) -> enable
  - Enables CONFIG_CRYPTO_DEV_FSL_DPAA2_CAAM

Not entirely sure yet about the EDAC option, that did not appear to enable EDAC support on the board.