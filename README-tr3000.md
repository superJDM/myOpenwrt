---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: ccdb2cf71a0e918e6adb113b579298d2_fbee7fc1ef0411f1a20652540072b1e8
    ReservedCode1: w28usl3ty9D6ows/rnTLSdJpBII9/jFS8d8WMQJYlHz9JXyR+UEtrcS8RSYScULYsaJza8USNxZDxSHsvBALkDvPGL4CkkGR+pIdOOEHWa+kbCxdwhvW4YbXL5Ee2A6vcbZ5i/dZ5xK/KWJ0R7cmXU2MbIP1y37KnQ5Nf7MwxfL+rU/uIJAN7rGu2Ak=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: ccdb2cf71a0e918e6adb113b579298d2_fbee7fc1ef0411f1a20652540072b1e8
    ReservedCode2: w28usl3ty9D6ows/rnTLSdJpBII9/jFS8d8WMQJYlHz9JXyR+UEtrcS8RSYScULYsaJza8USNxZDxSHsvBALkDvPGL4CkkGR+pIdOOEHWa+kbCxdwhvW4YbXL5Ee2A6vcbZ5i/dZ5xK/KWJ0R7cmXU2MbIP1y37KnQ5Nf7MwxfL+rU/uIJAN7rGu2Ak=
---

# TR3000 云编译（GitHub Actions）

零成本云编译：GitHub 免费提供 4 vCPU / 16GB / 约 40GB 磁盘的构建机，源码和依赖包都从境外直连拉取，不占用你那台 CT。

## 仓库结构

上传到你的 GitHub 仓库根目录，保持这个结构：

```
.github/workflows/build-tr3000-112m.yml
configs/tr3000-112m.config
```

## 手动操作步骤

1. **建仓库**：GitHub 右上角 `+` → `New repository`，名字随便（如 `tr3000-fw`），务必选 **Public**（Public 仓库 Actions 完全免费、不限时长），Create。

2. **上传文件**：仓库页 → `Add file` → `Upload files`，把 `build-tr3000-112m.yml` 和 `tr3000-112m.config` 拖进去。
   注意路径：GitHub 网页上传会丢掉目录层级，需要手动在建文件时把路径写成
   - `Add file` → `Create new file`，文件名框输入 `.github/workflows/build-tr3000-112m.yml`
   - 再建一个 `configs/tr3000-112m.config`
   直接把本地文件内容粘进去，Commit。

3. **开启 Actions**：仓库页 `Actions` 标签 → 若提示需要启用，点 `I understand my workflows, go ahead and enable them`。

4. **触发构建**：左侧列表选 `Build ImmortalWrt TR3000 112M` → 右侧 `Run workflow` → branch 保持默认 `openwrt-24.10` → 绿色 `Run workflow` 按钮。

5. **等待**：约 2.5–4 小时。可在运行页实时看日志。中途 `Patch DTS 64M to 112M` 步骤应打印出
   `reg = <0x5c0000 0x7000000>;`，`Verify config` 步骤应全部 `[OK]`。

6. **下载固件**：构建成功后，进入该次运行页 → 页面底部 `Artifacts` → 下载 `immortalwrt-tr3000-v1-112m.zip`。
   解开后得到 `immortalwrt-mediatek-filogic-cudy_tr3000-v1-squashfs-sysupgrade.bin`。

## 构建做了什么

| 步骤 | 说明 |
|---|---|
| Free disk space | 释放 runner 预装软件，腾出约 40GB |
| Clone ImmortalWrt | `--depth 1` 拉 `openwrt-24.10` 分支 |
| Add nikki feed | 追加 `src-git nikki https://github.com/nikkinikki-org/OpenWrt-nikki.git;main` |
| Patch DTS | `&ubi` 分区 `0x4000000`(64MB) → `0x7000000`(112MB) |
| Apply config | 用 `configs/tr3000-112m.config` 覆盖后 `make defconfig` |
| Verify config | 校验设备符号、wpad-mbedtls、nft-tproxy、luci-app-nikki 是否选中 |
| Build | `make -j$(nproc)`，含 CCACHE |

## 配置要点

- **设备**：`CONFIG_TARGET_mediatek_filogic_DEVICE_cudy_tr3000-v1=y`
- **无线**：`wpad-mbedtls`（完整 hostapd，802.11r/k/v 与专属 PMF 参数可写；`wpad-basic` 在 Luci 里只有 ieee80211r 开关，写入的 nasid/mobility_domain 不进驱动）
- **代理依赖**：`kmod-nft-tproxy` / `kmod-nft-socket` / `kmod-tun` / `kmod-inet-diag`（nikki 与透明代理必需）
- **nikki**：`nikki` + `luci-app-nikki` + `luci-i18n-nikki-zh-cn`
- **分区**：`CONFIG_TARGET_ROOTFS_PARTSIZE=384`，UBI 自动占满 112MB

## 失败处理

- `Verify config` 里出现 `[MISS]`：说明该分支改过符号名，把日志里 `grep DEVICE_cudy_tr3000` 的输出贴出来再调整。
- `feeds update nikki` 失败：nikki feed 的 `main` 分支要求 OpenWrt ≥24.10；可把 feeds 行里的 `;main` 换成 `;openwrt-24.10`。
- 编译超时（350 分钟上限）：改 `make -j$(nproc)` 为 `make -j2` 反而更慢，正确做法是确认 runner 是 4 核；必要时拆成两步用 cache。

## 刷机（不要用 sysupgrade）

产出的是 ubootmod 布局固件，走 **U-Boot Web 恢复界面**：

1. 断电，按住 reset 不放，插电，约 5 秒后 LED 红常亮即进入
2. 浏览器打开 `http://192.168.1.1`
3. 布局务必选 **mod-112m**
4. 上传 `...sysupgrade.bin`，看到完成提示后**手动刷新网页**才会重启
5. 起来后管理地址 `192.168.1.1`，root 无密码，WiFi 默认全关
*（内容由AI生成，仅供参考）*
