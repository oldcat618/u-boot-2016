# WMA302 U-Boot overlay（基于 WTA301 移植）

这份目录是 **overlay**，按 u-boot 树内相对路径摆放，直接覆盖到
`u-boot-2016/` 上即可，不需要打 patch。

基座：`https://github.com/oldcat618/u-boot-2016`（QSDK 12.5 剥出版）
来源：`HeRockOne/TP-Link-WTA301-OpenWrt` 的 `patches/uboot/files/`（GPL-2.0）

---

## 一、本次相对 WTA301 改了什么

| 文件 | 改动 |
|---|---|
| `arch/arm/dts/ipq5018-tplink-wma302.dts` | **新增**。model / machid `0x8040001` / config_name `config@mp03.1` / LED GPIO（19,10,11,13,38）/ 交换机复位脚 / 链路速率开关 |
| `configs/ipq5018_tplink_wma302_defconfig` | **新增**。仅 `CONFIG_TARGET_IPQ5018_TPLINK_WTA301` → `_WMA302` |
| `board/ipq5018/Kconfig` | 追加 `TARGET_IPQ5018_TPLINK_WMA302` 选项 |
| `arch/arm/dts/Makefile` | 追加 `ipq5018-tplink-wma302.dtb` 注册行 |
| 其余 19 个文件 | 原样沿用 WTA301 版本 |

WTA301 的原文件（`ipq5018-tplink-wta301.dts` / `..._wta301_defconfig`）保留，
两块板可以同时编。

### 硬件参数来源

| 项 | 值 | 来源 |
|---|---|---|
| machid | `0x8040001` | 原机 `printenv` |
| config_name | `config@mp03.1` | 原机 FIT 的 configuration 名 |
| reset 键 / WPS 键 | GPIO 20 / GPIO 17 | 本机 dtb `gpio-keys` |
| LED | 19 / 10 / 11 / 13 / 38 | 本机 dtb `gpio-leds` |
| ext_mdio | GPIO 36 / 37 | 本机 dtb `mdio-state` 的 mdc/mdio 引脚 |
| 交换机 SMI 地址 | `0x1d` | 本机 dtb `ethernet-switch@1d` |
| 交换机端口 | port0–4 = lan1–5，port6 = CPU（SGMII） | 本机 dtb `ports` 节点 |
| GMAC | 只用 `0x39D00000`；`0x39C00000` 是 disabled | 本机 dtb |

---

## 二、编译

```bash
# 1) 基座
git clone https://github.com/oldcat618/u-boot-2016.git u-boot-2016

# 2) 工具链（二选一）
#    a. chenxin527/uboot-qsdk12.5-build 自带的 staging_dir
#    b. 1980490718/toolchain-arm_cortex-a7_gcc-5.2.0
git clone https://github.com/1980490718/toolchain-arm_cortex-a7_gcc-5.2.0.git staging_dir

# 3) 覆盖本 overlay（注意末尾的 /. ）
cp -a <本目录>/. u-boot-2016/

# 4) 编译
cd u-boot-2016
export ARCH=arm CROSS_COMPILE=arm-openwrt-linux-muslgnueabi-
export STAGING_DIR=$(pwd)/../staging_dir
export PATH=$STAGING_DIR/toolchain-arm_cortex-a7_gcc-5.2.0_musl-1.1.16_eabi/bin:$PATH
make ipq5018_tplink_wma302_defconfig
rm -f arch/arm/dts/ipq5018-tplink-wma302.dtb.comb.o \
      arch/arm/dts/.ipq5018-tplink-wma302.dtb.comb.o.cmd \
      arch/arm/dts/dtbtable.S arch/arm/dts/dtbtable.bin
make -j1          # ← 必须串行，dtbtable.S 有构建副作用竞态

# 5) 打包成 256 KB 槽镜像
python build/mk_uboot_slot.py u-boot.bin <输出目录>
```

> ⚠ **绝不要 `make distclean` / `mrproper`** —— 会删掉手写的 dts。

一级 u-boot 对槽的硬约束（来自 WTA301 项目的实测）：

