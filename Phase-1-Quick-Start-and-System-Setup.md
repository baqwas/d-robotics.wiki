# 🟢 Phase 1: Quick Start & System Setup

> 🧭 **Target:** D-Robotics RDK X3 • **Mode:** Headless SSH / Serial • **IDEs:** PyCharm CE & CLion

---

## 🎯 Learning Objective

By the end of **Phase 1**, you will flash an official Ubuntu image onto the **DFRobot RDK X3**, establish headless network/SSH access from your workstation, enable peripheral buses with `srpi-config`, and verify CPU, BPU, and ROS 2 readiness using `phase1_setup/verify_board.sh`.

---

## 📋 Prerequisites

* 💻 **Workstation:** Linux or macOS/Windows host with SSH client, `rsync`, **PyCharm Community Edition**, and/or **CLion** configured for remote workflows.
* 🔌 **Hardware:** D-Robotics RDK X3 board, 5V/3A USB-C power supply, high-endurance microSD card (16 GB+ recommended), Ethernet cable or Wi-Fi network, and a USB-to-TTL serial adapter (such as CH9102) for initial bring-up.
* 🟢 **Repository:** Cloned `baqwas/d-robotics` workspace containing `phase1_setup/verify_board.sh`.

> 💡 **Pro Tip:** Keep a serial console connection handy during first boot so you can inspect kernel messages and catch network or DHCP assignment details immediately if Wi-Fi is not pre-configured.

---

## 🧪 Hands-On Lab Task 1: Flash Ubuntu & Verify First Boot

1. **Flash the OS Image:** Write the D-Robotics Ubuntu 20.04 or 22.04 image to your microSD card using `balenaEtcher` or `dd` from your workstation.
2. **Connect Serial & Power:** Wire the USB-to-TTL serial adapter (`115200 8N1`) to the RDK X3 debug header, insert the microSD card, and apply 5V/3A power.

> ⚠️ **Hardware & Safety Warning:** Double-check TX, RX, and GND pinouts on your USB-to-TTL adapter before powering the board, and ensure your power supply can sustain 5V/3A under load.

3. **Log In & Check System State:** Open your serial terminal (`115200` baud), log in with the default credentials (`sunrise` / `sunrise`), and inspect basic system health:

```bash
hostname
uname -r
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_cur_freq
free -h
