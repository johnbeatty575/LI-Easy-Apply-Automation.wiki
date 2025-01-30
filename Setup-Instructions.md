## Install Raspberry Pi OS
1. Download the 64-bit Raspberry Pi OS from the official website: [Raspberry Pi OS](https://www.raspberrypi.com/software/).
2. Use **Raspberry Pi Imager** to flash the OS to your microSD card.
3. Enable SSH and Wi-Fi (optional) by creating `ssh` and `wpa_supplicant.conf` files in the boot partition.

## Update the System
1. Open the terminal and run:
   ```bash
   sudo apt update
   sudo apt upgrade -y
   sudo apt dist-upgrade -y
