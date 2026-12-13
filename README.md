# OpenWrt for the Zyxel WBE530

Mainline **OpenWrt** support for the **Zyxel WBE530** — Qualcomm **IPQ5332** (quad Cortex-A53) with tri-band Wi-Fi 7, a Qualcomm **QCA8386** switch, and **QCA8084** PHYs.

| Top overview | Back overview |
|:------------:|:-------------:|
|<img src="https://www.zyxel.com/sites/zyxel/files/library/assets/products/wbe530/img_wbe530_p_1000x1000.jpg" width="40%" height="40%">|<img src="https://www.zyxel.com/sites/zyxel/files/library/assets/products/wbe530/img_wbe530_r_1000x1000.jpg" width="40%" height="40%">|

"Based on openwrt-flint3 by Perceival." 

Target: **`qualcommbe/ipq53xx`**, kernel **6.18**.

> [!WARNING]
> **Unofficial, community-maintained port — not affiliated with, endorsed by, or supported by Zyxel or the OpenWrt project.** Provided **as-is, with no warranty of any kind**. Flashing third-party firmware carries real risk, including bricking the device, and may void your hardware warranty. **Back up your ART partition first** — it holds your unit's unique radio calibration data and MAC addresses and cannot be recovered from anywhere else. If this router matters to you, test on a spare unit before relying on it.

This is a dual image device, which means it can have two OS images where one is usually used as a backup of the main.

## Hardware

| Block | Detail |
|---|---|
| SoC | Qualcomm IPQ5332, 4× Cortex-A53 |
| Wi-Fi 2.4 GHz | on-SoC radio, ath12k over AHB |
| Wi-Fi 5 / 6 GHz | QCN9274, ath12k over PCIe |
| Switch | Qualcomm QCA8386 with QCA8084 PHYs (out-of-tree DSA driver); SoC↔switch link is 2500BASE-X |
| Ethernet Ports | 2× 1/2.5G LAN (no dedicated WAN) |
| Storage | 512 MiB SPI-NAND + 16 MiB SPI-NOR |

## Status

I've been working on this port for over 4 months (as of December 12, 2026). For my daily use as a demanding home user, it is fully working and stable.
If you encounter any issues or would like to help extend working or non-working features, feel free to open an issue or reach out. Assuming no major bugs or missing features arise, the next step will be submitting it for upstream inclusion in OpenWrt.

| Subsystem | State |
|---|---|
| Boot / procd / SSH | ✅ working |
| LAN (QCA8386 via DSA + EDMA/PPE) | ✅working, links at 1G/2.5G |
| VLANs (bridge-vlan on DSA) | ✅ working |
| PPE ~~hardware~~ software flow offload | ✅ working |
| Wi-Fi 7, all three bands | ✅ working (requires country to be set on first boot) |
| MLO (AP MLD across 2.4/5/6 GHz) | ✅ working |
| NAND sysupgrade + return to stock | ✅ working |
| PoE+ (IEEE 802.3at) | ✅ working |
| Ethernet leds | ✅ working |
| Device top only led | ✅ working |
| DFS | ✅ working $*^1$ |
| Reboot/reset button (gpio17) | ✅ working (1 sec press reboot, 10 sec factory resset) |
| /etc/fw_env.config | ✅ working |
| 802.11k / 802.11v | ⚠️ testing pending to understand wheter it works as expected or not |
| Clean boot log (dmesg) $*^2$ | ⚠️ partially, still an issue regarding "nss_cc_mac0_tx_clk_src: rcg didn't update its configuration" This is a harmless warning since the device boots and works properly |
| PPE hardware flow offload | ❌ not working due to "it's not even available in upstream linux drivers for IPQ53xx/54xx and IPQ95xx" as of 11Dec2026 |


$*^1$: These log lines show it is working:
~~~
Wed Dec  9 20:37:23 2026 daemon.notice hostapd: phy0.1-ap0: interface state HT_SCAN->DFS  
Wed Dec  9 20:37:23 2026 daemon.notice hostapd: phy0.1-ap0: DFS-CAC-START freq=5500 chan=100 sec_chan=1, width=1, seg0=106, seg1=0, cac_time=60s  
Wed Dec  9 20:38:24 2026 daemon.notice hostapd: phy0.1-ap0: DFS-CAC-COMPLETED success=1 freq=5500 ht_enabled=0 chan_offset=0 chan_width=3 cf1=5530 cf2=0 radar_detected=0  
Wed Dec  9 20:38:24 2026 daemon.notice hostapd: phy0.1-ap0: interface state DFS->ENABLED
~~~

$*^2$: During boot, kernel prints the following message:  
~~~
OF: reserved mem: OVERLAP DETECTED!
wcss@4a900000 (0x4a900000--0x4cc00000) overlaps with host-ddr@4b500000 (0x4b500000--0x4cc00000)
~~~  
This is expected and intentional, not a bug.  
  
The Qualcomm firmware for the IPQ5332 expects two reserved memory regions that share the same physical address range:  
  
q6_region (defined as wcss@4a900000): the first 12 MiB (from 0x4a900000 to 0x4b500000) hold the Q6 firmware images.  
  
host-ddr (defined as q6_ipq5332_data@4b500000): the remaining 23 MiB (from 0x4b500000 to 0x4cc00000) are used for the BDF (board data file) and the host DDR window for the UserPD.  
  
The kernel's of_reserved_mem subsystem detects that the two regions overlap and prints a warning. The firmware and the driver (ath12k) rely on this exact layout, so the overlap must not be "fixed". Removing it would break Wi-Fi initialization.  
  
This behavior is identical to the reference design (Qualcomm IPQ5332 RDP468) and the Zyxel NWA130BE, as documented in the upstream device tree and the community ports.  

## A non exaustive list of stock firmware files

~~~
	'WBE530_7.00(ACLE.1)C0.zip'  
	'WBE530_7.00(ACLE.2)C0.zip'  
	'WBE530_7.10(ACLE.1)C0.zip'  
	'WBE530_7.10(ACLE.2)C0.zip'  
	'WBE530_7.20(ACLE.1)C0.zip'  
	'WBE530_7.20(ACLE.2)C0.zip'  
	'WBE530_7.30(ACLE.3)C0.zip'  
	'WBE530_7.35(ACLE.0)C0.zip'  
	'WBE530_7.40(ACLE.1)C0.zip'  
~~~


## Known issues

- **Wifi macaddress do not differ**
The 3 radio macaddresses are get the same value. As workaoround you have to specify one for each in /etc/config/wireless with option "option macaddr"

- **Waiting for root device /dev/ubiblock0_1**
At some point, during testing different builds, I come up with this issue where after flashing an image the device doesn't boot because it is waiting for the rootfs. In order to fix it, you have to erase the rootfs partition from ubi script with:

~~~
echo 'Erasing rootfs partition to avoid UBI sequence number errors...'
nand erase 0x0 0x5000000
~~~

The following are issues mentioned in [perceival's Flint 3 tree](https://github.com/perceival/openwrt-flint3) that may or may not apply to this port. Further testing is needed so to refine this list of issues:

- **ath12k firmware hang under sustained load.** After hours with many clients, the Q6 can take a fatal error. The firmware coredump is released automatically and the radios recover in seconds. The cause of the crash itself is still open; reported upstream.
- **PPE WAN RX FIFO overruns.** Roughly 0.07–0.09 % of packets at ~1.9 Gbit/s.
- **802.11r is incompatible with MLO.** hostapd's FT code has no MLD awareness — do not enable 11r on an MLO SSID. 11k/11v are fine.

## Building

```sh
  git clone -b wbe530 https://github.com/cthulux/openwrt-wbe530.git
  cd openwrt-wbe530
  ./scripts/feeds update -a
  ./scripts/feeds install -a
  make menuconfig     # Target System: Qualcomm Atheros 802.11be
                      # Subtarget:     ipq53xx
                      # Target Profile: Zyxel WBE530
  make -j"$(nproc)"
```

Compiled images land in `bin/targets/qualcommbe/ipq53xx/`.

## Before you can flash


### Waiver program

You may need to unlock your bootloader through the Waiver program

I don't know if this step is strictly necesary or not, I do not remember I ended it (I suspect it apply for stock firmware > 7.10)
If you want to go the right and secure path just do it as it is the official path that opens the door for non stock firmware.

1) Get serial your device Serial number
    + Its printed on the back of your device: S/N: "S2...""
    + If you don't have a sticker on the back of your device, you may get it from accessing you device from the local LAN
    + Other option is Nebula
    + Another option is getting it from Seral console Uboot:

~~~
IPQ5332# atsh
SPI_ADDR_LEN=3
SF: Detected MX25U12835F with page size 256 Bytes, erase size 64 KiB, total 16 MiB
device 0 offset 0x660000, size 0x10000
SF: 65536 bytes @ 0x660000 Read: OK
Vendor name           : Zyxel Communications Corp.
Product model         : WBE530
System type           : 10
MAC address           : (HERE IS YOUR MAC ADDRESS)
Default country code  : ff
Boot module debug flag: 0
Hardware version      : Zyxel WBE530 IPQ53XX
Serial number         : (HERE IS THE SERIAL NUMBER!)
SNMP MIB level & OID  : 0606702736455030708091021121314151617181920
Main feature bit      : 0
Other feature bits    : (HIDDEN CONTENT)
                        05 00 00 00 00 00 00 00 00 00 00 00 00 00
HW test flag          : 0
MFG flag              : 0
MRD recovery flag     : 0
IPQ5332#
~~~

2) Request the unlock of your device from: https://warranty-waiver.zyxel.com/

3) They haven't provided me with any feedback (such as a key to apply or something like that).
I guess they unlock the devices remotely
According to documentation from waiver program, they provide a token you must execute so to unlock it.

~~~
    Execute Token via Console
    Connect the console cable
    Open terminal (115200 8N1)
    Log in as admin
    Enter _aladdin token command
    The device will reboot automatically
~~~

### Serial console access (USB TTY is the easier one)

Fist pin identified with a triangle image: do not connect anything.
Then continue with the next pins in the following order: white, green and black

