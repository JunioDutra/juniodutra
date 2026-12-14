+++
title = 'The Mortal Q7 Box Said Allwinner H313. Linux Found a Rockchip RK3518'
date = 2026-12-14T18:00:00-03:00
draft = true
+++

The first time I got a perfect SHA-256 match on the microSD card, I thought I was done. I unplugged the TV box, pushed the card into its slot, plugged the power back in and watched the Google TV logo appear. Again.

I had spent time troubleshooting the card reader. The clue I needed was sitting in an Android recovery log.

## What I bought

The label on the bottom of my **MORTAL Q7** says **8 GB RAM** and **128 GB ROM**. The front of the purple retail box says “Allwinner H313 Quadcore cortex-A53.” I wanted a small Linux machine for my homelab, so I kept the stock Android installation off my network and tried booting from microSD.

I bought it from [AliExpress store 1104305406](https://www.aliexpress.com/store/1104305406). The [original listing, item 1005010339708795](https://pt.aliexpress.com/item/1005010339708795.html), was gone by the time I wrote this. The specifications quoted here come from the packaging and the label on my unit.

Here is what I could actually verify on this unit.

| Component | What I found | Evidence |
| --- | --- | --- |
| Board family | R69-1, Rockchip RK3518 | Android recovery fingerprint and stock kernel log |
| CPU | Four Cortex-A53 cores, 64-bit, 1.20–1.416 GHz reported range | `lscpu` on Debian |
| Usable RAM | 1,508,476 KiB, about 1.44 GiB | `MemTotal` in `/proc/meminfo` |
| Internal storage | QN16BB eMMC, 7,818,182,656 bytes (7.28 GiB), HS200 | Kernel log and block device size |
| Wi-Fi | AIC8800D80 firmware loaded | Kernel log. I kept Wi-Fi offline. |

The 7.28 GiB figure is for the entire eMMC user area, before subtracting space for Debian. The RAM figure is what Linux can use. I haven't established the physical capacity or memory type from the chips. The TVBian project documents a [different R69-1 sample with 16 GB of eMMC](https://github.com/sormy/tvbian/blob/main/docs/r69-1/board.md). Mine has roughly half that. Even a matching device name leaves room for different hardware.

## Two separate problems

When I wrote the compressed Armbian image with Balena CLI, verification failed. Changing cards and readers produced the same pair of mismatched checksums. I decompressed the image, wrote it directly and hashed the same number of bytes read back from the card. They matched.

That fixed the write. The box still went straight to Android. A verified MiniArch image for the H313 did exactly the same thing. Both images were built for the processor in the listing.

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

| Test | Result |
| --- | ---: |
| Internal eMMC, 128 MiB sequential read | 89.2 MB/s |
| microSD, 64 MiB sequential write with flush | 8.5 MiB/s |
| microSD, 64 MiB direct read | 22.0 MiB/s |
| OpenSSL SHA-256, 16 KiB blocks | 585.8 MB/s |

These are short runs on one box. The eMMC read speed is one reason I kept Debian on internal storage. After installation I had about 6.2 GiB free.

## What the offline audit could tell me

A [report on another Android box](https://github.com/kxn/rk3528-atv-box-malware-report) described a similar R69-1 fingerprint and preinstalled apps. I kept mine disconnected while I checked the running services, listening sockets and files on the collection card. SSH and Avahi were listening. Ethernet and Wi-Fi were down.

I searched the eMMC user area and both boot regions for a short list of package names and domains from that report. There were no plaintext matches. The files I tracked on the collection card had the same hashes before and after the run.

By then I had already replaced Android. The scan can't tell me whether the original installation contained those apps, and an offline test can't show what the box would do on a live network.

The one thing I'd change about this project is the order. Next time I'll open `last_kmsg` before I download the first image.
