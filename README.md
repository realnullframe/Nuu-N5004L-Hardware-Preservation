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
Before modifying any software layers, you must perform a clean factory wipe using the hardware recovery keys. This breaks the initial enterprise management loop, clearing cached configuration parameters so you can safely access the native Android system workspace.

1. **Power Off:** Completely shut down the NUU Mobile N5004L device.
2. **Boot to Selection Screen:** Press and hold the physical **Volume Up** and **Power** buttons simultaneously. Release them only when a black screen with small white text configuration selections appears.
3. **Select Recovery:** Use the **Volume Up** button to scroll the cursor to the `Recovery` option. Press the **Volume Down** button once to select it.
4. **Bypass 'No Command' Screen:** The phone will reboot and show a small Android mascot graphic with the text `No command` underneath. To bypass this menu layer:
   * Press and hold the physical **Power** button down.
   * While holding Power, press the physical **Volume Up** button exactly once, then immediately release both buttons.
   * *Note: If the menu doesn't populate instantly, repeat this rhythmic button combination until the Android Recovery menu displays.*
5. **Wipe Data Partition:** Use the **Volume Down** key to scroll down the menu highlights until you select `Wipe data/factory reset`. Press the **Power** button to enter.
6. **Confirm Reset:** Scroll down to select `Factory data reset` and press the **Power** button to confirm. 
7. **Initialize System Workspace:** Once the layout wipe completes, highlight `Reboot system now` and press **Power**. 
8. **Initial AOSP Configuration:** Allow the device to fully boot to the native Android splash interface. Complete the basic on-screen "Work Setup" configuration prompts normally until you reach the desktop environment.

---

## 🛠️ Step 2: Unlocking the Hardware Bootloader
With the device cleanly wiped, you can now toggle the necessary system administration flags to unlock the bootloader. This permanently permits the operating system to accept custom user configurations and optional root frameworks (like Magisk).

> **NOTE:** Unlocking the bootloader will trigger a secondary automatic security wipe of the device to confirm the lock state changes.

1. **Enable Developer Options:** On the device desktop, navigate to `Settings` -> `About Phone`. Scroll to the bottom and tap `Build Number` exactly 7 times until the screen reads "You are now a developer."
2. **Toggle Flashing Flags:** Go back to `Settings` -> `System` -> `Developer Options`. Locate and toggle **ON** both **OEM Unlocking** and **USB Debugging**.
3. **Reboot to Bootloader:** Connect the device to your computer via a USB data cable. Open a terminal/command prompt on your computer and execute:
   ```bash
   adb reboot bootloader
   ```
4. **Execute Unlock Protocol:** Once the device displays the static fastboot interface screen, run the following command to initiate the hardware unlock sequence:
   ```bash
   fastboot flashing unlock
   ```
5. **Confirm on Hardware:** Look at the device screen. Use the physical **Volume Up** key to confirm the unlock request. 
6. **Final Reboot:** Once the bootloader clears the encryption flags, finalize the boot cycle by running:
   ```bash
   fastboot reboot
   ```
7. **Prepare for Automation:** Let the phone finish its final boot cycle. Re-enable **USB Debugging** inside Developer Options one final time so it can accept your deployment script commands.

---

## 🚀 Step 3: Automated Environment Deployment

### Preparation
1. Download the following required interface application files from verified repositories (e.g., APKMirror or official open-source distributions):
   * **Lawnchair Legacy Launcher (2.0-2589):** For a clean Pixel-style user interface.
   * **Power Shade Notification Manager:** To override custom quick setting limitations.
   * **Navigation Bar Utility:** To restore standard 3-button touch handling.
2. Place the downloaded files inside the `apks/` directory and rename them to matching descriptors: `lawnchair.apk`, `power_shade.apk`, and `nav_bar.apk`.

### Running the Scripts
* **Windows Users:** Right-click `upcycle.bat` and select `Run as Administrator`.
* **Mac/Linux Users:** Open your terminal, navigate to the folder, and run:
  ```bash
  chmod +x upcycle.sh && ./upcycle.sh
  ```

The scripts will automatically clear legacy configuration profile directories, purge the restrictive MediaTek permission layers, install your custom home launchers, and present the interface setups directly on the phone screen for validation.

---

## 🔌 Appendix: Optional Root Architecture (via Magisk)
For advanced configurations demanding total kernel administration (such as complete integrated cellular baseband isolation or localized performance governor profiling):

1. **Acquire Stock Kernel:** Extract the factory `boot.img` partition matching your specific NUU Mobile N5004L hardware compilation version.
2. **Patch via Magisk:** Install the official [Magisk Manager App](https://github.com) onto the device workspace. Select `Install` -> `Select and Patch a File`, and supply your stock `boot.img`.
3. **Retrieve Image Payload:** Move the output file back to your workstation machine directory:
   ```bash
   adb pull /sdcard/Download/magisk_patched_[version].img
   ```
4. **Flash Kernel Slot:** Reboot back into the fastboot interface:
   ```bash
   adb reboot bootloader
   ```
   Flash the newly generated superuser boot layer directly to the operational partition:
   ```bash
   fastboot flash boot magisk_patched_[version].img
   ```
5. **Initialize System:** Restart the architecture framework layout:
   ```bash
   fastboot reboot
   ```