**Important**: Careful, red cable should not be connected!

The connect to serial tty with your favorite client:

~~~
picocom -b 115200 -d 8 -p n -f n /dev/ttyUSB0
~~~


### Downgrade your firmware

You need to downgrade Zyxel stock firmware to versions: 7.00 or 7.10 which worked for me. Later versions are signed and didn't work for me.

**Tip**: If downgrade doesn't work from TFTP, it did for me through the web GUI.

### Get into slot A (Image 0)

It is recommended to flash: slot A (Image0)
In order to do so, you must be running: Slot B (Image1)

You can check in which slot you are with:

~~~
    Router> debug dual-image show
    BACK UP KERNEL	
    Image0 Zldfs  Version	: 7.35(ACLE.0)
    Image0 Status		: SUCCESS
    Last Upgrade Time	: 2026-05-18 20:15:53
  
    KERNEL	
    Image1 Zldfs  Version	: 7.40(ACLE.1)
    Image1 Status		: SUCCESS
    Last Upgrade Time	: 2026-08-28 19:40:10
  
    Current Image num	: 1
    Current Image method	: Nebula firmware upgrade
  
    Next Boot image		: image1
~~~

Or if in TFTP mode (Uboot)

~~~
	IPQ5332# atds
	SPI_ADDR_LEN=3
	SF: Detected MX25U12835F with page size 256 Bytes, erase size 64 KiB, total 16 MiB
	device 0 offset 0x90000, size 0x10000
	SF: 65536 bytes @ 0x90000 Read: OK
	SPI_ADDR_LEN=3
	SF: Detected MX25U12835F with page size 256 Bytes, erase size 64 KiB, total 16 MiB
	device 0 offset 0x400000, size 0x10000
	SF: 65536 bytes @ 0x400000 Read: OK
	image0 status: success  (0x2)
	image1 status: success  (0x1)
	Boot image   : image0
~~~
    
### How to change slot?

If you what to change the slot for either flashing or booting another image (say Stock Zyxel firmware):    

1) Changing via Web GUI (Switches)Log in to the device web interface.
	* Go to Maintenance > Firmware Upgrade (or Menu > Management > Maintenance > Firmware upgrade).
	* Locate the Config Boot Image section after your firmware is uploaded.
	* Select your desired image slot (e.g., Firmware 1 or Firmware 2).Click Apply or Save, then reboot the device.

2) From serial console:
~~
show version or debug dual-image show   
Router> configure terminal  
Router(config)# set firmware boot number <1..2>  
~~

3) From uboot use the undocumented option "atgo" to boot into either slot 0 or slot 1:

~~~
	atgo 0  
	atgo 1
~~~

## Installing

The Zyxel WBE530 uses **NAND flash**. You have two main paths: flashing from U-Boot via TFTP (recommended for a first install or recovery) or upgrading from an existing OpenWrt system.

### Method 1: Flashing from U-Boot via TFTP

This is the recommended method for the first installation. The repository includes the necessary files in the `install/` directory:

- **`wbe530-install.its`** — the FIT image description file.
- **`wbe530-install.scr`** — the U-Boot script that performs the flash (erases partitions and writes the UBI image).

#### Step 1: Generate the FIT image on your host

On a Linux PC, with the `.its` and `.scr` files in the same directory, run:

```sh
mkimage -f wbe530-install.its /tmp/wbe530-install.itb
```

This creates a single FIT image (`/tmp/wbe530-install.itb`) containing both the install script and the squashfs-factory UBI image (make sure the path to the `.ubi` file inside the `.its` points to your built image).

#### Step 2: Serve the image via TFTP

Copy the resulting `.itb` file to your TFTP server's root directory and ensure it is readable by the TFTP daemon.

#### Step 3: Flash from U-Boot

1.  Connect to the router's serial console and interrupt the boot process to enter U-Boot.
2.  Configure the network (if not already set):
    ```text
    atna 192.168.20.135
    atns serverip 192.168.20.176
    ```
3.  Load the FIT image and execute the install script:
    ```text
    atnf wbe530-install.itb
    atnz
    ```
4.  Reboot so to boot your new image:
    ```text
    atns
    ```
    The script will erase the necessary partitions (avoiding the UBI sequence number error) and flash the OpenWrt image.

> **Important:** The install script erases the `rootfs` and `rootfs_1` partitions before writing. It does **not** touch the `0:ART` partition, preserving your calibration data and MAC addresses.

### Method 2: Upgrading from an existing OpenWrt system

If you already have OpenWrt running, use the `sysupgrade` image:

```sh
sysupgrade -n /tmp/openwrt-qualcommbe-ipq53xx-zyxel_wbe530-squashfs-sysupgrade.bin
```

The `-n` flag is **required** to avoid keeping incompatible settings from older builds. No `mkimage` step is needed here—OpenWrt generates the sysupgrade image automatically during the build.

### Returning to stock firmware

Only possible if you flash just one Current Image num is 1 and do not erase/flash both roofs partitions.

**Important**: Further testing is needed to confirm this. I can't due to because of an accident during development I erased both rootfs. But I can confirm that before that, I was able to run both OS; Zyxel Stock firmware and OpenWRT by booting one slot or the other.

### ART, board-2.bin, firmware-2.bin, *.mdt and *.mbn files for IPQ5332 & QCN9274

#### ART: Is automatically extracted from 0:ART partition using the following offsets:

~~~
#ath12k/IPQ5332/hw1.0/cal-ahb-c000000.wifi.bin
		caldata_extract "0:ART" 0x1000 0x20000
#ath12k/QCN9274/hw2.0/cal-pci-0001:01:00.0.bin
		caldata_extract "0:ART" 0x58800 0x27800
~~~

#### Firmware and BDF IPQ5332 & QCN9274: 

At first I tried to make it work with the device files I extracted from the firmware but they didn't work. I did many testing using board-id=11 (which is the one used in Stock firmware). So finally using files from [Telecominfraproject](https://github.com/Telecominfraproject/wlan-ap) for device NWA130BE did work.

So all files are already included, this is for refference in case you want to build yours:

##### IPQ5332: 

* board-2.bin add board-id=255

~~~
]$ ath12k-bdencoder -e board-2.bin
bus=ahb,qmi-chip-id=0,qmi-board-id=18.bin created size: 63488
bus=ahb,qmi-chip-id=0,qmi-board-id=255.bin created size: 63488
bus=ahb,qmi-chip-id=0,qmi-board-id=18.regdb created size: 25656
bus=ahb,qmi-chip-id=0,qmi-board-id=255.regdb created size: 25656
~~~

Convert files to mbn format:
~~~
 pil-squasher firmware_files/src/IPQ5332/hw1.0/q6_fw0.mbn   package/firmware/ath12k-firmware-wbe530/src/IPQ5332/hw1.0/q6_fw0.mdt
 pil-squasher firmware_files/src/IPQ5332/hw1.0/q6_fw1.mbn   package/firmware/ath12k-firmware-wbe530/src/IPQ5332/hw1.0/q6_fw1.mdt
 pil-squasher firmware_files/src/IPQ5332/hw1.0/iu_fw.mbn   package/firmware/ath12k-firmware-wbe530/src/IPQ5332/hw1.0/iu_fw.mdt
~~~

##### QCN9274: 

board-2.bin add board-id=255

~~~
[hernan@pulgosahost TEST]$ ath12k-bdencoder -e board-2.bin
bus=pci,qmi-chip-id=0,qmi-board-id=4121.bin created size: 161792
bus=pci,qmi-chip-id=0,qmi-board-id=255.bin created size: 161792
bus=pci,qmi-chip-id=0,qmi-board-id=4121.regdb created size: 25656
bus=pci,qmi-chip-id=0,qmi-board-id=255.regdb created size: 25656
~~~

Creation of firmware-2.bin

~~~
  ath12k-fwencoder --create \
  --amss_dualmac=amss_dualmac.bin \
  --m3=m3.bin \
  --features=multi-qrtr-id,mlo \
  --output=firmware-2.bin
~~~

For refference, the set of working ath12k files:

~~~
root@zyxel_wbe530:~# find /lib/firmware/ath12k/
/lib/firmware/ath12k/
/lib/firmware/ath12k/IPQ5332
/lib/firmware/ath12k/IPQ5332/hw1.0
/lib/firmware/ath12k/IPQ5332/hw1.0/board-2.bin
/lib/firmware/ath12k/IPQ5332/hw1.0/iu_fw.mbn
/lib/firmware/ath12k/IPQ5332/hw1.0/q6_fw0.mbn
/lib/firmware/ath12k/IPQ5332/hw1.0/q6_fw1.mbn
/lib/firmware/ath12k/IPQ5332/hw1.0/regdb.bin
/lib/firmware/ath12k/IPQ5332/hw1.0/cal-ahb-c000000.wifi.bin
/lib/firmware/ath12k/QCN9274
/lib/firmware/ath12k/QCN9274/hw2.0
/lib/firmware/ath12k/QCN9274/hw2.0/amss_dualmac.bin
/lib/firmware/ath12k/QCN9274/hw2.0/board-2.bin
/lib/firmware/ath12k/QCN9274/hw2.0/firmware-2.bin
/lib/firmware/ath12k/QCN9274/hw2.0/m3.bin
/lib/firmware/ath12k/QCN9274/hw2.0/regdb.bin
/lib/firmware/ath12k/QCN9274/hw2.0/cal-pci-0001:01:00.0.bin
~~~

## Recovery

From least to most invasive:

1.  **TFTP with Serial console** I was able to recover untill I accidentally flashed booth rootfs images.
2.  **Chip flashing of backup images** Only availabable if you did a backup. Which I didn't dare to test.
3.  **Other ways** I don't know other ways 

## Upstream

Once IPQ5332 architecture lands in upstream OpenWRT this port will be integrated.

## Performance Tuning (Optional)

When using the WBE530 in routed/NAT mode at 2.5 Gbps, enable software flow offloading and multi-core packet steering:

