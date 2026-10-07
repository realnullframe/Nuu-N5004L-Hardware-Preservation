# NUU Mobile N5004L Hardware Upcycling & Preservation Guide

This repository provides open-source documentation, automated scripts, and structural guides to safely repurpose decommissioned, end-of-life NUU Mobile N5004L hardware into standard, functional AOSP consumer media devices. 

Our mission is to mitigate electronic waste by extending the lifecycle of functional hardware that would otherwise be discarded into landfills.

---

## ⚠️ CRITICAL MEDICAL SAFETY & LIABILITY DISCLAIMER
* **TARGET HARDWARE ONLY:** This utility and documentation are intended **EXCLUSIVELY** for obsolete, out-of-service hardware intended for recycling or e-waste repurposing.
* **NEVER USE ON ACTIVE MEDICAL DEVICES:** **DO NOT** execute these processes or commands on an active medical device or an Omnipod 5 Personal Diabetes Manager (PDM) currently deployed for live insulin management therapy. 
* **PERMANENT OPERATION MODIFICATION:** Bypassing the native configuration profiles permanently eliminates its capability to run official medical delivery applications. 
* **NO AFFILIATION:** The contributors to this repository are completely unaffiliated with Insulet Corporation or NUU Mobile. You assume all operational, hardware, and legal risks resulting from these modifications.

---

## 🔄 Step 1: Physical Factory Reset via Android Recovery
Before modifying any software layers, you must perform a clean factory wipe using the hardware recovery keys. This breaks the initial enterprise management loop, clearing cached configuration parameters so you can safely access the native Android system workspace to prepare for rooting.

1. **Power Off:** Completely shut down the NUU Mobile N5004L device.
2. **Boot to Selection Screen:** Press and hold the physical **Volume Up** and **Power** buttons simultaneously. Release them only when a black screen with small white text configuration selections appears.
3. **Select Recovery:** Use the **Volume Up** button to scroll the cursor to the `Recovery` option. Press the **Volume Down** button once to select it.
4. **Bypass 'No Command' Screen:** The phone will reboot and show a small Android mascot graphic with the text `No command` underneath. To bypass this menu layer:
   * Press and hold the physical **Power** button down.
   * While holding Power, press the physical **Volume Up** button exactly once, then immediately release both buttons.
5. **Wipe Data Partition:** Use the **Volume Down** key to scroll down the menu highlights until you select `Wipe data/factory reset`. Press the **Power** button to enter.
6. **Confirm Reset:** Scroll down to select `Factory data reset` and press the **Power** button to confirm. 
7. **Initialize System Workspace:** Once the layout wipe completes, highlight `Reboot system now` and press **Power**. Complete the basic on-screen "Work Setup" configuration prompts normally until you reach the desktop environment.

---

## 🛠️ Step 2: Unlocking the Bootloader & Flashing Magisk Root
Because removing deeply integrated system configurations requires root-level administrative permissions (`#`), your device must be rooted via Magisk before the deployment script can execute successfully.

### Part A: Unlocking the Bootloader
1. **Enable Developer Options:** On the device desktop, navigate to `Settings` -> `About Phone`. Scroll to the bottom and tap `Build Number` exactly 7 times.
2. **Toggle Flashing Flags:** Go to `Settings` -> `System` -> `Developer Options`. Locate and toggle **ON** both **OEM Unlocking** and **USB Debugging**.
3. **Reboot to Fastboot:** Connect the device to your computer via a USB data cable. Open a terminal/command prompt inside your extracted `platform-tools` directory and execute:
   ```bash
   .\adb.exe reboot bootloader
   ```
4. **Execute Unlock Protocol:** Once the device displays the fastboot screen, run:
   ```bash
   .\fastboot.exe flashing unlock
   ```
5. **Confirm on Hardware:** Use the physical **Volume Up** key on the phone to confirm the unlock request. Once finished, reboot the device via:
   ```bash
   .\fastboot.exe reboot
   ```
6. Allow the phone to fully boot up, and immediately re-enable **USB Debugging** in the settings menu.

### Part B: Installing Magisk Root Framework (No Firmware Required!)
Magisk can inject itself directly into the hardware's existing boot partition directly through the sideload recovery path:

1. Download the official [Magisk APK](https://github.com/topjohnwu/Magisk) from the repository release page onto your computer.
2. **Rename the File:** Change the file extension of the downloaded file from `.apk` to **`.zip`** (e.g., rename `Magisk-v26.1.apk` to `Magisk-v26.1.zip`).
3. **Reboot to Recovery Mode:** Open your terminal window and type:
   ```bash
   .\adb.exe reboot recovery
   ```
4. **Enter Sideload Mode:** On the phone's recovery menu, use the volume keys to highlight `Apply update from ADB` and select it with the **Power** button.
5. **Push the Payload:** In your computer's terminal, execute the sideload command using the renamed zip file:
   ```bash
   .\adb.exe sideload Magisk-v26.1.zip
   ```
6. **Watch the Automation:** Magisk will automatically unpack itself, target the internal hardware's live boot partition, patch the kernel, and complete the installation.
7. **Reboot to System:** Once the installation finishes, select `Reboot system now`. Open the newly created Magisk app drawer icon on your phone desktop to confirm that root status reads **Installed: Yes**.

---

## 🚀 Step 3: Automated Environment Deployment

### Script Preparation
1. Download `Lawnchair Legacy (2.0-2589)`, `Power Shade`, and `Navigation Bar` from your preferred repositories.
2. Place the downloaded files inside the local `apks/` directory and ensure they match these exact names: `lawnchair.apk`, `power_shade.apk`, and `nav_bar.apk`.

### Executing the Main Suite
* **Windows Users:** Right-click `upcycle.bat` and select `Run as Administrator`.
* **Mac/Linux Users:** Execute `./upcycle.sh` via terminal.

> **CRITICAL MAGISK PROMPT:** During execution, the script will push commands using the `su` binary. **Look at your phone screen immediately**—a Magisk Superuser Request prompt will pop up. You **MUST** tap **Grant** to allow the script to execute the administrative device-owner modifications.
