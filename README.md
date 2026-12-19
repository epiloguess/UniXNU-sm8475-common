# UniXNU-sm8475-common

The SM8475 (Qualcomm Cape / Snapdragon 8+ Gen 1) soc module for UniXNU's macOS 27.3 line.

- `dts/sm8475.dtsi`, `configs/sm8475.config`, `soc.toml`: from document97's UniXNU soc seed
  (`hardware_source` in soc.toml is the NothingOSS SM8475 kernel tree the dtsi facts come from).
- `patches/xnu-12377/`: the SoC's XNU patches for the xnu-12377.121.6 kernel the macOS 27.3 (26C5035r)
  profile builds — see `series`. No SM8475 driver is implied yet; the module exists so the four profile
  layers (arch, soc, os, device) resolve and the device tree has its SoC facts.

Device repositories using it: [UniXNU-asphalt](https://github.com/epiloguess/UniXNU-asphalt)
(Lenovo Legion Y700 Gen 2 / TB320FC).
