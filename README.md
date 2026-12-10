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

For me, home user is working, but there are still many issues or features to add so expect changes.

| Subsystem | State |
|---|---|
| Boot / procd / SSH | ✅ working |
| LAN (QCA8386 via DSA + EDMA/PPE) | ✅working, links at 1G/2.5G |
| VLANs (bridge-vlan on DSA) | ✅ working |
| PPE hardware flow offload | ✅ working |
| Wi-Fi 7, all three bands | ✅ working (requires country to be set on first boot) |
| MLO (AP MLD across 2.4/5/6 GHz) | ✅ working |
| NAND sysupgrade + return to stock | ✅ working |
| PoE+ (IEEE 802.3at) | ✅ working |
| Ethernet leds | ✅ working |
| Device top only led | ✅ working |
| DFS | ✅ working $*^1$ |
| Reboot/reset button (gpio17) | ✅ working (1 sec press reboot, 10 sec factory resset) |
| 802.11k / 802.11v | ⚠️ testing pending to understand wheter it works as expected or not |
| Clean boot log (dmesg) $*^2$ | ⚠️ partially, still an issue regarding "nss_cc_mac0_tx_clk_src: rcg didn't update its configuration" |
 | /etc/fw_env.config | ❌ Not working |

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

For refference, this is my working image:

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

When using the WBE530 in routed/NAT mode at 2.5 Gbps, enable hardware flow offloading (`qcom_ppe`) and multi-core packet steering:

```sh
uci set firewall.@defaults[0].flow_offloading='1'
uci set firewall.@defaults[0].flow_offloading_hw='1'
uci commit firewall
/etc/init.d/firewall restart

uci set network.globals.packet_steering='1'
uci commit network
/etc/init.d/network reload
```

## Links

- Forum thread: TBD
- Device source code: https://github.com/cthulux/openwrt-wbe530/tree/zyxel-wbe530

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
