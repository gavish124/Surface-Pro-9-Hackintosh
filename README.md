

# Surface-Pro-9-Hackintosh
macOS on the Microsoft Surface Pro 9 with patches

<img width="1440" height="960" alt="Screenshot 2026-11-13 at 10 11 16 PM" src="https://github.com/user-attachments/assets/8035b2b3-3932-47b2-aec1-91fca433ccf4" />



## Changelog

 - 11/11/26 - Create repo
 - 11/14/26 - Update WhateverXe kext to [patched 0.8.2](https://github.com/gavish124/WhateverXe/releases/tag/0.8.2-ADL-Surface-Optimized) (made by me). Replace BigSurface kext with [WIP kext](https://github.com/Lulurala3119/BigSurface-for-Surface-Laptop-5) optimized for Surface Laptop 5 thanks to [Lulurala3119](https://github.com/Lulurala3119)
 - 11/19/26 - Add an ACPI patch that changes the FADT preferred power profile from tablet to mobile, so System Settings shows Battery instead of Energy
 - 11/25/26 - Update [patched WhateverXe 0.8.2](https://github.com/gavish124/WhateverXe/releases/tag/0.8.2-ADL-Surface-Optimized) kext to [official WhateverXe 0.8.5](https://github.com/b00t0x/WhateverXe/releases/tag/0.8.5)
 - 12/21/26 - Replace BigSurface kext with [BigSurfacePlus 1.0.1](https://github.com/gavish124/BigSurfacePlus/releases/tag/v1.0.1) (made by me, based on official [BigSurface](https://github.com/Xiashangning/BigSurface)). Fix touchscreen, multi-touch, Surface Pen, power & volume buttons and type cover hotswap. Update WhateverXe kext to [official WhateverXe 0.9.0](https://github.com/b00t0x/WhateverXe/releases/tag/0.9.0)
 - 12/22/26 - Update [official WhateverXe](https://github.com/b00t0x/WhateverXe/releases/tag/0.9.0) kext to [patched WhateverXe 0.9.0](https://github.com/gavish124/WhateverXe/releases/tag/0.9.0-ADL-Surface-Optimized). Fix 120 Hz, connecting monitors after macOS has booted, fewer cursor artifacts (somewhat), graphics speed follows the load. Update BigSurface kext to [BigSurfacePlus 1.0.2](https://github.com/gavish124/BigSurfacePlus/releases/tag/v1.0.2). Fix thermal control.
 - 12/25/26 - Update BigSurface kext to [BigSurfacePlus 1.0.4](https://github.com/gavish124/BigSurfacePlus/releases/tag/v1.0.4). Fix automatic brightness, remove boot-args that no longer do anything, add motion sensors and Vehicle Motion Cues

## Tested macOS versions

 - macOS 26.7.1

## Additional Notes

Please be aware that all  `PlatformInfo`  and  `SMBIOS`  information was removed from the  `config.plist` file. You will need to generate your own  `PlatformInfo`  with  [CorpNewt's GenSMBIOS tool](https://github.com/corpnewt/GenSMBIOS)  before installing macOS with this repo's EFI folder.

The `AirportItlwm` kext in this repo's EFI folder is [Laobamac's patched AirportItlwm kext](https://github.com/laobamac/itlwm) for macOS Tahoe. If you are installing macOS Sequoia, please use the patched `AirportItlwm` kext for Sequoia.

You can enable Multi-touch and Pen support with the guide `Set up Multi-touch and Pen support` below.

<details>  
<summary>What works</summary>
 
## What works
 
 - GPU Acceleration via `WhateverXe` kext (HiDPI resolution turns on by automatically)
 - Brightness slider via patched `SSDT_PNLF` aml
 - Speakers and microphone
 - Type cover keyboard and trackpad, including hotswap
 - Power & volume buttons
 - Battery Status
 - Touchscreen with one finger out of the box
 - Multi-touch gestures and Surface Pen, after installing `surface-touchd` from the [latest BigSurfacePlus release](https://github.com/gavish124/BigSurfacePlus/releases/) inside macOS
 - External monitor over USB-C
 - 120 Hz at boot
 - Fan and heat control
 - Automatic brightness
 - Vehicle Motion Cues (System Settings > Accessibility > Motion, or Control Center)

 </details>

<details>  
<summary>What needs some more work</summary>
 
## What needs some more work
 
 - Sleep
 - Surface Pen eraser
 - GPU issues (rare graphics hangs, some cursor artifacts)
 - USB mapping

 </details>

<details>
<summary>Set up Multi-touch and Pen support</summary>

## Set up Multi-touch and Pen support

Multi-touch gestures and Pen support need a small helper, `surface-touchd`, which you need to install manually in your macOS install.

1. Download `surface-touchd-1.0.0.zip` from the [BigSurfacePlus 1.0.0 release](https://github.com/gavish124/BigSurfacePlus/releases/tag/v1.0.0). If it isn't unzipped automatically, double-click it in Downloads.
2. Run this command in Terminal

   `
   sudo zsh ~/Downloads/surface-touchd-1.0.0/install.sh
   `

**If it doesn't work**

 - `the touchscreen driver is not running`: BigSurface.kext on your EFI is too old. Replace it with the one from the same release and restart.
 - `multi-touch did not turn on yet`: check the log with `cat /var/log/surface-touchd.log`

**Uninstallation**

`
sudo zsh ~/Downloads/surface-touchd-1.0.0/install.sh uninstall
`

</details>

<details>  
<summary>Issues when using 120 Hz</summary>
 
## Issues when using 120 Hz
 
With the patched WhateverXe 0.9.0, the display starts at 120 Hz. This is new and has only been tested on a few startups.

If the built-in display stays dark, connect an external monitor and set the built-in display to 60 Hz, or start without acceleration with the `-wex-noaccel` boot-arg.

 </details>

<details>  
<summary>Related repositories</summary>
 
 - [jlempen/Surface-Laptop-3-OpenCore](https://github.com/jlempen/Surface-Laptop-3-OpenCore)
 - [retropineaple/whateverxe-hp-envy-x360](https://github.com/retropineaple/whateverxe-hp-envy-x360)
 - [b00t0x/WhateverXe](https://github.com/b00t0x/WhateverXe)
 - [wsl540777/Tahoe-Theme-for-OpenCore](https://github.com/wsl540777/Tahoe-Theme-for-OpenCore)

 </details>
 
