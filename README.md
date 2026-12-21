<div align="center">

# BoazJtek-SUSFS

**Custom GKI 2.0 Kernel (`5.15.194-BoazJtek`) with KernelSU & SUSFS `v2.4.0`**  
*Built & maintained by **BoazJtek** — **Redmi 15 4G / POCO M7 4G (`creek`) Support Only***

</div>

> [!CAUTION]
> **Warning:** This kernel build is strictly for **Redmi 15 4G / POCO M7 4G (`creek`)** only. Flashing on unsupported devices or modifying your kernel carries the risk of bootloops or bricking. Always back up your stock `boot.img` first. **Proceed at your own risk!**

---

## 📌 Build Specifications
- **Supported Device:** **Redmi 15 4G / POCO M7 4G (`creek`) ONLY**
- **Kernel Version:** `5.15.194-BoazJtek (Core Build)` (`android13-5.15` GKI 2.0)
- **SUSFS Version:** `v2.4.0 (GKI)`
- **Hook Mode:** Hybrid
- **SELinux Status:** Enforcing
- **Modified & Built by:** **BoazJtek**
- **Included Features:** KernelSU / KernelSU-Next, SUSFS root hiding, OverlayFS / Metamodule support, BBR, WireGuard, Baseband Guard, and TMPFS xattr/ACL.

---

## ⚙️ How to Install & Enable (`5.15.194-BoazJtek`)

1. **Verify Device & Kernel:** Confirm you are using **Redmi 15 4G / POCO M7 4G (`creek`)** running **`5.15.x-android13`** under **Settings > About phone > Kernel version**.
2. **Back Up Stock Boot:** Save a backup of your stock `boot.img` via custom recovery or ADB/Fastboot.
3. **Download the Build:** Grab the latest `creek` `.zip` (AnyKernel3) or `.img` file from [Releases](../../releases).
4. **Flash the Kernel:**
   - **Via Custom Recovery:** Flash the AnyKernel3 `.zip` in recovery, then **Reboot System**.
   - **Via Kernel Flasher App (Rooted):** Open Horizon Kernel Flasher / Kernel Flasher, select the `.zip` or `.img`, and flash directly.
   - **Via Fastboot (PC):**
     ```bash
     fastboot flash boot boot.img
     fastboot reboot
     ```
5. **Enable Root & Hiding:** Install the **KernelSU / KernelSU-Next Manager APK** (`v3.4.2+`) and flash the **SUSFS `v2.4.0`** companion module to activate root management and detection hiding.

---

## 🙏 Credits & Special Thanks

This project is built upon [WildKernels/GKI_KernelSU_SUSFS](https://github.com) and [Google's Android Common Kernel](https://googlesource.com). Special thanks to these amazing people and open-source projects:

- **Upstream Kernel Base & Workflows** — [WildKernels (`TheWildJames`)](https://github.com)
- **KernelSU** — [tiann](https://github.com)
- **KernelSU-Next** — [rifsxd](https://github.com)
- **KernelSU-Next SUSFS Fork** — [pershoot](https://github.com)
- **BakaSU** (formerly ReSukiSU) — [BakaSU](https://github.com)
- **FinaSU** — [LyraVoid](https://github.com)
- **Suki-SU Ultra** — [SukiSU Ultra](https://github.com)
- **KowSU** (KOWX712's KernelSU fork) — [KowSU](https://github.com)
- **Magic-KSU** — [5ec1cff](https://github.com)
- **SUSFS** — [simonpunk](https://gitlab.com)
- **SUSFS Module** — [sidex15](https://github.com)
- **NoMount** — [maxsteeel](https://github.com)
- **DroidSpaces-OSS** — [ravindu644](https://github.com)
- **Baseband-guard (BBG)** — [vc-teahouse](https://github.com)
- **Kernel Patches** — [WildKernels/kernel_patches](https://github.com)
- **AnyKernel3** — [osm0sis](https://github.com)
- **Maintainer & `creek` Build** — **BoazJtek**