```sh
uci set firewall.@defaults[0].flow_offloading='1'
uci commit firewall
/etc/init.d/firewall restart

uci set network.globals.packet_steering='1'
uci commit network
/etc/init.d/network reload
```

## Links

- [OpenWRT Forum thread] (https://forum.openwrt.org/t/wip-zyxel-wbe530-wi-fi-7-ap-ipq5332-qcn9274-qca8386/256221/5)
- [Git Device source code] (https://github.com/cthulux/openwrt-wbe530)

## Credits

Built on top of [perceival's Flint 3 tree](https://github.com/perceival/openwrt-flint3), which provided the working IPQ5332 Wi-Fi foundation and [Telecominfraproject](https://github.com/Telecominfraproject/wlan-ap) for ath12k firmware and BDF files and NWA130BE DTS. Thanks to everyone contributing hardware findings and testing via the issue tracker and the forum thread.

## Stock firmware uboot

~~~
Format: Log Type - Time(microsec) - Message - Optional Info
Log Type: B - Since Boot(Power On Reset),  D - Delta,  S - Statistic
S - QC_IMAGE_VERSION_STRING=BOOT.XF.0.3.1.1-00111-IPQ90xxLZB-1
S - IMAGE_VARIANT_STRING=IPQ5332LA
S - OEM_IMAGE_VERSION_STRING=san-w175-ma3-1-03
S - Boot Interface: SPI
S - Secure Boot: Off
S - Boot Config @ 0x000a602c = 0x000002c1
S - JTAG ID @ 0x000a607c = 0x1023d0e1
S - OEM ID @ 0x000a6080 = 0x00000000
S - Serial Number @ 0x000a60a8 = 0x774f173a
S - OEM Config Row 0 @ 0x000a4058 = 0x0000000000000000
S - OEM Config Row 1 @ 0x000a4060 = 0x0000000000000000
S - Feature Config Row 0 @ 0x000a4018 = 0x0000800004000001
S - Feature Config Row 1 @ 0x000a4020 = 0x0000000000000000
S - Feature Config Row 2 @ 0x000a4028 = 0x0000000000000000
S - FM_VERSION @ 0x000a4004 = 0x00000005
S - TAG_VERSION @ 0x000a4004 = 0x00000000
S - FEATURE ID @ 0x000a4000 = 0x00000000
S - PBL Patch Ver: 1
S - TME-L LCS: 0x0b
S - I-cache: Off
S - D-cache: Off
B -      3413 - PBL, Start
B -       959 - bootable_media_detect_entry, Start
B -      2474 - bootable_media_detect_success, Start
B -      2615 - elf_loader_entry, Start
B -      2618 - auth_hash_seg_entry, Start
B -     12460 - auth_hash_seg_exit, Start
B -     13116 - elf_segs_hash_verify_entry, Start
B -    441301 - elf_segs_hash_verify_exit, Start
B -    503101 - auth_xbl_sec_hash_seg_entry, Start
B -    503164 - auth_xbl_sec_hash_seg_exit, Start
B -    525339 - xbl_sec_segs_hash_verify_entry, Start
B -    525341 - xbl_sec_segs_hash_verify_exit, Start
B -    546266 - PBL, End
B -    453382 - SBL1, Start
B -   1257728 - GCC [RstStat:0x0, RstDbg:0x600000] WDog Stat : 0x4
B -   1260504 - System Reset Reason : Power on Reset [0x20]
B -   1265750 - clock_init, Start
D -       579 - clock_init, Delta
B -   1273954 - boot_flash_init, Start
D -     12474 - boot_flash_init, Delta
B -   1289479 - sbl1_ddr_set_default_params, Start
D -        61 - sbl1_ddr_set_default_params, Delta
B -   1296097 - boot_config_data_table_init, Start
D -      2867 - boot_config_data_table_init, Delta - (615 Bytes)
B -   1304973 - CDT Version:2,Platform ID:8,Major ID:6,Minor ID:0,Subtype:0
B -   1310676 - Image Load, Start
D -      6619 - OEM_MISC Image Loaded, Delta - (0 Bytes)
B -   1320070 - Image Load, Start
D -      5002 - PMIC Image Loaded, Delta - (0 Bytes)
B -   1327939 - sbl1_ddr_set_params, Start
B -   1332728 - CPR configuration: 0x3a7
B -   1336174 - Pre_DDR_clock_init, Start
D -         0 - Pre_DDR_clock_init, Delta
D -         0 - sbl1_ddr_set_params, Delta
B -   1406965 - Image Load, Start
D -        91 - APDP Image Loaded, Delta - (0 Bytes)
B -   1412912 - Image Load, Start
D -    110562 - TME-L FW Image Loaded, Delta - (54032 Bytes)
B -   1523627 - Image Load, Start
D -      2562 - Auth Metadata
D -      4728 - Segments hash check
D -     65179 - QSEE Dev Config Image Loaded, Delta - (35328 Bytes)
B -   1590941 - Image Load, Start
D -    127185 - Auth Metadata
D -    182909 - Segments hash check
D -   2256176 - QSEE Image Loaded, Delta - (1339856 Bytes)
B -   3848215 - Image Load, Start
D -      2470 - Auth Metadata
D -     65849 - Segments hash check
D -    781685 - APPSBL Image Loaded, Delta - (488888 Bytes)
B -   4633163 - SBL1, End
D -   4183502 - SBL1, Delta
S - Flash Throughput, 690 KB/s  (1919391 Bytes,  2780920 us)
S - Core 0 Frequency, 800 MHz
S - DDR Frequency, 1200 MHz
  
  
U-Boot 2016.01 (Jun 02 2026 - 07:16:29 +0000)
  
DRAM:  smem ram ptable found: ver: 2 len: 4
1 GiB
NAND:  QPIC controller support serial NAND
ID = 3b7c2
Vendor = c2
Device = b7
Serial Nand Device Found With ID : 0xc2 0xb7
Serial NAND device Manufacturer:MX35UF4GE4AD-Z4I
Device Size:512 MiB, Page size:4096, Spare Size:256, ECC:8-bit
qpic_nand: changing oobsize to 160 from 256 bytes
SPI_ADDR_LEN=3
SF: Detected MX25U12835F with page size 256 Bytes, erase size 64 KiB, total 16 MiB
ipq_spi: page_size: 0x100, sector_size: 0x10000, size: 0x1000000
528 MiB
MMC:
In:    serial@78AF000
Out:   serial@78AF000
Err:   serial@78AF000
machid: 8060000
MMC Device 0 not found
SPI_ADDR_LEN=3
SF: Detected MX25U12835F with page size 256 Bytes, erase size 64 KiB, total 16 MiB
device 0 offset 0x660000, size 0x10000
SF: 65536 bytes @ 0x660000 Read: OK
Hit any key to stop autoboot:  0
  
Net:   MAC0 addr:(HIDEN)
EDMA ver 1 hw init
Num rings - TxDesc:1 (23-23) TxCmpl:1 (23-23)
RxDesc:1 (15-15) RxFill:1 (7-7)
ipq5332_edma_alloc_rings: successfull
ipq5332_edma_setup_ring_resources: successfull
ipq5332_edma_configure_rings: successfull
ipq5332_edma_hw_init: successfull
eth0
PCI0 is not defined in the device tree
PCI Link Intialized
PCI2 is not defined in the device tree
IPQ5332#
~~~

## Zyxel Stock firmware v7.40 boot

~~~
## TTL Console from Stock firmware 7.40
  
[tomi@pulgosahost ~]$ picocom -b 115200 -d 8 -p n -f n /dev/ttyUSB0
picocom v3.1
  
port is        : /dev/ttyUSB0
flowcontrol    : none
baudrate is    : 115200
parity is      : none
databits are   : 8
stopbits are   : 1
escape is      : C-a
local echo is  : no
noinit is      : no
noreset is     : no
hangup is      : no
nolock is      : no
send_cmd is    : sz -vv
receive_cmd is : rz -vv -E
imap is        :
omap is        :
emap is        : crcrlf,delbs,
logfile is     : none
initstring     : none
exit_after is  : not set
exit is        : no
  
Type [C-a] [C-h] to see available commands
Terminal ready
  
Format: Log Type - Time(microsec) - Message - Optional Info
Log Type: B - Since Boot(Power On Reset),  D - Delta,  S - Statistic
S - QC_IMAGE_VERSION_STRING=BOOT.XF.0.3.1.1-00111-IPQ90xxLZB-1
S - IMAGE_VARIANT_STRING=IPQ5332LA
S - OEM_IMAGE_VERSION_STRING=san-w175-ma3-1-03
S - Boot Interface: SPI
S - Secure Boot: Off
S - Boot Config @ 0x000a602c = 0x000002c1
S - JTAG ID @ 0x000a607c = 0x1023d0e1
S - OEM ID @ 0x000a6080 = 0x00000000
S - Serial Number @ (HIDEN CONTENT) = (HIDEN CONTENT)
S - OEM Config Row 0 @ 0x000a4058 = 0x0000000000000000
S - OEM Config Row 1 @ 0x000a4060 = 0x0000000000000000
S - Feature Config Row 0 @ 0x000a4018 = 0x0000800004000001
S - Feature Config Row 1 @ 0x000a4020 = 0x0000000000000000
S - Feature Config Row 2 @ 0x000a4028 = 0x0000000000000000
S - FM_VERSION @ 0x000a4004 = 0x00000005
S - TAG_VERSION @ 0x000a4004 = 0x00000000
S - FEATURE ID @ 0x000a4000 = 0x00000000
S - PBL Patch Ver: 1
S - TME-L LCS: 0x0b
S - I-cache: Off
S - D-cache: Off
B -      3413 - PBL, Start
B -       959 - bootable_media_detect_entry, Start
B -      2473 - bootable_media_detect_success, Start
B -      2613 - elf_loader_entry, Start
B -      2616 - auth_hash_seg_entry, Start
B -     12458 - auth_hash_seg_exit, Start
B -     13103 - elf_segs_hash_verify_entry, Start
B -    441285 - elf_segs_hash_verify_exit, Start
B -    501842 - auth_xbl_sec_hash_seg_entry, Start
B -    501903 - auth_xbl_sec_hash_seg_exit, Start
B -    524034 - xbl_sec_segs_hash_verify_entry, Start
B -    524036 - xbl_sec_segs_hash_verify_exit, Start
B -    544544 - PBL, End
B -    451918 - SBL1, Start
B -   1256264 - GCC [RstStat:0x0, RstDbg:0x600000] WDog Stat : 0x4
B -   1259040 - System Reset Reason : Power on Reset [0x20]
B -   1264255 - clock_init, Start
D -       579 - clock_init, Delta
B -   1272460 - boot_flash_init, Start
D -     12474 - boot_flash_init, Delta
B -   1287984 - sbl1_ddr_set_default_params, Start
D -        61 - sbl1_ddr_set_default_params, Delta
B -   1294603 - boot_config_data_table_init, Start
D -      2836 - boot_config_data_table_init, Delta - (615 Bytes)
B -   1303509 - CDT Version:2,Platform ID:8,Major ID:6,Minor ID:0,Subtype:0
B -   1309212 - Image Load, Start
D -      6588 - OEM_MISC Image Loaded, Delta - (0 Bytes)
B -   1318606 - Image Load, Start
D -      5002 - PMIC Image Loaded, Delta - (0 Bytes)
B -   1326475 - sbl1_ddr_set_params, Start
B -   1331233 - CPR configuration: 0x3a7
B -   1334680 - Pre_DDR_clock_init, Start
D -         0 - Pre_DDR_clock_init, Delta
D -         0 - sbl1_ddr_set_params, Delta
B -   1405928 - Image Load, Start
D -       122 - APDP Image Loaded, Delta - (0 Bytes)
B -   1411875 - Image Load, Start
D -    110563 - TME-L FW Image Loaded, Delta - (54032 Bytes)
B -   1522590 - Image Load, Start
D -      2501 - Auth Metadata
D -      5032 - Segments hash check
D -     65423 - QSEE Dev Config Image Loaded, Delta - (35328 Bytes)
B -   1590148 - Image Load, Start
D -    127307 - Auth Metadata
D -    182512 - Segments hash check
D -   2255993 - QSEE Image Loaded, Delta - (1339856 Bytes)
B -   3847239 - Image Load, Start
D -      2775 - Auth Metadata
D -     65667 - Segments hash check
D -    781898 - APPSBL Image Loaded, Delta - (488888 Bytes)
B -   4632401 - SBL1, End
D -   4184204 - SBL1, Delta
S - Flash Throughput, 690 KB/s  (1919391 Bytes,  2781255 us)
S - Core 0 Frequency, 800 MHz
S - DDR Frequency, 1200 MHz
  
  
U-Boot 2016.01 (Jun 02 2026 - 07:16:29 +0000)
  
DRAM:  smem ram ptable found: ver: 2 len: 4
1 GiB
NAND:  QPIC controller support serial NAND
ID = 3b7c2
Vendor = c2
Device = b7
Serial Nand Device Found With ID : 0xc2 0xb7
Serial NAND device Manufacturer:MX35UF4GE4AD-Z4I
Device Size:512 MiB, Page size:4096, Spare Size:256, ECC:8-bit
qpic_nand: changing oobsize to 160 from 256 bytes
SPI_ADDR_LEN=3
SF: Detected MX25U12835F with page size 256 Bytes, erase size 64 KiB, total 16 MiB
ipq_spi: page_size: 0x100, sector_size: 0x10000, size: 0x1000000
528 MiB
MMC:
In:    serial@78AF000
Out:   serial@78AF000
Err:   serial@78AF000
machid: 8060000
MMC Device 0 not found
SPI_ADDR_LEN=3
SF: Detected MX25U12835F with page size 256 Bytes, erase size 64 KiB, total 16 MiB
device 0 offset 0x660000, size 0x10000
SF: 65536 bytes @ 0x660000 Read: OK
Hit any key to stop autoboot:  0
SPI_ADDR_LEN=3
SF: Detected MX25U12835F with page size 256 Bytes, erase size 64 KiB, total 16 MiB
device 0 offset 0x400000, size 0x10000
SF: 65536 bytes @ 0x400000 Read: OK
ubi0: attaching mtd2
ubi0: scanning is finished
ubi0: attached mtd2 (name "mtd=0", size 80 MiB)
ubi0: PEB size: 262144 bytes (256 KiB), LEB size: 253952 bytes
ubi0: min./max. I/O unit sizes: 4096/4096, sub-page size 4096
ubi0: VID header offset: 4096 (aligned 4096), data offset: 8192
ubi0: good PEBs: 320, bad PEBs: 0, corrupted PEBs: 0
ubi0: user volume: 3, internal volumes: 1, max. volumes count: 128
ubi0: max/mean erase counter: 4/3, WL threshold: 4096, image sequence number: 950208210
ubi0: available PEBs: 6, total reserved PEBs: 314, PEBs reserved for bad PEB handling: 40
Read 0 bytes from volume kernel to 50000000
No size specified -> Using max size (5002196)
## Loading kernel from FIT Image at 50000000 ...
   Using 'config-mi01.6' configuration
   Trying 'kernel-1' kernel subimage
     Description:  ARM64 OpenWrt Linux-5.4.213
     Type:         Kernel Image
     Compression:  lzma compressed
     Data Start:   0x500000e8
     Data Size:    3514244 Bytes = 3.4 MiB
     Architecture: AArch64
     OS:           Linux
     Load Address: 0x40080000
     Entry Point:  0x40080000
     Hash algo:    crc32
     Hash value:   33dc2ba1
     Hash algo:    sha1
     Hash value:   48452befeec4a0b5cefb04eaa99b6273d3f3bdf6
   Verifying Hash Integrity ... crc32+ sha1+
OK
## Loading fdt from FIT Image at 50000000 ...
   Using 'config-mi01.6' configuration
   Trying 'fdt-mi01.6' fdt subimage
     Description:  ARM64 OpenWrt qcom_mixx device tree blob
     Type:         Flat Device Tree
     Compression:  uncompressed
     Data Start:   0x50376278
     Data Size:    61214 Bytes = 59.8 KiB
     Architecture: AArch64
     Hash algo:    crc32
     Hash value:   7fa5b365
     Hash algo:    sha1
     Hash value:   7f14ddbd3ecfdb56787a2af843a9af501fdf0083
   Verifying Hash Integrity ... crc32+ sha1+
OK
   Booting using the fdt blob at 0x50376278
   Uncompressing Kernel Image ... OK
   Loading Device Tree to 484ee000, end 484fff1d ... OK
Could not find PCI0 in device tree
Could not find PCI2 in device tree
Using machid 0x8060000 from environment
  
Starting kernel ...
  
Jumping to AARCH64 kernel via monitor
/lib/preinit/02_sysinfo: line 7: warning: command substitution: ignored null byte in input
touch: /etc/config/network: Read-only file system
Error opening /etc/board.json
Error opening /etc/board.json
touch: /etc/config/skb_recycler: Read-only file system
uci: Entry not found
uci: Entry not found
uci: Entry not found
uci: Entry not found
uci: Entry not found
Loading cnss2:
 WIFI FW mount is successful
No PFM license files in partition to load
Disable Network Reload 0
acfg_tool: Issuing blocking call to wait for events
Disable Network Reload 0
qcawifi configuration is disable
***Service Aware Wifi: 0 in Miami platform***
MLD Single Netdev is ENABLED
Setting peer_ext_stats params - stats_max_window:10, stats_max_packets_per_window:1000
Setting sawf params - sawf_msduq_tid_skid:1, sawf_msduq_reclaim:1, sawf_reclaim_timer:20
*****cnssdaemon pid=415*********
QDSS will be started soon after mode message is sent to FW.
No Direct-Attach chipsets found.
Number of Umac reset irqs detected : 2 and number of cpus detected 4
Assigning Umac reset 91 to cpu# 0
Assigning Umac reset 132 to cpu# 1
***Disabling NSS OL for IPQ95xx***
acfg_tool: Issuing blocking call to wait for events
Disable Network Reload 0
Default Service Class Count: 8
Custom Service Class Count: 20
qcawifi qcawificfg80211 disable radio wifi0
qcawifi qcawificfg80211 disable radio wifi1
qcawifi qcawificfg80211 disable radio wifi2
Deleting mld-wifi0
MLD Single Netdev is ENABLED: Add MLD Interface
qcawifi qcawificfg80211 disable radio wifi0
qcawifi qcawificfg80211 disable radio wifi1
qcawifi qcawificfg80211 disable radio wifi2
MLD Single Netdev is ENABLED
MLD Single Netdev is ENABLED
MLD Single Netdev is ENABLED
MLD Single Netdev is ENABLED: Add MLD to Bridge
MLD Single Netdev is ENABLED: Add MLD to Bridge
Default Service Class Count: 8
Custom Service Class Count: 20
SLA Count: 10
Start EnterpriseWLAN system daemon....
.mld-w     no private ioctls.
  
mld-w     no private ioctls.
  
Applying system configuration file, please wait...
...............................Number of Umac reset irqs detected : 2 and number of cpus detected 4
Assigning Umac reset 91 to cpu# 0
Assigning Umac reset 132 to cpu# 1
........Number of Umac reset irqs detected : 2 and number of cpus detected 4
Assigning Umac reset 91 to cpu# 0
Assigning Umac reset 132 to cpu# 1
........Number of Umac reset irqs detected : 2 and number of cpus detected 4
Assigning Umac reset 91 to cpu# 0
Assigning Umac reset 132 to cpu# 1
....EnterpriseWLAN system is configured successfully with startup-config.conf
netopeer-server start
**** Platform Name: ap-mi01.6 *****
Copy ART caldata from /dev/mtdblock17 to /tmp/virtual_art.bin
  
Welcome to WBE530
  
Username: Number of Umac reset irqs detected : 2 and number of cpus detected 4
Assigning Umac reset 91 to cpu# 0
Assigning Umac reset 132 to cpu# 1
Number of Umac reset irqs detected : 2 and number of cpus detected 4
Assigning Umac reset 91 to cpu# 0
Assigning Umac reset 132 to cpu# 1
28 Aug 20:55:19 ntp_intres[7054]: blocking_getaddrinfo can not queue response
Number of Umac reset irqs detected : 2 and number of cpus detected 4
Assigning Umac reset 91 to cpu# 0
Assigning Umac reset 132 to cpu# 1
Username:
Welcome to WBE530
Username:
~~~

## OpenWRT firmware boot (as of 11Dec2026)

~~~
root@zyxel_wbe530:~# dmesg
[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x51af8014]
[    0.000000] Linux version 6.18.55 (hernan@pulgosahost) (aarch64-openwrt-linux-musl-gcc (OpenWrt GCC 14.4.0) 14.4.0, GNU ld (GNU Binutils) 2.46.1) #0 SMP Fri Dec 11 23:19:28 2026
[    0.000000] Machine model: Zyxel WBE530
[    0.000000] OF: reserved mem: 0x000000004a100000..0x000000004a4fffff (4096 KiB) nomap non-reusable bootloader@4a100000
[    0.000000] OF: reserved mem: 0x000000004a500000..0x000000004a5fffff (1024 KiB) nomap non-reusable sbl@4a500000
[    0.000000] OF: reserved mem: 0x000000004a600000..0x000000004a7fffff (2048 KiB) nomap non-reusable tz@4a600000
[    0.000000] OF: reserved mem: 0x000000004a800000..0x000000004a8fffff (1024 KiB) nomap non-reusable smem@4a800000
[    0.000000] OF: reserved mem: 0x000000004a900000..0x000000004cbfffff (35840 KiB) nomap non-reusable wcss@4a900000
[    0.000000] OF: reserved mem: 0x000000004b500000..0x000000004cbfffff (23552 KiB) nomap non-reusable host-ddr@4b500000
[    0.000000] OF: reserved mem: 0x000000004cc00000..0x000000004ccfffff (1024 KiB) nomap non-reusable m3_dump@4cc00000
[    0.000000] OF: reserved mem: 0x000000004cd00000..0x000000004cdfffff (1024 KiB) nomap non-reusable q6_etr_dump@1
[    0.000000] OF: reserved mem: 0x000000004ce00000..0x000000004d2fffff (5120 KiB) nomap non-reusable q6_caldb_region@4ce00000
[    0.000000] OF: reserved mem: 0x000000004db00000..0x000000004ecfffff (18432 KiB) nomap non-reusable mlo_global_mem_0@4db00000
[    0.000000] OF: reserved mem: 0x0000000051f00000..0x00000000550fffff (51200 KiB) nomap non-reusable qcn9224_pcie1@51f00000
[    0.000000] OF: reserved mem: OVERLAP DETECTED!
[    0.000000] wcss@4a900000 (0x000000004a900000--0x000000004cc00000) overlaps with host-ddr@4b500000 (0x000000004b500000--0x000000004cc00000)
[    0.000000] Zone ranges:
[    0.000000]   DMA      [mem 0x0000000040000000-0x000000007fffffff]
[    0.000000]   DMA32    empty
[    0.000000]   Normal   empty
[    0.000000] Movable zone start for each node
[    0.000000] Early memory node ranges
[    0.000000]   node   0: [mem 0x0000000040000000-0x000000004a0fffff]
[    0.000000]   node   0: [mem 0x000000004a100000-0x000000004d2fffff]
[    0.000000]   node   0: [mem 0x000000004d300000-0x000000004dafffff]
[    0.000000]   node   0: [mem 0x000000004db00000-0x000000004ecfffff]
[    0.000000]   node   0: [mem 0x000000004ed00000-0x0000000051efffff]
[    0.000000]   node   0: [mem 0x0000000051f00000-0x00000000550fffff]
[    0.000000]   node   0: [mem 0x0000000055100000-0x000000007fffffff]
[    0.000000] Initmem setup node 0 [mem 0x0000000040000000-0x000000007fffffff]
[    0.000000] psci: probing for conduit method from DT.
[    0.000000] psci: PSCIv1.0 detected in firmware.
[    0.000000] psci: Using standard PSCI v0.2 function IDs
[    0.000000] psci: MIGRATE_INFO_TYPE not supported.
[    0.000000] psci: SMC Calling Convention v1.0
[    0.000000] percpu: Embedded 20 pages/cpu s44120 r8192 d29608 u81920
[    0.000000] pcpu-alloc: s44120 r8192 d29608 u81920 alloc=20*4096
[    0.000000] pcpu-alloc: [0] 0 [0] 1 [0] 2 [0] 3
[    0.000000] Detected VIPT I-cache on CPU0
[    0.000000] CPU features: detected: Spectre-v4
[    0.000000] alternatives: applying boot alternatives
[    0.000000] Kernel command line: console=ttyMSM0,115200n8 ubi.mtd=0 ubi.block=0,ubi_rootfs root=/dev/ubiblock0_1 rootfstype=squashfs rootwait
[    0.000000] printk: log buffer data + meta data: 131072 + 458752 = 589824 bytes
[    0.000000] Dentry cache hash table entries: 131072 (order: 8, 1048576 bytes, linear)
[    0.000000] Inode-cache hash table entries: 65536 (order: 7, 524288 bytes, linear)
[    0.000000] software IO TLB: SWIOTLB bounce buffer size adjusted to 1MB
[    0.000000] software IO TLB: area num 4.
[    0.000000] software IO TLB: mapped [mem 0x000000007eb2c000-0x000000007ec2c000] (1MB)
[    0.000000] Built 1 zonelists, mobility grouping on.  Total pages: 262144
[    0.000000] mem auto-init: stack:off, heap alloc:off, heap free:off
[    0.000000] SLUB: HWalign=64, Order=0-3, MinObjects=0, CPUs=4, Nodes=1
[    0.000000] rcu: Hierarchical RCU implementation.
[    0.000000] 	Tracing variant of Tasks RCU enabled.
[    0.000000] rcu: RCU calculated value of scheduler-enlistment delay is 10 jiffies.
[    0.000000] RCU Tasks Trace: Setting shift to 2 and lim to 1 rcu_task_cb_adjust=1 rcu_task_cpu_ids=4.
[    0.000000] NR_IRQS: 64, nr_irqs: 64, preallocated irqs: 0
[    0.000000] Root IRQ handler: gic_handle_irq
[    0.000000] GICv2m: range[mem 0x0b00c000-0x0b00cffc], SPI[640:671]
[    0.000000] GICv2m: range[mem 0x0b00d000-0x0b00dffc], SPI[672:703]
[    0.000000] GICv2m: range[mem 0x0b00e000-0x0b00effc], SPI[704:735]
[    0.000000] rcu: srcu_init: Setting srcu_struct sizes based on contention.
[    0.000000] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 19112604462750000 ns
[    0.000000] arch_timer: cp15 timer running at 24.00MHz (virt).
[    0.000000] clocksource: arch_sys_counter: mask: 0xffffffffffffff max_cycles: 0x588fe9dc0, max_idle_ns: 440795202592 ns
[    0.000000] sched_clock: 56 bits at 24MHz, resolution 41ns, wraps every 4398046511097ns
[    0.000131] Calibrating delay loop (skipped), value calculated using timer frequency.. 48.00 BogoMIPS (lpj=240000)
[    0.000143] pid_max: default: 32768 minimum: 301
[    0.004283] Mount-cache hash table entries: 2048 (order: 2, 16384 bytes, linear)
[    0.004298] Mountpoint-cache hash table entries: 2048 (order: 2, 16384 bytes, linear)
[    0.014069] rcu: Hierarchical SRCU implementation.
[    0.014079] rcu: 	Max phase no-delay instances is 1000.
[    0.014365] Timer migration: 1 hierarchy levels; 8 children per group; 1 crossnode level
[    0.014781] smp: Bringing up secondary CPUs ...
[    0.016004] Detected VIPT I-cache on CPU1
[    0.016171] CPU1: Booted secondary processor 0x0000000001 [0x51af8014]
[    0.017661] Detected VIPT I-cache on CPU2
[    0.017821] CPU2: Booted secondary processor 0x0000000002 [0x51af8014]
[    0.019316] Detected VIPT I-cache on CPU3
[    0.019474] CPU3: Booted secondary processor 0x0000000003 [0x51af8014]
[    0.019617] smp: Brought up 1 node, 4 CPUs
[    0.019626] SMP: Total of 4 processors activated.
[    0.019630] CPU: All CPU(s) started at EL1
[    0.019634] CPU features: detected: 32-bit EL0 Support
[    0.019639] CPU features: detected: CRC32 instructions
[    0.019694] alternatives: applying system-wide alternatives
[    0.019909] CPU features: emulated: Privileged Access Never (PAN) using TTBR0_EL1 switching
[    0.020247] Memory: 887652K/1048576K available (9600K kernel code, 960K rwdata, 3204K rodata, 960K init, 287K bss, 157432K reserved, 0K cma-reserved)
[    0.027483] posixtimers hash table entries: 2048 (order: 3, 32768 bytes, linear)
[    0.027571] futex hash table entries: 1024 (65536 bytes on 1 NUMA nodes, total 64 KiB, linear).
[    0.027649] 28960 pages in range for non-PLT usage
[    0.027654] 520480 pages in range for PLT usage
[    0.030003] pinctrl core: initialized pinctrl subsystem
[    0.032265] NET: Registered PF_NETLINK/PF_ROUTE protocol family
[    0.032803] DMA: preallocated 128 KiB GFP_KERNEL pool for atomic allocations
[    0.032843] DMA: preallocated 128 KiB GFP_KERNEL|GFP_DMA pool for atomic allocations
[    0.032876] DMA: preallocated 128 KiB GFP_KERNEL|GFP_DMA32 pool for atomic allocations
[    0.033304] thermal_sys: Registered thermal governor 'step_wise'
[    0.033362] cpuidle: using governor menu
[    0.033575] ASID allocator initialised with 65536 entries
[    0.039694] /soc@0/phy@4b1000: Fixed dependency cycle(s) with /soc@0/clock-controller@1800000
[    0.039735] /soc@0/clock-controller@1800000: Fixed dependency cycle(s) with /soc@0/phy@4b1000
[    0.039896] /soc@0/interrupt-controller@b000000: Fixed dependency cycle(s) with /soc@0/interrupt-controller@b000000
[    0.039935] /soc@0/wifi@c000000: Fixed dependency cycle(s) with /soc@0/pcie@18000000/pcie@0/pcie@0
[    0.040012] /soc@0/pcie@18000000/pcie@0/pcie@0: Fixed dependency cycle(s) with /soc@0/wifi@c000000
[    0.040968] /soc@0/phy@4b1000: Fixed dependency cycle(s) with /soc@0/clock-controller@1800000
[    0.042986] /soc@0/phy@4b1000: Fixed dependency cycle(s) with /soc@0/clock-controller@1800000
[    0.043204] /soc@0/clock-controller@1800000: Fixed dependency cycle(s) with /soc@0/phy@4b1000
[    0.049089] /soc@0/wifi@c000000: Fixed dependency cycle(s) with /soc@0/pcie@18000000/pcie@0/pcie@0
[    0.049982] /soc@0/pcie@18000000/pcie@0/pcie@0: Fixed dependency cycle(s) with /soc@0/wifi@c000000
[    0.073242] SCSI subsystem initialized
[    0.073458] usbcore: registered new interface driver usbfs
[    0.073498] usbcore: registered new interface driver hub
[    0.073534] usbcore: registered new device driver usb
[    0.074168] qcom_scm: convention: smc arm 64
[    0.079696] clocksource: Switched to clocksource arch_sys_counter
[    0.083944] NET: Registered PF_INET protocol family
[    0.084125] IP idents hash table entries: 16384 (order: 5, 131072 bytes, linear)
[    0.086580] tcp_listen_portaddr_hash hash table entries: 512 (order: 1, 8192 bytes, linear)
[    0.086604] Table-perturb hash table entries: 65536 (order: 6, 262144 bytes, linear)
[    0.086627] TCP established hash table entries: 8192 (order: 4, 65536 bytes, linear)
[    0.086717] TCP bind hash table entries: 8192 (order: 6, 262144 bytes, linear)
[    0.086990] TCP: Hash tables configured (established 8192 bind 8192)
[    0.087367] MPTCP token hash table entries: 1024 (order: 3, 24576 bytes, linear)
[    0.087549] UDP hash table entries: 512 (order: 3, 32768 bytes, linear)
[    0.087607] UDP-Lite hash table entries: 512 (order: 3, 32768 bytes, linear)
[    0.088245] NET: Registered PF_UNIX/PF_LOCAL protocol family
[    0.088286] PCI: CLS 0 bytes, default 64
[    0.089934] workingset: timestamp_bits=46 max_order=18 bucket_order=0
[    0.090535] squashfs: version 4.0 (2009/01/31) Phillip Lougher
[    0.090542] jffs2: version 2.2 (NAND) (SUMMARY) (LZMA) (RTIME) (CMODE_PRIORITY) (c) 2001-2006 Red Hat, Inc.
[    0.105566] qcom-pcie 18000000.pcie: host bridge /soc@0/pcie@18000000 ranges:
[    0.105638] qcom-pcie 18000000.pcie:       IO 0x0018200000..0x00182fffff -> 0x0000000000
[    0.105667] qcom-pcie 18000000.pcie:      MEM 0x0018300000..0x001fffffff -> 0x0018300000
[    0.110994] Serial: 8250/16550 driver, 2 ports, IRQ sharing disabled
[    0.111962] msm_serial 78af000.serial: msm_serial: detected port #0
[    0.112063] msm_serial 78af000.serial: uartclk = 1843199
[    0.112620] 78af000.serial: ttyMSM0 at MMIO 0x78af000 (irq = 18, base_baud = 115199) is a MSM
[    0.112698] msm_serial: console setup on port #0
[    0.112745] printk: legacy console [ttyMSM0] enabled
[    0.231200] qcom-pcie 18000000.pcie: iATU: unroll T, 8 ob, 8 ib, align 4K, limit 1024G
[    0.242748] msm_serial: driver initialized
[    0.469659] qcom-pcie 18000000.pcie: PCIe Gen.3 x2 link up
[    1.056916] qcom-pcie 18000000.pcie: PCI host bridge to bus 0001:00
[    1.062016] pci_bus 0001:00: root bus resource [bus 00-ff]
[    1.068162] pci_bus 0001:00: root bus resource [io  0x0000-0xfffff]
[    1.073728] pci_bus 0001:00: root bus resource [mem 0x18300000-0x1fffffff]
[    1.079964] pci 0001:00:00.0: [17cb:1005] type 01 class 0x060400 PCIe Root Port
[    1.086840] pci 0001:00:00.0: BAR 0 [mem 0x00000000-0x00000fff]
[    1.094039] pci 0001:00:00.0: BAR 1 [mem 0x00000000-0x0000ffff]
[    1.099940] pci 0001:00:00.0: PCI bridge to [bus 01-ff]
[    1.105837] pci 0001:00:00.0:   bridge window [io  0x0000-0x0fff]
[    1.111052] pci 0001:00:00.0:   bridge window [mem 0x00000000-0x000fffff]
[    1.117298] pci 0001:00:00.0:   bridge window [mem 0x00000000-0x000fffff 64bit pref]
[    1.124127] pci 0001:00:00.0: PME# supported from D0 D3hot D3cold
[    1.132122] /soc@0/pcie@18000000/pcie@0/pcie@0: Fixed dependency cycle(s) with /soc@0/wifi@c000000
[    1.140589] pci 0001:01:00.0: [17cb:1109] type 00 class 0x028000 PCIe Endpoint
[    1.146906] pci 0001:01:00.0: BAR 0 [mem 0x00000000-0x001fffff 64bit]
[    1.154378] pci 0001:01:00.0: PME# supported from D0 D3hot D3cold
[    1.160892] /soc@0/wifi@c000000: Fixed dependency cycle(s) with /soc@0/pcie@18000000/pcie@0/pcie@0
[    1.166588] /soc@0/pcie@18000000/pcie@0/pcie@0: Fixed dependency cycle(s) with /soc@0/wifi@c000000
[    1.175531] pci 0001:00:00.0: bridge window [mem 0x18400000-0x185fffff]: assigned
[    1.184322] pci 0001:00:00.0: BAR 1 [mem 0x18300000-0x1830ffff]: assigned
[    1.191871] pci 0001:00:00.0: BAR 0 [mem 0x18310000-0x18310fff]: assigned
[    1.198638] pci 0001:01:00.0: BAR 0 [mem 0x18400000-0x185fffff 64bit]: assigned
[    1.205449] pci 0001:00:00.0: PCI bridge to [bus 01-ff]
[    1.212528] pci 0001:00:00.0:   bridge window [mem 0x18400000-0x185fffff]
[    1.217733] pci_bus 0001:00: resource 4 [io  0x0000-0xfffff]
[    1.224680] pci_bus 0001:00: resource 5 [mem 0x18300000-0x1fffffff]
[    1.230410] pci_bus 0001:01: resource 1 [mem 0x18400000-0x185fffff]
[    1.239104] pcieport 0001:00:00.0: PME: Signaling with IRQ 20
[    1.242971] pcieport 0001:00:00.0: AER: enabled with IRQ 20
[    1.247643] loop: module loaded
[    1.257660] spi-nand spi0.0: Macronix SPI NAND was found.
[    1.257701] spi-nand spi0.0: 512 MiB, block size: 256 KiB, page size: 4096, OOB size: 256
[    1.262913] 6 fixed-partitions partitions found on MTD device spi0.0
[    1.270781] Creating 6 MTD partitions on "spi0.0":
[    1.277190] 0x000000000000-0x000005000000 : "rootfs"
[    1.364352] mtd: setting mtd0 (rootfs) as root device
[    1.365203] mtdsplit: no squashfs found in "rootfs"
[    1.368397] 0x000005000000-0x00000a000000 : "rootfs_1"
[    1.455253] 0x00000a000000-0x000011800000 : "rootfs_data"
[    1.578056] 0x000011800000-0x000014140000 : "logs"
[    1.620669] 0x000014200000-0x000016000000 : "myzyxel"
[    1.651775] 0x000016000000-0x000020000000 : "gw_data"
[    1.818683] spi_qup 78b5000.spi: IN:block:16, fifo:64, OUT:block:16, fifo:64
[    1.819429] spi-nor spi1.0: supply vcc not found, using dummy regulator
[    1.826637] 19 fixed-partitions partitions found on MTD device spi1.0
[    1.831169] Creating 19 MTD partitions on "spi1.0":
[    1.837740] 0x000000000000-0x000000080000 : "0:SBL1"
[    1.842983] 0x000000080000-0x000000090000 : "0:MIBIB"
[    1.848110] 0x000000090000-0x0000000a0000 : "0:BOOTCONFIG"
[    1.853032] 0x0000000a0000-0x000000210000 : "0:QSEE"
[    1.858386] 0x000000210000-0x000000220000 : "0:DEVCFG"
[    1.863537] 0x000000220000-0x000000240000 : "0:TME"
[    1.868434] 0x000000240000-0x000000250000 : "0:CDT"
[    1.873245] 0x000000250000-0x000000260000 : "0:APPSBLENV"
[    1.878076] 0x000000260000-0x000000300000 : "0:APPSBL"
[    1.883703] 0x000000300000-0x000000400000 : "0:ART"
[    1.888648] 0x000000400000-0x000000410000 : "0:BOOTCONFIG1"
[    1.893518] 0x000000410000-0x000000580000 : "0:QSEE_1"
[    1.899033] 0x000000580000-0x000000590000 : "0:DEVCFG_1"
[    1.904233] 0x000000590000-0x0000005b0000 : "0:TME_1"
[    1.909773] 0x0000005b0000-0x0000005c0000 : "0:CDT_1"
[    1.914630] 0x0000005c0000-0x000000660000 : "0:APPSBL_1"
[    1.919715] 0x000000660000-0x000000670000 : "mrd"
[    1.925073] 0x000000670000-0x000000680000 : "mrd_1"
[    1.929655] 0x000000680000-0x000001000000 : "reserved"
[    2.069481] qca8386 90000.mdio-1:10: qca8386: detected QCA8386 (id 0x17 rev 0x00)
[    2.069869] i2c_dev: i2c /dev entries driver
[    2.078581] sdhci: Secure Digital Host Controller Interface driver
[    2.080313] sdhci: Copyright(c) Pierre Ossman
[    2.086278] sdhci-pltfm: SDHCI platform and OF driver helper
[    2.091187] random: crng init done
[    2.091738] clocksource: arch_mmio_counter: mask: 0xffffffffffffff max_cycles: 0x588fe9dc0, max_idle_ns: 440795202592 ns
[    2.099686] arch-timer-mmio b120000.timer: mmio timer running at 24.00MHz (virt)
[    2.112535] remoteproc remoteproc0: releasing q6wcss
[    2.119915] NET: Registered PF_INET6 protocol family
[    2.123975] Segment Routing with IPv6
[    2.127974] In-situ OAM (IOAM) with IPv6
[    2.131622] NET: Registered PF_PACKET protocol family
[    2.135649] 8021q: 802.1Q VLAN Support v1.8
[    2.179706] qca8386 90000.mdio-1:10: qca8386: detected QCA8386 (id 0x17 rev 0x00)
[    2.183312] cpufreq: cpufreq_policy_online: CPU0: Running at unlisted initial frequency: 799999 kHz, changing to: 1100000 kHz
[    2.187368] remoteproc remoteproc0: q6wcss is available
[    2.199689] qca8386 90000.mdio-1:10: qca8386: detected QCA8386 (id 0x17 rev 0x00)
[    2.204808] qca8386 90000.mdio-1:10: qca8386: detected QCA8386 (id 0x17 rev 0x00)
[    2.210368] ubi0: attaching mtd0
[    2.713174] ubi0: scanning is finished
[    2.760147] ubi0: attached mtd0 (name "rootfs", size 80 MiB)
[    2.760182] ubi0: PEB size: 262144 bytes (256 KiB), LEB size: 253952 bytes
[    2.764874] ubi0: min./max. I/O unit sizes: 4096/4096, sub-page size 4096
[    2.771572] ubi0: VID header offset: 4096 (aligned 4096), data offset: 8192
[    2.778416] ubi0: good PEBs: 320, bad PEBs: 0, corrupted PEBs: 0
[    2.785195] ubi0: user volume: 3, internal volumes: 1, max. volumes count: 128
[    2.791451] ubi0: max/mean erase counter: 6/3, WL threshold: 4096, image sequence number: 1796853781
[    2.798470] ubi0: available PEBs: 0, total reserved PEBs: 320, PEBs reserved for bad PEB handling: 40
[    2.807778] ubi0: background thread "ubi_bgt0d" started, PID 702
[    2.809133] block ubiblock0_1: created from ubi0:1(rootfs)
[    2.823091] clk: Disabling unused clocks
[    2.831175] check access for rdinit=/init failed: -2, ignoring
[    2.839334] VFS: Mounted root (squashfs filesystem) readonly on device 254:0.
[    2.839746] Freeing unused kernel memory: 960K
[    2.845502] Run /sbin/init as init process
[    2.849803]   with arguments:
[    2.849807]     /sbin/init
[    2.849811]   with environment:
[    2.849815]     HOME=/
[    2.849819]     TERM=linux
[    3.003211] qcom_snand 79b0000.spi: Warning: due to hw limitation, the reported number of the corrected bits may be inaccurate
[    3.207331] init: Console is alive
[    3.207492] init: - watchdog -
[    4.052497] kmodloader: loading kernel modules from /etc/modules-boot.d/*
[    4.102940] gpio_button_hotplug: loading out-of-tree module taints kernel.
[    4.106350] qca8386 90000.mdio-1:10: qca8386: detected QCA8386 (id 0x17 rev 0x00)
[    4.111160] qca8386 90000.mdio-1:10: qca8386: detected QCA8386 (id 0x17 rev 0x00)
[    4.123325] ppe_offload: ipv6 self-test passed at index 1808
[    4.132120] dummy# (dummy): netif_napi_add_weight_locked() called with weight 128
[    4.132311] EDMA Hardware Configured
[    4.139408] qcom_ppe 3a000000.ethernet: EDMA configuration successful
[    4.142430] qcom_ppe 3a000000.ethernet eth0 (uninitialized): GMAC1 Using random MAC address - 4e:38:8f:f3:be:17
[    4.151963] qca8386 90000.mdio-1:10: qca8386: detected QCA8386 (id 0x17 rev 0x00)
[    4.167310] kmodloader: done loading kernel modules from /etc/modules-boot.d/*
[    4.168817] init: - preinit -
[    4.303803] qca8386 90000.mdio-1:10: qca8386 setup complete (CPU port + 4 user ports), FW_CTRL0=0x001004f0
[    4.309707] qca8386 90000.mdio-1:10: configuring for fixed/2500base-x link mode
[    4.340023] ------------[ cut here ]------------
[    4.340059] nss_cc_mac0_tx_clk_src: rcg didn't update its configuration.
[    4.340100] WARNING: CPU: 0 PID: 56 at drivers/clk/qcom/clk-rcg2.c:136 update_config+0xac/0xc0
[    4.350396] Modules linked in: leds_gpio xhci_plat_hcd xhci_pci xhci_hcd dwc3_qcom_legacy dwc3_qcom dwc3 qcom_ppe pcs_qcom_ipq9574 gpio_button_hotplug(O) ext4 mbcache jbd2 crc32c_cryptoapi
[    4.358829] CPU: 0 UID: 0 PID: 56 Comm: kworker/u16:3 Tainted: G           O        6.18.55 #0 NONE
[    4.375746] Tainted: [O]=OOT_MODULE
[    4.384851] Hardware name: Zyxel WBE530 (DT)
[    4.388066] Workqueue: events_power_efficient phylink_resolve
[    4.392582] pstate: 60400005 (nZCv daif +PAN -UAO -TCO -DIT -SSBS BTYPE=--)
[    4.398223] pc : update_config+0xac/0xc0
[    4.404991] lr : update_config+0xac/0xc0
[    4.409158] sp : ffffffc0811cbb60
[    4.413063] x29: ffffffc0811cbb60 x28: 0000000000000000 x27: 0000000012a05f20
[    4.416280] x26: 0000000000000000 x25: 0000000000000001 x24: 0000000000000001
[    4.423398] x23: ffffff8000049000 x22: 0000000002faf080 x21: ffffffc080bea750
[    4.430515] x20: ffffffc080e3d540 x19: 0000000000000000 x18: ffffffc080daff58
[    4.437633] x17: 0000000f7eb5f000 x16: 00000204421c060c x15: 0000000000000109
[    4.444752] x14: ffffffc0811cb960 x13: 00000000ffffffea x12: ffffffc080e07f00
[    4.451869] x11: ffffffc080daff58 x10: ffffffc080e07f58 x9 : 0000000000000001
[    4.458987] x8 : 0000000000000001 x7 : 0000000000017fe8 x6 : c0000000ffffefff
[    4.466106] x5 : 0000000000057fa8 x4 : 0000000000000000 x3 : ffffffc0811cb960
[    4.473224] x2 : ffffffc080dafe88 x1 : ffffffc080dafe88 x0 : 000000000000003c
[    4.480343] Call trace:
[    4.487455]  update_config+0xac/0xc0 (P)
[    4.489714]  clk_rcg2_set_parent+0x58/0x68
[    4.493880]  clk_change_rate+0x25c/0x298
[    4.497786]  clk_core_set_rate_nolock+0x154/0x260
[    4.501867]  clk_set_rate+0x38/0x14c
[    4.506466]  qca8386_phylink_mac_link_up+0x80/0x55c
[    4.510113]  phylink_resolve+0x17c/0x5cc
[    4.514713]  process_one_work+0x178/0x304
[    4.518881]  worker_thread+0x1a8/0x35c
[    4.522786]  kthread+0xe8/0x1b4
[    4.526432]  ret_from_fork+0x10/0x20
[    4.529471] ---[ end trace 0000000000000000 ]---
[    4.547987] qca8386 90000.mdio-1:10: Link is Up - 2.5Gbps/Full - flow control off
[    4.552650] qca8386 90000.mdio-1:10 lan (uninitialized): PHY [90000.mdio-1:03] driver [Qualcomm QCA8084] (irq=POLL)
[    4.629983] qca8386 90000.mdio-1:10 wan (uninitialized): PHY [90000.mdio-1:04] driver [Qualcomm QCA8084] (irq=POLL)
[    4.630814] qcom_ppe 3a000000.ethernet eth0: entered promiscuous mode
[    4.639314] DSA: tree 0 setup
[    5.524381] qcom_ppe 3a000000.ethernet eth0: configuring for fixed/2500base-x link mode
[    5.565941] qcom_ppe 3a000000.ethernet eth0: Link is Up - 2.5Gbps/Full - flow control off
[    5.569709] qca8386 90000.mdio-1:10 lan: configuring for phy/internal link mode
[    9.697940] UBIFS (ubi0:2): Mounting in unauthenticated mode
[    9.698064] UBIFS (ubi0:2): background thread "ubifs_bgt0_2" started, PID 910
[    9.954478] UBIFS (ubi0:2): UBIFS: mounted UBI device 0, volume 2, name "rootfs_data"
[    9.954523] UBIFS (ubi0:2): LEB size: 253952 bytes (248 KiB), min./max. I/O unit sizes: 4096 bytes/4096 bytes
[    9.961323] UBIFS (ubi0:2): FS size: 44441600 bytes (42 MiB, 175 LEBs), max 185 LEBs, journal size 2285568 bytes (2 MiB, 9 LEBs)
[    9.971204] UBIFS (ubi0:2): reserved for root: 2099086 bytes (2049 KiB)
[    9.982834] UBIFS (ubi0:2): media format: w5/r0 (latest is w5/r0), UUID AF72CC24-C204-4747-83A5-1C64EBE159B2, small LPT model
[    9.991286] mount_root: overlay filesystem has not been fully initialized yet
[   10.002527] mount_root: switching to ubifs overlay
[   10.012141] overlayfs: null uuid detected in lower fs '/', falling back to xino=off,index=off,nfs_export=off.
[   10.173091] urandom-seed: Seed file not found (/etc/urandom.seed)
[   10.408068] procd: - early -
[   10.408163] procd: - watchdog -
[   10.979227] procd: - watchdog -
[   10.979446] procd: - ubus -
[   11.056520] procd: - init -
[   11.517941] kmodloader: loading kernel modules from /etc/modules.d/*
[   11.618632] urngd: v1.0.2 started.
[   11.682435] zram: Added device: zram0
[   11.688968] Loading modules backported from Linux version v7.2-0-g8d3ae59288f1
[   11.689004] Backport generated by backports.git v5.15.58-1-198-g2580fa90cb79
[   11.706296] NET: Registered PF_QIPCRTR protocol family
[   11.803974] PPP generic driver version 2.4.2
[   11.804984] NET: Registered PF_PPPOX protocol family
[   11.821225] ath12k_wifi7_ahb c000000.wifi: Wi-Fi 7 Hardware name: ipq5332 hw1.0
[   11.849797] remoteproc remoteproc0: powering up q6wcss
[   11.991656] remoteproc remoteproc0: Booting fw image ath12k/IPQ5332/hw1.0/q6_fw0.mbn, size 893704
[   12.918975] qcom-wcss-secure-pil d100000.remoteproc: UserPD bootargs pid 2 firmware ath12k/IPQ5332/hw1.0/q6_fw1.mbn addr 0x4abfd000 size 0x4f9c40
[   12.998256] remoteproc remoteproc0: remote processor q6wcss is now up
[   13.000521] ath12k_wifi7_pci 0001:01:00.0: BAR 0 [mem 0x18400000-0x185fffff 64bit]: assigned
[   13.003736] ath12k_wifi7_pci 0001:01:00.0: enabling device (0000 -> 0002)
[   13.012267] ath12k_wifi7_pci 0001:01:00.0: firmware memory mode 1 from device tree
[   13.018880] ath12k_wifi7_pci 0001:01:00.0: Wi-Fi 7 Hardware name: qcn9274 hw2.0
[   13.026880] ath12k_wifi7_pci 0001:01:00.0: MSI vectors: 16
[   14.605807] mhi mhi0: Requested to power ON
[   14.605864] mhi mhi0: Power on setup success
[   14.737639] mhi mhi0: Wait for device to enter SBL or Mission mode
[   15.555075] ath12k_wifi7_ahb c000000.wifi: WSI group 0: MLO enabled for 2 devices
[   15.556699] kmodloader: done loading kernel modules from /etc/modules.d/*
[   15.557378] ath12k_wifi7_ahb c000000.wifi: QMI fixed memory type 4 addr 0x000000004ce00000 size 4194304
[   15.568354] ath12k_wifi7_ahb c000000.wifi: QMI fixed memory type 2 addr 0x000000004b500000 size 262144
[   15.577578] ath12k_wifi7_ahb c000000.wifi: QMI fixed memory type 3 addr 0x000000004cc00000 size 1048576
[   15.609607] ath12k_wifi7_ahb c000000.wifi: mapped fixed MLO memory addr 0x000000004db00000 size 18874368
[   15.609683] ath12k_wifi7_ahb c000000.wifi: QMI fixed memory type 8 addr 0x000000004db00000 size 12845056
[   15.625255] ath12k_wifi7_ahb c000000.wifi: chip_id 0x0 chip_family 0xb board_id 0x12 soc_id 0x201a0101
[   15.627659] ath12k_wifi7_ahb c000000.wifi: fw_version 0x160804f6 fw_build_timestamp 2026-01-16 13:08 fw_build_id QC_IMAGE_VERSION_STRING=WLAN.WBE.1.6-01270-QCAHKSWPL_SILICONZ-1
[   16.082283] ath12k_wifi7_ahb c000000.wifi: ignoring unsupported dma ring module id 3
[   16.126308] ath12k_wifi7_pci 0001:01:00.0: using fixed PCI host DDR addr 0x0000000051f00000 size 0x0000000003200000 used 33857536
[   16.131326] ath12k_wifi7_pci 0001:01:00.0: chip_id 0x0 chip_family 0xb board_id 0x1019 soc_id 0x401a2200
[   16.136953] ath12k_wifi7_pci 0001:01:00.0: fw_version 0x160804f6 fw_build_timestamp 2026-01-16 12:43 fw_build_id QC_IMAGE_VERSION_STRING=WLAN.WBE.1.6-01270-QCAHKSWPL_SILICONZ-1
[   16.799419] zram0: detected capacity change from 0 to 890880
[   16.822375] Adding 445436k swap on /dev/zram0.  Priority:100 extents:1 across:445436k SSDsc
[   17.848215] ath12k_wifi7_pci 0001:01:00.0: ignoring unsupported dma ring module id 2
[   17.848261] ath12k_wifi7_pci 0001:01:00.0: ignoring unsupported dma ring module id 2
[   17.855106] ath12k_wifi7_pci 0001:01:00.0: ignoring unsupported dma ring module id 3
[   17.862770] ath12k_wifi7_pci 0001:01:00.0: ignoring unsupported dma ring module id 3
[   17.992338] ath12k_wifi7_ahb c000000.wifi: firmware supports 292 ML peer IDs, group limit 292
[   17.993651] ath12k_wifi7_pci 0001:01:00.0: firmware supports 292 ML peer IDs, group limit 292
[   18.000115] ath12k_wifi7_pci 0001:01:00.0: firmware supports 292 ML peer IDs, group limit 292
[   18.300060] qcom_ppe 3a000000.ethernet eth0: Link is Down
[   18.302290] qcom_ppe 3a000000.ethernet eth0: configuring for fixed/2500base-x link mode
[   18.317237] qcom_ppe 3a000000.ethernet eth0: Link is Up - 2.5Gbps/Full - flow control off
[   18.322947] qca8386 90000.mdio-1:10 lan: configuring for phy/internal link mode
[   18.324844] br-lan: port 1(lan) entered blocking state
[   18.331616] br-lan: port 1(lan) entered disabled state
[   18.336768] qca8386 90000.mdio-1:10 lan: entered allmulticast mode
[   18.341927] qcom_ppe 3a000000.ethernet eth0: entered allmulticast mode
[   18.352041] qca8386 90000.mdio-1:10 lan: entered promiscuous mode
[   18.369228] qca8386 90000.mdio-1:10 wan: configuring for phy/internal link mode
[   18.429884] br-lan: port 2(wan) entered blocking state
[   18.429934] br-lan: port 2(wan) entered disabled state
[   18.433978] qca8386 90000.mdio-1:10 wan: entered allmulticast mode
[   18.468873] qca8386 90000.mdio-1:10 wan: entered promiscuous mode
[   18.481038] qca8386 90000.mdio-1:10 wan: Link is Up - 1Gbps/Full - flow control rx/tx
[   18.481133] br-lan: port 2(wan) entered blocking state
[   18.487863] br-lan: port 2(wan) entered forwarding state
[   19.517577] br-lan: port 3(phy0.0-ap0) entered blocking state
[   19.517624] br-lan: port 3(phy0.0-ap0) entered disabled state
[   19.522438] ath12k_wifi7_ahb c000000.wifi phy0.0-ap0: entered allmulticast mode
[   19.529449] ath12k_wifi7_ahb c000000.wifi phy0.0-ap0: entered promiscuous mode
[   19.609980] br-lan: port 3(phy0.0-ap0) entered blocking state
[   19.610026] br-lan: port 3(phy0.0-ap0) entered forwarding state
[   19.906177] br-lan: port 4(ap-mld0) entered blocking state
[   19.906222] br-lan: port 4(ap-mld0) entered disabled state
[   19.910896] ath12k_wifi7_ahb c000000.wifi ap-mld0: entered allmulticast mode
[   19.916552] ath12k_wifi7_ahb c000000.wifi ap-mld0: entered promiscuous mode
[   20.739247] br-lan: port 4(ap-mld0) entered blocking state
[   20.739296] br-lan: port 4(ap-mld0) entered forwarding state
[   20.871998] br-lan: port 5(phy0.2-ap1) entered blocking state
[   20.872041] br-lan: port 5(phy0.2-ap1) entered disabled state
[   20.876775] ath12k_wifi7_ahb c000000.wifi phy0.2-ap1: entered allmulticast mode
[   20.882780] ath12k_wifi7_ahb c000000.wifi phy0.2-ap1: entered promiscuous mode
[   20.890184] br-lan: port 5(phy0.2-ap1) entered blocking state
[   20.896900] br-lan: port 5(phy0.2-ap1) entered forwarding state
[   20.903837] ath12k_wifi7_ahb c000000.wifi phy0.2-ap1: left allmulticast mode
[   20.908442] ath12k_wifi7_ahb c000000.wifi phy0.2-ap1: left promiscuous mode
[   20.915827] br-lan: port 5(phy0.2-ap1) entered disabled state
[   20.924166] br-lan: port 5(phy0.2-ap1) entered blocking state
[   20.928295] br-lan: port 5(phy0.2-ap1) entered disabled state
[   20.934102] ath12k_wifi7_ahb c000000.wifi phy0.2-ap1: entered allmulticast mode
[   20.939967] ath12k_wifi7_ahb c000000.wifi phy0.2-ap1: entered promiscuous mode
[   20.968842] br-lan: port 5(phy0.2-ap1) entered blocking state
[   20.968886] br-lan: port 5(phy0.2-ap1) entered forwarding state
root@zyxel_wbe530:~#
~~~
