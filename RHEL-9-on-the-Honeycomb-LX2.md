
The following kernel options were required to be enabled on a default RHEL 9 kernel for full hardware support. Tested with 5.14.0-70.17.1. Note that other options are necessary (CONFIG_PHYLINK and CONFIG_PHYLIB for two examples) but in the case of RHEL they were enabled by default.

Here is both the 'make menuconfig' path to the options as well as what actually is turned on in the config file.

- Platform Selection -> ARMv8 based Freescale Layerscape SoC family -> enable
  - Enables ARCH_LAYERSCAPE
- Device Drivers -> Bus Devices -> QorIQ DPAA2 fsl-mc bus driver -> enable
  - Enables CONFIG_FSL_MC_BUS
- Device Drivers -> Bus Devices -> Management Complex (MC) userspace support -> enable (appears after the option above is enabled)
  - Enables CONFIG_FSL_MC_UAPI_SUPPORT
- Device Drivers -> IOMMU Hardware Support -> Default to disabling bypass on ARM SMMU v1 and v2 -> enable
  - Enables CONFIG_ARM_SMMU_DISABLE_BYPASS_BY_DEFAULT
- Device Drivers -> SOC (System On Chip) Specific Drivers -> NXP/Freescale QorIQ SoC drivers -> QorIQ DPAA2 DPIO driver -> enable
  - Enables CONFIG_FSL_MC_DPIO
- Device Drivers -> Network device support -> Ethernet driver support -> Freescale DPAA2 Ethernet -> enable
  - Enables CONFIG_FSL_DPAA2_ETH
- Device Drivers -> Network device support -> PHY Device support and infrastructure -> SFP cage support -> enable
  - Enables SFP
- Device Drivers -> EDAC (Error Detection And Correction) reporting -> Freescale Layerscape DDR -> enable
  - Enables CONFIG_EDAC_LAYERSCAPE
- Cryptographic API -> Hardware crypto devices -> QorIQ DPAA2 CAAM (DPSECI) driver -> enable
  - Enables CONFIG_CRYPTO_DEV_FSL_DPAA2_CAAM

Not entirely sure yet about the EDAC option, that did not appear to enable EDAC support on the board.