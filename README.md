Redmi 10C: Rooting, Dual-Slot Setup and Customization Without a PC
A detailed personal log of unlocking, rooting and customizing a Redmi 10C (Android 13, MIUI 14) using only a second phone, with no computer. I'm 18 years old

Disclaimer: Unlocking the bootloader and rooting void warranty, can brick the device and can weaken its security. This is a record of my own experience, not a guaranteed guide. Everything here is at your own risk. Back up first.

Table of contents
Device and setup
Tools used
Unlock and root process
Final root layout
Kernel history: KernelSU, custom kernels, stock + APatch
Stock kernel details
Root manager comparison
Backups and recovery plan
System tweaks
Accessing AI services: region, location and language settings
Problems and fixes
Tips
Legal notes
License
Device and setup
Phone: Redmi 10C, Android 13, MIUI 14
A/B partition layout, UFS storage
Second phone used instead of a PC: Samsung Galaxy A12
Termux with Ubuntu 26.04 installed for command-line work
Tools used
| Purpose | Tool | |---|---| 

| Bootloader unlock | Mi Unlock 
(Mi Tools) |running on a phone | 

| Fastboot/ADB from phone to phone  Bugjaeger | 

| Root | Magisk, Kitsune Mask (tested), APatch, KernelSU (used earlier) | 

| Module framework | LSPosed |

| Root hiding | Shamiko, Tricky Store  , Falcon integrity fix , Yurikey manager , Play Integrity fork , Integrity box| 

| Recovery | OrangeFox |

| Privileged APIs | Shizuku, App Ops, Dhizuku, Owndroid, Brevent | 

| Tweaks | Cemiuiler, Languager | 

| Kernel tuning | Franco Kernel Manager | 

| Root check | Root Checker |

| Utilities | Shortcut Maker, Activity Launcher, a fake-location app |

Unlock and root process
Unlocked the bootloader with Mi Unlock from the phone (no PC).
Used the Galaxy A12 with Bugjaeger as the fastboot host and flashed a Magisk-patched boot.img to the Redmi.
Flashed a custom recovery (OrangeFox).
From inside the recovery, flashed a second boot slot patched with APatch.
Installed Root Checker to verify, then root-hiding modules (Shamiko, Tricky Store).
Finding a keybox for Tricky Store was difficult.
I turned it off and used Flacon Integrity Fix. It was possible to update the device fingerprint and keybox from inside it.
But later, Google blocked the keybox update site, and the module’s built-in keybox update section was removed. It was no longer as effective as before, so I removed it.
I tried the combination of Tricky Store + Play Integrity Fork + Yurikey Manager. Some people had previously managed to pass Play Integrity with them.
But I got three red ticks 🤣
Then I removed them and installed Integrity Box, and now I have three green ticks.

Note: The modules use their own keybox, and if it is detected by Google, it gets blocked and must be updated from inside the module.


Final root layout
| Slot | Root | Extras | |---|---|---| | A | APatch (stock kernel) | LSPosed, OrangeFox |

| B | Magisk | LSPosed, OrangeFox |

Keeping two different roots on two slots acts as a lab: I can compare them and fall back to the other one if something breaks.

Kernel history
Slot A did not always use APatch. Its history:

Slot A with KernelSU (custom kernels). Originally slot A ran KernelSU on a custom kernel. I tested two custom kernels.
Problem 1: old driver. Those kernels carried an old KernelSU driver. Only managers up to v1.0.3 worked; anything newer reported that the driver was outdated.
Problem 2: tuning limits. The custom kernels heavily limited manual CPU tuning, which defeated the purpose of using them.
Switch. I flashed the stock kernel back and replaced KernelSU with APatch on slot A. Slot B stayed on Magisk.
Result: no kernel lock-in, full tuning options of the stock kernel, and a modern root manager.

Stock kernel details
6 CPU governors and 9 GPU governors
2 I/O schedulers (not important here, because the phone uses UFS) - 2 I/O schedulers (less relevant on UFS storage, which uses hardware command queueing and full-duplex I/O)

2 TCP congestion algorithms

ZRAM: only the LZO algorithm
Frequency scaling starts at 300 MHz
Little cluster (cores 0-3): up to 1900 MHz
Big cluster (cores 4-7): up to 2400 MHz
GPU: up to 1150 MHz
I also tried all governors on performance for a 5-minute benchmark, then returned to defaults. Results were decent.

Root manager comparison
| Manager | Notes | |---|---|

| Magisk | Largest community, most modules, the reference choice | 

