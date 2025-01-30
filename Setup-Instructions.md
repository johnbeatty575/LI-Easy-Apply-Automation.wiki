## Install Raspberry Pi OS
1. Download the 64-bit Raspberry Pi OS from the official website: [Raspberry Pi OS](https://www.raspberrypi.com/software/).
2. Use **Raspberry Pi Imager** to flash the OS to your microSD card.
3. Enable SSH and Wi-Fi (optional) by creating `ssh` and `wpa_supplicant.conf` files in the boot partition.

### Update the System
1. Open the terminal and run:
   ```bash
   sudo apt update
   sudo apt upgrade -y
   sudo apt dist-upgrade -y

2. Install essential packages:
   ```bash
   sudo apt install python3-pip python3-venv git -y

### Install Chromium and ChromiumDriver
1. Install Chromium:
   ```bash
   sudo apt install chromium-browser -y

2. Install ChromiumDriver:
   ```bash
   sudo apt install chromium-chromedriver -y

### Clone the Project
1. Clone the repository:
   ```bash 
   git clone https://github.com/johnbeatty575/LI-Easy-Apply-Automation.git
   cd LI-Easy-Apply-Automation

### Setup the Virtual Environment
1. Create the virtual environment: 
   ```bash
   python3 -m venv venv
   source venv/bin/activate

2. Install dependencies:
   ```bash
   pip install -r requirements.txt

### Configure the Project
1. Update config.py with your LinkedIn credentials and job search preferences: