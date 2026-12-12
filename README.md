# 🧪 Virtual Lab Setup

**Task 2 · VirtualWorks Ethical Hacking Internship**
**Author:** Maryam Batool · **Date:** 12 December 2026

A safe, isolated practice lab with **Kali Linux** running in a virtual machine on **VMware Workstation Pro**, a desktop virtualization program of the same kind as VirtualBox.

📄 **[Read the full PDF report](Virtual_Lab_Setup_Maryam_Batool.pdf)**

## 🖥️ Lab Summary

| Item | Value |
|------|-------|
| Host operating system | Windows 11 Pro (Build 26200) |
| RAM | 8 GB (7.87 GB usable) |
| Free disk space | 43.1 GB free of 216 GB on C: (measured after setup) |
| Virtualization enabled | Yes |
| Virtualization software | VMware Workstation Pro 25H2u1 (25.0.1.25219725) |
| Kali image | kali-linux-2026.2-vmware-amd64 |
| Downloaded from | kali.org (official Pre-built VMs page) |
| SHA256 checksum | Not repeated: the downloaded archive was deleted to free disk space |
| VM resources | 3 GB RAM, 2 CPU cores |
| Network mode for updates | NAT |
| Default password changed | 12 December 2026 |
| System updated | 12 December 2026 |
| Snapshot | clean-install, 12 December 2026 (8:02 pm) |

## 🪜 Setup Steps

### 1. Check the computer
The task recommends about 8 GB of RAM and 30 GB of free disk space, with virtualization enabled. The disk screenshot was taken after the lab was installed, so it shows the space left, not the space before setup.

![Windows version and installed RAM](screenshots/01-windows-about.png)
*Figure 1. Windows version and installed RAM*

![Free disk space on the system drive (after setup)](screenshots/02-disk-space.png)
*Figure 2. Free disk space on the system drive (after setup)*

![Task Manager showing Virtualization: Enabled](screenshots/03-virtualization-enabled.png)
*Figure 3. Task Manager showing Virtualization: Enabled*

### 2. Install the software and download Kali
VMware Workstation Pro was installed, and the Kali image was downloaded only from the official **kali.org** site. kali.org publishes a SHA256 checksum for the image, but I did not repeat the comparison because I deleted the archive afterwards to free disk space.

![VMware Workstation version](screenshots/04-vmware-version.png)
*Figure 4. VMware Workstation version*

![Official kali.org page with the published SHA256 checksum](screenshots/05-kali-download-checksum-page.png)
*Figure 5. Official kali.org page with the published SHA256 checksum*

![Kali image files in the Downloads folder](screenshots/06-kali-image-downloads.png)
*Figure 6. Kali image files in the Downloads folder*

### 3. Import the image and start the machine
The VM was given 3 GB of RAM and 2 CPU cores, which suits a host with only 8 GB of RAM.

![Virtual machine settings: memory and processors](screenshots/07-vm-settings-ram-cpu.png)
*Figure 7. Virtual machine settings: memory and processors*

![Kali Linux running in the virtual machine](screenshots/08-kali-running.png)
*Figure 8. Kali Linux running in the virtual machine*

### 4. Log in, change the password and update
The default password was changed with `passwd`, then the system was updated with `sudo apt update` and `sudo apt full-upgrade -y`. The first attempt stopped on a package dependency error, which `sudo apt --fix-broken install` fixed before the upgrade finished without errors.

![Password changed successfully (new password not shown)](screenshots/09-password-changed.png)
*Figure 9. Password changed successfully (new password not shown)*

![End of the system update, with the date](screenshots/10-update-finished.png)
*Figure 10. End of the system update, with the date*

### 5. Use NAT networking for updates
NAT lets the VM reach the internet for updates while keeping it hidden from other devices. The update in Figure 10 downloaded packages from kali.org, which shows NAT gives internet access.

![Network adapter set to NAT](screenshots/11-network-nat.png)
*Figure 11. Network adapter set to NAT*

| Mode | Who can reach the VM | Internet access? | When to use it |
|------|----------------------|------------------|----------------|
| **NAT** | Only the host. Outside devices cannot start a connection to it. | Yes, through the host's connection | Updates and downloads, the safe default for Kali |
| **Host-only** | Only the host and other VMs on the same private network | No | Attacking deliberately vulnerable machines in a closed lab |
| **Bridged** | Every device on the real network, as if it were a separate computer | Yes, directly | When the VM must act as a real network device. Never for vulnerable machines |

### 6. Take the "clean-install" snapshot
The snapshot was taken after the update, so a broken experiment can be undone by restoring it.

![Taking the snapshot named clean-install](screenshots/12-take-snapshot.png)
*Figure 12. Taking the snapshot named clean-install*

![Snapshot Manager showing the snapshot](screenshots/13-snapshot-manager.png)
*Figure 13. Snapshot Manager showing the snapshot*

## 🔒 Why a Practice Lab Must Be Isolated

A practice lab contains tools and machines that are built to be attacked, so anything inside it may be unsafe. If a vulnerable machine such as Metasploitable were reachable from the internet, real attackers could find and exploit it. Isolation also stops my own testing from touching other devices on my home or college network, which would be unauthorised and illegal. It keeps any malware I study away from my real files and accounts. Because the lab is separate, I can make mistakes freely and return to the "clean-install" snapshot.

> **Rule for later tasks:** a deliberately vulnerable machine only ever goes on a host-only network, never bridged.

## ✅ Final Checks

- [x] Kali was downloaded from kali.org, not a third-party site
- [x] The default password has been changed
- [x] The snapshot "clean-install" exists
- [x] Practice is done only in my own lab or with written permission

## 📚 References

1. Kali Linux, "Get Kali": https://www.kali.org/get-kali/
2. Kali Linux documentation, virtualization: https://www.kali.org/docs/virtualization/