| Kitsune Mask | Good hiding, plus a useful allowlist (whitelist) mode; tested as a temporary boot | 

| APatch | Good hiding, but it only gives root to the main user | 

| KernelSU | Less appealing in my use; kernel/driver compatibility issues and it only grants root access to user 0.|


And Apatch/KernelSU because it lacks built-in Zygisk, it requires Zygisk Next or ReZygisk to run Magisk modules.

Important note: KernelSU and its forks and APatch require KPM and a meta-module, but their creators have not provided a reliable source, and the user has to find them on miscellaneous sites.

I have the Hybrid Mount module in APatch.

But I don't recommend necessarily installing it, because there are several types of meta-modules that differ from each other, and depending on your needs you should choose one.
KPM also exists, but it differs for different kernel and Android versions.

Important warning: an incompatible KPM and meta-module may cause a bootloop.
So before testing, take a backup copy of the boot.img that APatch or KernelSU has patched.

This (Requires KPM and a meta-module.)is the biggest weakness of kernel-based root.

However, AURA, introduced at the end of the text, loads root in the kernel and does not require a meta-module or KPM.

Warning: AURA is a new project and may be incompatible with your phone, but fortunately its built-in bootloop protection disables it in case of a bootloop.


If you need multi-user root or are looking for easy and hassle-free root (without searching for KPM and a meta-module), install Magisk or its forks such as Magisk Alpha.

Note: Kitsune Mask is no longer updated. If you need good hiding, try Kitsune Mask Next.

Backups and recovery plan
Stored on a USB drive and Google Drive:

boot (a/b)
vendor_boot (a/b)
vbmeta
dtbo
efs
modem
persist
super
misc
metadata
modemst (a/b)
the partition table
the current recovery image
the official ROM
Recovery without a PC: connect the Galaxy A12 running Bugjaeger and run fastboot boot recovery.img to boot the recovery temporarily, then restore from the backups. A technician with an authorized Xiaomi account is also available as a last resort.

System tweaks
Cemiuiler module: enabled the Panorama and Document camera modes, which exist in the OS but were disabled; also re-enabled the 80% charge limit.
Languager module: set the language of a single app (Gemini) to English without changing the system language.
Changed the language of the security component so all Game Turbo features become available.
Set the phone region to India so the Xiaomi Themes app works.
Accessing AI services: region, location and language settings
Some AI services (ChatGPT, Copilot, Gemini, Claude) were reported as unavailable in my country, including when using a VPN. The VPN alone was not enough, because the services also read other signals from the phone. I changed those signals one by one:

Location permission. Using App Ops through Shizuku, I set the location permission of the relevant apps to "ignore", so they could not read the real position.
IP address. I used a VPN to hide my IP address.
Phone region. The region in system settings was already set to India (originally done so the Xiaomi Themes app would work), which removes another country signal.
App language. Gemini displayed that it was unavailable in the phone's language (Persian). Instead of changing the language of the entire phone, I used the Languager module to set only Gemini's language to English.
Fallback. A fake-location app was ready in case App Ops failed to hide the location.
After these steps the services worked normally on my phone. All I changed were phone settings.

Important notes: - These methods are not guaranteed. A service update or a stricter policy can block them again. - Using spoofing to access a service may violate its terms of use, and local laws may also apply. Check these before copying anything here. - This section documents my setup for educational purposes only.

Problems and fixes
| Problem | Cause | Fix | |---|---|---|

| Phone became slow, RAM filled faster | A ZRAM module conflicted with the kernel; ZRAM was locked at 200 MB and could not be changed manually (it had been 4 GB) | Disable the module, reboot, then delete it. ZRAM is configured by the kernel |

| All modules disabled at boot | Bootloop Protector reacted to a new faulty (framework patcher) module | Re-enabled modules except the faulty one, then removed it |

| KernelSU manager rejected the kernel | Old driver in custom kernels | Stock kernel + APatch | 

| Dhizuku setup | Dhizuku wants no extra accounts and only one user; I had Google and Xiaomi accounts and other users | Tried Owndroid to bypass it; it failed with "multiple users active". Then I shared management from Dhizuku to Owndroid, but the direction reversed: Dhizuku received the access |

Tips
Back up before every kernel, module or ROM change.
Test a new module on one slot first, not on both.
Keep a changelog of versions, dates and results.
Install modules only from trusted sources, because root modules run with full privileges.
Do not try to tune what the kernel already controls (like ZRAM) with a module.
Legal notes
This repository is a personal log. It is not affiliated with Xiaomi, Google, OpenAI, Anthropic, Microsoft or any tool mentioned above. Respect your local laws and the terms of the services you use.

