+++
title = 'The Mortal Q7 Box Said Allwinner H313. Linux Found a Rockchip RK3518'
date = 2026-12-14T18:00:00-03:00
draft = false
+++

The first time I got a perfect SHA-256 match on the microSD card, I thought I was done. I unplugged the TV box, pushed the card into its slot, plugged the power back in and watched the Google TV logo appear. Again.

I had spent time troubleshooting the card reader. The clue I needed was sitting in an Android recovery log.

## Advertised vs. measured on my MORTAL Q7

| Component | Printed on the box or label | What I found on this unit |
| --- | --- | --- |
| Processor | Allwinner H313 | **Rockchip RK3518**, identified in the stock kernel log |
| CPU | Quad-core Cortex-A53 | **4 Cortex-A53 cores**, ARM64, 1.20–1.416 GHz reported by `lscpu` |
| Internal storage | 128 GB | **7.28 GiB** (7,818,182,656 bytes), QN16BB eMMC, HS200 |
| RAM | 8 GB | **1.44 GiB usable** in Debian. Physical capacity unverified |
| Wi-Fi | Wi-Fi 6 | AIC8800D80 firmware loaded. Wireless performance untested |

**Working image:** [Download the exact TVBian R69-1 image I tested (117.6 MiB)](https://github.com/JunioDutra/mortal-q7/releases/download/tvbian-2026-12-14/tvbian-r69-1-trixie-2026-12-14.img.xz) · [Release notes](https://github.com/JunioDutra/mortal-q7/releases/tag/tvbian-2026-12-14) · [Original TVBian project](https://github.com/sormy/tvbian)

I verified a cold boot from microSD and then a second boot from internal storage with the card removed. Check your own `last_kmsg` before choosing an image. The Q7 name alone won't tell you which processor is inside.

## What I bought

The label on the bottom of my **MORTAL Q7** says **8 GB RAM** and **128 GB ROM**. The front of the purple retail box says “Allwinner H313 Quadcore cortex-A53.” I wanted a small Linux machine for my homelab, so I kept the stock Android installation off my network and tried booting from microSD.

I bought it from [AliExpress store 1104305406](https://www.aliexpress.com/store/1104305406). The [original listing, item 1005010339708795](https://pt.aliexpress.com/item/1005010339708795.html), was gone by the time I wrote this. The specifications quoted here come from the packaging and the label on my unit.

The most convincing number was the byte count. Even in decimal units, the eMMC exposes only 7.82 GB, about **6.1% of the advertised 128 GB**. Changing units from GB to GiB can't explain that gap.

The 7.28 GiB figure is for the entire eMMC user area, before subtracting space for Debian. The RAM figure is what Linux can use. I haven't established the physical capacity or memory type from the chips. The TVBian project documents a [different R69-1 sample with 16 GB of eMMC](https://github.com/sormy/tvbian/blob/main/docs/r69-1/board.md). Mine has roughly half that. Even a matching device name leaves room for different hardware.

## Two separate problems

When I wrote the compressed Armbian image with Balena CLI, verification failed. Changing cards and readers produced the same pair of mismatched checksums. I decompressed the image, wrote it directly and hashed the same number of bytes read back from the card. They matched.

That fixed the write. The box still went straight to Android. A verified MiniArch image for the H313 did exactly the same thing. Both images were built for the processor printed on the box.

On my unit there's a small switch inside the AV jack. Holding it with a plastic tip while connecting power brought up Android Recovery. The header said `google/R69-1/R69-1`. Under **View recovery logs**, `last_log` gave me little to work with. In `last_kmsg` I found this line from the original kernel.

```text
OF: fdt: Machine model: Rockchip RK3518 EVB1 DDR4 V10 Board
```

That was the turning point. The kernel was describing a Rockchip board. I used the recovery menu only to read the log. The **Apply update from SD card** option is for Android updates.

## Why TVBian worked

TVBian ships Debian with a bootloader, kernel, drivers and device tree selected for specific TV boxes. The device tree describes how the board connects things like storage and network controllers. The project also maintains a signed APT repository for its packages. [TVBian project](https://github.com/sormy/tvbian)

I picked the **R69-1** image. With the box unplugged, I inserted the card and turned it on normally, leaving the AV button alone. This time the TV showed the login prompt.

```text
TVBian (Debian GNU/Linux 13) r69-1 tty1
r69-1 login:
```

I could use a USB keyboard and HDMI to inspect the hardware while Android was still on the internal drive. Once Debian was running, I checked the hardware and boot device with four commands.

```sh
lscpu
free -h
lsblk -b -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
findmnt -no SOURCE /
```

## The exact image I used

I mirrored the original compressed image unchanged. GitHub reports the same SHA-256 digest for the mirror and the upstream file. This is the public installation image, with no data from my running system.

- [MORTAL Q7 release with the tested image](https://github.com/JunioDutra/mortal-q7/releases/tag/tvbian-2026-12-14)
- [TVBian R69-1, Debian 13 Trixie, 2026-12-14 — upstream download](https://github.com/sormy/tvbian/releases/download/2026-12-14/tvbian-r69-1-trixie-2026-12-14.img.xz)
- [Original release and verification files](https://github.com/sormy/tvbian/releases/tag/2026-12-14)
- [Rockchip installation and recovery guide](https://github.com/sormy/tvbian/blob/main/README_ROCKCHIP.md)

These are the SHA-256 values I verified. The first covers the download. The second covers the 1,082,147,840 bytes written to the card, excluding unused space after the image.

```text
7170d5bbf55efb2d6cc3eae054583dff179b8d59ea6f8821e9154e31b6dda9fc  tvbian-r69-1-trixie-2026-12-14.img.xz
d8425287fd55ebc9a40c802461880082eab417357b2e110627c23b78ebb53e91  tvbian-r69-1-trixie-2026-12-14.img
```

If you have a Q7, check your own recovery log first. Write the matching image to a spare card and test a cold boot. On this release I logged in locally as `root` with the initial password `1234` and changed it at the prompt.

**Installing to eMMC erases Android and its data.** Make a verified backup first if you want a way back. The project's installer is `tvb-install`. I confirmed the result by shutting down, removing the card and starting the box again. Debian came up with `/` mounted on `/dev/mmcblk2p1`. The device number can change between boots, so check the mount point on your own box.

## What I measured after installation

I ran the tests offline after moving Debian to the eMMC. The 4 GB microSD was now a separate FAT32 volume for collecting the results.

| System detail | Observed value |
| --- | --- |
| Android recovery fingerprint prefix | `google/R69-1/R69-1:14/UTT2.241219.001` |
| Stock kernel | Linux 6.1.118 |
| TVBian board profile | R69-1 XR821_V1.1 (profile selected by the image) |
| Installed OS and kernel | Debian 13 Trixie, Linux 6.1.172-tvb-rk35xx |
| Root filesystem | `/dev/mmcblk2p1`, ext4, 578 MiB used and 6.2 GiB available |
| Memory | 1,508,476 KiB reported by Linux, 736.5 MiB of zram swap |
| Thermal sensor | 50.2 °C at inventory time |

### Benchmarks

| Device or workload | Test | Throughput |
| --- | --- | ---: |
| Internal eMMC | 128 MiB sequential direct read | **89.2 MB/s** |
| microSD | 64 MiB sequential direct read | 22.0 MiB/s |
| microSD | 64 MiB sequential write with final flush | 8.5 MiB/s |
| RAM-backed filesystem | 32 MiB tmpfs read to `/dev/null` | 542.6 MiB/s |
| RAM-backed filesystem | 32 MiB tmpfs write from `/dev/zero` | 333.5 MiB/s |
| CPU | OpenSSL 3.5.10 SHA-256, 16 KiB blocks | 585.8 MB/s |

After converting units, the internal drive read about **3.9 times as fast** as this particular microSD. I skipped raw writes to the eMMC because Debian was running from it. These were short sequential tests. The tmpfs numbers include filesystem and copying overhead, so they tell me little about peak DRAM bandwidth.

## Why I checked for malware

A [malware analysis of another Android TV box](https://github.com/kxn/rk3528-atv-box-malware-report) documented preinstalled software capable of downloading code and installing apps remotely. Its Android build shared my recovery fingerprint prefix. The build timestamps differed. That overlap gave me a list of indicators to check while keeping my box offline.

### Offline audit results

I collected these results on December 14, 2026, **after replacing Android with Debian**. The scan took just under six minutes.

| Check | Observation | What it covers |
| --- | --- | --- |
| Internal eMMC | 0 plaintext matches across 7,818,182,656 bytes | 12 package names, prefixes and domains from the report, including `com.andoridxh.store` and `com.liajt.otaapk` |
| eMMC boot regions | 0 matches in `boot0` and `boot1`, 4 MiB each | Same indicator list. Compressed or encrypted content can escape detection |
| Debian package verification | Six changed module indexes and one missing login banner script | `dpkg -V` compared installed files against the local package database |
| Collection card | Three pre-existing files had matching before/after SHA-256 hashes | The script and two Windows metadata files. The new report directory was excluded |
| Network | Ethernet and Wi-Fi down, no established external connections in either snapshot | SSH listened on TCP 22. Avahi used UDP 5353 and two additional UDP ports |
| Monitoring gaps | No ClamAV, `inotifywait`, `nft` or `iptables-save` | No signature scan or firewall verification. Three-second metadata polling could miss transient changes |

The six changed files were `modules.alias`, `modules.dep`, `modules.symbols` and their binary indexes. These can change when module metadata is rebuilt. The missing file was `/etc/update-motd.d/10-uname`. I didn't independently establish the cause of those changes.

I found no evidence of the listed indicators or persistent changes to the tracked card files. I can't establish whether the original Android installation contained malware. By the time I collected the logs, the installer had already replaced it. The offline run also leaves the box's behavior on a live network untested.

The one thing I'd change about this project is the order. Next time I'll open `last_kmsg` before I download the first image.
