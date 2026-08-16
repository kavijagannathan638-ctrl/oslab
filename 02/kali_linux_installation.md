KALI LINUX INSTALLATION - EXPERIMENT 02
========================================

AIM:
To install Kali Linux operating system on a laptop and verify its successful installation.

REQUIREMENTS:
- Laptop/Desktop Computer
- Minimum 4 GB RAM (8 GB recommended)
- Minimum 20 GB free disk space
- USB Flash Drive (8 GB or higher)
- Kali Linux ISO Image
- Bootable USB Creation Tool (Rufus/Balena Etcher)

PROCEDURE:
Step 1: Download Kali Linux ISO from official website
Step 2: Create bootable USB using Rufus
Step 3: Configure BIOS/UEFI - set USB as first boot device
Step 4: Select Graphical Install, configure language/location/keyboard
Step 5: Create user account and password
Step 6: Disk partitioning (Guided - Use Entire Disk or Manual)
Step 7: Install base system and GRUB bootloader
Step 8: Remove USB and restart

VERIFICATION COMMANDS:
$ uname -a
$ cat /etc/os-release
$ whoami
$ hostname
$ lscpu
$ df -h

SAMPLE OUTPUT:
$ uname -a
Linux kali 6.6.0-kali3-amd64 #1 SMP PREEMPT_DYNAMIC x86_64 GNU/Linux

$ whoami
kali

$ hostname
kali

RESULT:
Kali Linux was successfully installed and verified using system information commands.

PRECAUTIONS:
1. Backup important data before installation
2. Ensure sufficient battery backup or power supply
3. Verify downloaded ISO image integrity
4. Allocate adequate disk space
5. Remove bootable USB only after installation is complete