| 约束 | 值 |
|---|---|
| 读槽位置 | `0x4700000` 起 `0x40000` |
| 槽必须是 **LZMA-Alone 流** | 没有裸镜像回退 |
| 链接基址必须 **`0x49900000`** | 链错 = TTL 直接死 |
| 解压后 ≤ `0xa0000`（640 KB） | |
| 槽 ≤ `0x40000`（256 KB） | |

---

## 三、三个必须上板确认的开关

改完只需重编二级，不用动一级。

### 1. `rtl8367s_reset_gpio`（DTS `gmac_cfg` 节点）

WTA301 实测是 GPIO 26。WMA302 的原厂 dtb **没有**声明 reset-gpios，这里按同族板推测填 26。

- 现象：串口出现 `RTL8367S: init failed`（SMI 读不到芯片 ID `0x00a0`）
- 处理：先把这一行**整行删掉**（不脉冲复位、只做初始化），仍失败再试 `<39>`

### 2. `fixed_link_2500`（DTS `gmac2_cfg` 节点）

| 值 | 含义 | 依据 |
|---|---|---|
| `1` | 2500base-x（2.5G） | 一级 u-boot 里有 `Set RTL8367 SGMII 2.5Gbps`；WTA301 用这个值 |
| `0` | sgmii 1000 | 本机 OpenWrt dtb 写的是 `phy-mode="sgmii"` + `fixed-link 1000` |

两个来源互相矛盾，所以做成单变量开关。**eth 一直 Down 就换另一个值重编。**

### 3. `CONFIG_TP_FACTORYINFO_MAC`（defconfig）

从 factory_info 的 M1CT TLV 读 MAC。WMA302 同为 TP-Link/CMCC 机型，大概率适用；
若不适用，MAC 会取到随机值（本地管理位），不影响 web 恢复页，但会影响正常联网。
排查办法：进 U-Boot 敲 `printenv ethaddr` 看是不是 00:11:22:33:44:55 之类的默认值。

---

## 四、还没做完的部分（重要）

### ⚠ web 刷机页能打开，但**还不能真正刷机**

`board/qca/arm/common/tplink_tpimg.c` 里写死了 **WTA301 的 TP-Link 双镜像槽偏移**：

```c
.uboot_off  = WTA301_B_UBOOT_OFF,
.tphdr_off  = WTA301_B_TPHDR_OFF,
.kernel_off = WTA301_B_KERNEL_OFF,
.rootfs_off = WTA301_B_ROOTFS_OFF,
```

`arch/arm/cpu/armv7/qca/common/smem.c:488` 也有
`#if defined(CONFIG_TARGET_IPQ5018_TPLINK_WTA301)` 的分区表分支。

**WMA302 的分区布局和 WTA301 不一定相同**，直接沿用会写到错误偏移 → 变砖。

要做完这块，需要下面任意一项：

1. 原厂固件里 `cat /proc/mtd` 的完整输出（最省事）
2. `0:MIBIB` 分区的 dump（64 KB，magic `0x55ee73aa`）
3. TP-Link 双镜像头（`tphdr`）的实际偏移

拿到之后我把 `tplink_tpimg.c` 的偏移表和 `smem.c` 的分区分支按 WMA302 改一遍。

### 目前这个包能做什么

- ✅ 编出 256 KB 槽镜像
- ✅ 二级 u-boot 起来、串口有提示符、能 `tftpboot` + `bootm`
- ✅ web 页面能打开（`CONFIG_HTTPD` + `CONFIG_DHCPD` 都在）
- ⬜ 网口通不通取决于上面开关 1 和 2
- ⬜ 网页上传固件写入 NAND —— **缺分区表，先别用**

---

## 五、验证清单

上板后按顺序看串口：

1. `U-Boot 2016.01-...` 横幅出现 → 一级成功解压并跳转（说明 LZMA 和 `0x49900000` 都对）
2. `RTL8367S: 4 panel PHYs up, HSGMII trunk to port 6 up` → 交换机起来了
3. `eth0 ... Link up` / `ping` 通 → 链路速率选对了
4. 上电时按住 reset 键 → 进 web 恢复页，浏览器访问 `192.168.1.1`

任何一步失败，先回到「三个开关」逐项排查，**不要急着刷进 NAND**。
建议先 `tftpboot` 到 RAM 里试跑，确认无误再写槽。
