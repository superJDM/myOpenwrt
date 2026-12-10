# BE12 Pro support backport for ImmortalWrt openwrt-25.12

Upstream added the Tenda BE12 Pro to the mediatek/filogic target on master
(commit `7d793465`, 2025-12-12), then updated it (`348f7164`, 2026-01-30) and
migrated the EEPROM/MAC cells to nvmem (`53fa04d2`, 2026-04-27). The
`openwrt-25.12` release branch was cut before that and has no BE12 Pro device.

The upstream support commit touches exactly three files, so it backports to
25.12 unchanged:

| file | change |
| --- | --- |
| `target/linux/mediatek/dts/mt7987a-tenda-be12-pro.dts` | new DTS, taken from immortalwrt master @ `aea2f22` (the tree the router already runs) |
| `target/linux/mediatek/image/filogic.mk` | `Build/tenda-mkdualimageheader` + `Device/tenda_be12-pro` |
| `target/linux/mediatek/filogic/base-files/etc/board.d/02_network` | LAN/WAN mapping `lan1 lan2 lan3 eth1` / `eth2` |

Everything the DTS needs already exists on 25.12: the mt7987 SoC patches,
`mt7987a.dtsi` (identical to master), `CONFIG_MFD_AIROHA_AN8855`,
`CONFIG_NET_DSA_AN8855`, `CONFIG_NVMEM_AN8855_EFUSE`,
`CONFIG_MEDIATEK_2P5GE_PHY`, the `airoha-en8811h-firmware` /
`mt7987-2p5g-phy-firmware` packages, and mt76 from 2026-03-19 with MT7992
support.

`01-board-support.patch` is generated against
`immortalwrt/immortalwrt@4cf71fbc63611efdfb7f1bf78c2c2b741ea175ce`; the CI
pins that commit before applying it.