I went to a repair shop and asked for the price of rooting. The guy said: 'It voids the warranty and you'll burn the phone.' A few days later, I unlocked the bootloader, rooted it without a PC, achieved Strong Integrity, and the phone is running better than ever. The only thing that actually burned was the shopkeeper's outdated knowledge."




GitHub page link for Mi flash mobile

https://github.com/MiForge/miflash

flash without a computer

and

Link to Mi Tool Mobile - flash and unlock your phone without a computer.

https://github.com/MiForge/MiTool


Special thanks for mi unlock and mi tool " developers , which made PC-less bootloader unlocking possible

(They can also be used without Ubuntu.)





During my research, I learned more things about my phone.

1-
According to my research (digging through the phone’s memory and examining the ROM’s GPT, Rawprogram, patch, and Firehose files), my phone’s storage is divided into 6 LUNs.

I examined the structure of the LUNs.

LUN / Unit 0
Partitions:
persist
misc
countrycode
keystore
frp
minidump
cust
super
metadata
rescue
userdata

Unit 1
xbl_a
xbl_config_a
last_parti
PrimaryGPT and BackupGPT

Unit 2
xbl_b
xbl_config_b
last_parti
PrimaryGPT and BackupGPT

Unit 3
cdt
ddr
ALIGN_TO_128K_1
last_parti
two GPTs

Unit 4
Important partitions:
rpm_a and rpm_b
tz_a and tz_b
abl_a and abl_b
boot_a and boot_b
vendor_boot_a and vendor_boot_b
modem_a and modem_b
vbmeta_a and vbmeta_b
dtbo_a and dtbo_b
devinfo

Unit 5
modemst1
modemst2
fsg
fsc
last_parti
two GPTs

The structure of the EDL flash files is as follows:

patch0.xml

patch1.xml

patch2.xml

patch3.xml

patch4.xml

patch5.xml

prog_firehose_ddr.elf

prog_firehose_lite.elf

rawprogram0.xml

rawprogram1.xml

rawprogram2.xml

rawprogram3.xml

rawprogram4.xml

rawprogram5.xml

Now GPT:

It has 6 backup versions:

GPT-backup 0.bin
to
GPT-backup 5.bin

It has 6 “both” versions:

GPT-both 0.bin
to
GPT-both 5.bin

It also has 6 main versions:

GPT-main 0.bin
to
GPT-main 5.bin

2-
I checked my zram, which was 4 GB, and it compresses app data at a ratio of 3.5.

And RAM is divided into 4 KB pages, and app data is spread across them.

For example, an app’s data may be in pages 4, 22, 45, 66, 100.


I heard about AURA.
It is a root manager compatible with Magisk and its forks, APatch, and KernelSU and its forks, and can be installed alongside them.
By selecting the "Keep Current Root" option during installation, it is installed as an auxiliary root manager while preserving the current root.
It also has built-in bootloop protection that disables itself after three consecutive bootloops, so installing it does not pose a serious risk.

I installed it alongside Magisk, and it is stable.

You need to install its ZIP in the root manager app modules section or via recovery.
Or, if you don't already have root, it will root the device itself when you flash it in recovery.

LinkAURA :
https://github.com/DEV-ICE-SOFTWARE-TECHNOLOGIES/AURA/releases

What is AURA's own root method?

After flashing the ZIP, you can select the option to change the root manager.

This program patches the ramdisk and creates a small kernel module, and it can load kernel modules.
In the ZIP file, there were three files for Android 14 to 16 kernels.
It may not be compatible with other Android versions.

But because it does not touch the kernel, SELinux remains in Enforcing mode and root is more hidden.

After installing the ZIP, an app named AURA is installed.

However, after entering it, Android becomes inaccessible and the status bar and navigation bar are not shown.

A shortcut has been placed at the top of the screen to exit.

Warning: If you have installed this app alongside another root manager. The app has a section called "root" that sends a verification SMS to enter it.

If you confirm, your root manager app disappears from the launcher and is controlled inside this app.

I found no evidence that anyone has updated their root manager from inside AURA.
You may no longer be able to update your root manager.
But the other parts of it are fine.
Just be careful with the root part.

Warning: This app is installed as an auxiliary root manager, and has not been tested on its own (as the primary root) on Android 13.

License
Released under CC BY 4.0.

