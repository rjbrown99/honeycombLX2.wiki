Kernel configuration options required for the board (interactive mode / make menuconfig) -

```
Platform Selection -> ARMv8 based Freescale Layerscape SoC family -> enable
Device Drivers -> Bus Devices -> QorIQ DPAA2 fsl-mc bus driver -> enable
  Also enable the new option Management Complex (MC) userspace support that appears immediately below
Device Drivers -> IOMMU Hardware Support -> Default to disabling bypass on ARM SMMU v1 and v2 -> enable
Device Drivers -> SOC (System On Chip) Specific Drivers -> NXP/Freescale QorIQ SoC drivers -> QorIQ DPAA DPIO driver -> enable
Device Drivers -> Network device support -> Ethernet driver support -> Freescale DPAA2 Ethernet -> enable
Device Drivers -> Network device support -> PHY Device support and infrastructure -> SFP cage support -> enable
Cryptographic API -> Hardware crypto devices -> QorIQ DPAA2 CAAM (DPSECI) driver -> enable
```