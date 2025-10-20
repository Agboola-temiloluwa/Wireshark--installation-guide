# Wireshark--installation-guide 
## Step-by-step Installation Guide (Windows) 
### Download Wireshack 
- Go to the official Wireshack download page: 
[https://www.wireshack.org/download.htm](https://www.wireshack.org/download.html) 
- click on the **Windows Installer (64-bit)** or (32-bit)** depending on your system. 
- Wait for the '.exe' file to finish downloading.
---

### Run the installer 
- Double-click the downlaoded '.exe' file.
- When the **setup wizard** opens, click **next** to continue.
---

### Choose Components
- Leave the default components selected unless you know what you need.
- Make sure **Tshark**, **Plugins**, and **User Guide** are checked.
- Click **Next**.
---

### Install Packet Capture Driver (Npcap) 
- When prompted, choose to **Install Npcap** (this allows Wireshack to capture live network traffic).
- Leave default Npcap options checked, especially:
  - "support raw 802.11 traffic (and monitor mode)"
  -  "Install Npcap in WinPcap API-compatible mode"
  ---

### Complete Installation 
- Click **Install** and wait for the installation to finish.
- After installation, click **Finish** to launch wireshark.
---

Verify Installation 
- Open **Wireshack** from your start menu.
- Click **Capture > Options** and verify your network interfaces appear.
- Start a capture to confirm that packets are being recorded.
--- 
