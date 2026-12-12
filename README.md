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
| Purpose | Tool | |---|---| | Bootloader unlock | Mi Unlock (Mi Tools) running on a phone | | Fastboot/ADB from phone to phone | Bugjaeger | | Root | Magisk, Kitsune Mask (tested), APatch, KernelSU (used earlier) | | Module framework | LSPosed | | Root hiding | Shamiko, Tricky Store | | Recovery | OrangeFox | | Privileged APIs | Shizuku, App Ops, Dhizuku, Owndroid, Brevent | | Tweaks | Cemiuiler, Languager | | Kernel tuning | Franco Kernel Manager | | Root check | Root Checker | | Utilities | Shortcut Maker, Activity Launcher, a fake-location app |

Unlock and root process
Unlocked the bootloader with Mi Unlock from the phone (no PC).
Used the Galaxy A12 with Bugjaeger as the fastboot host and flashed a Magisk-patched boot.img to the Redmi.
Flashed a custom recovery (OrangeFox).
From inside the recovery, flashed a second boot slot patched with APatch.
Installed Root Checker to verify, then root-hiding modules (Shamiko, Tricky Store).
Flashing one phone from another worked like gene transfer between bacteria: one device passes the "DNA" to the other.

Final root layout
| Slot | Root | Extras | |---|---|---| | A | APatch (stock kernel) | LSPosed, OrangeFox | | B | Magisk | LSPosed, OrangeFox |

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
GPU: up to 1950 MHz
I also tried all governors on performance for a 5-minute benchmark, then returned to defaults. Results were decent.

Root manager comparison
| Manager | Notes | |---|---| | Magisk | Largest community, most modules, the reference choice | | Kitsune Mask | Good hiding, plus a useful allowlist (whitelist) mode; tested as a temporary boot | | APatch | Good hiding, but it only gives root to the main user | | KernelSU | Less appealing in my use; kernel/driver compatibility issues |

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
| Problem | Cause | Fix | |---|---|---| | Phone became slow, RAM filled faster | A ZRAM module conflicted with the kernel; ZRAM was locked at 200 MB and could not be changed manually (it had been 4 GB) | Disable the module, reboot, then delete it. ZRAM is configured by the kernel | | All modules disabled at boot | Bootloop Protector reacted to a new faulty (framework patcher) module | Re-enabled modules except the faulty one, then removed it | | KernelSU manager rejected the kernel | Old driver in custom kernels | Stock kernel + APatch | | Dhizuku setup | Dhizuku wants no extra accounts and only one user; I had Google and Xiaomi accounts and other users | Tried Owndroid to bypass it; it failed with "multiple users active". Then I shared management from Dhizuku to Owndroid, but the direction reversed: Dhizuku received the access |

Tips
Back up before every kernel, module or ROM change.
Test a new module on one slot first, not on both.
Keep a changelog of versions, dates and results.
Install modules only from trusted sources, because root modules run with full privileges.
Do not try to tune what the kernel already controls (like ZRAM) with a module.
Legal notes
This repository is a personal log. It is not affiliated with Xiaomi, Google, OpenAI, Anthropic, Microsoft or any tool mentioned above. Respect your local laws and the terms of the services you use.

I went to a repair shop and asked for the price of rooting. The guy said: 'It voids the warranty and you'll burn the phone.' A few days later, I unlocked the bootloader, rooted it without a PC, achieved Strong Integrity, and the phone is running better than ever. The only thing that actually burned was the shopkeeper's outdated knowledge."




GitHub page link for Mi Unlock mobile

https://share.google/v2yV90XyAb4ozqrnE

Unlocking the bootloader without a computer

and

Link to Mi Tool Mobile - flash your phone without a computer.

https://github.com/MiForge/MiTool


Special thanks for mi unlock and mi tool " developers , which made PC-less bootloader unlocking possible

License
Released under CC BY 4.0.

