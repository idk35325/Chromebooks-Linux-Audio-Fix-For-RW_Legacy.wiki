Welcome to the Chromebooks-Linux-Audio-Fix-For-RW_Legacy wiki!



This project restores working audio (speakers and headphones) on Any Chromebook running Linux, without needing a full ROM Flash.


But How Do It Works|  Forces the Intel audio driver to use the legacy HDA audio interface

How Do I   Install




(Manual Method)   

 Install neno

sudo apt install nano

sudo dnf install nano

sudo pacman -S nano

If you already have nano installed, you can manually add the audio fix to GRUB.

Open the GRUB configuration file

sudo nano /etc/default/grub

Find the line

GRUB_CMDLINE_LINUX_DEFAULT=

change TO

GRUB_CMDLINE_LINUX_DEFAULT="quiet splash snd_intel_dspcfg.dsp_driver=3"

💡 Important: Do not change the _DEFAULT part — that’s the correct GRUB variable name.

Save and exit nano

Press Ctrl + O → then Enter to save

Press Ctrl + X to exit

Update GRUB

sudo update-grub

Reboot your Chromebook

sudo reboot

Confirmed working on Chromebooks:

🟢 HP Chromebook x360 14a-ca0
Tested Linux distributions:

🟢 Pop!_OS 22.04 / 24.04
🟢 Ubuntu 22.04 / 24.04
🟢 Lubuntu 22.04 / 24.04
🟢 Kubuntu 22.04 / 24.04
Confirmed working on platform processor:

🟢 GEMINI LAKE
** Confirmed working processors:**

🟢 INTEL CELERON N4120
May also work on:

🟡 Linux Mint
🟡 Debian
🟡 Fedora
🟡 Elementary OS
🟡 GalliumOS (with custom kernel)
🟡 Arch Linux

If you test and confirm it works on other distros " More Chromebooks Models " platform processor " and processors , please open an issue or pull request so we can update the list!  GitHub link  https://github.com/idk35325/Chromebooks-Linux-Audio-Fix-For-RW_Legacy

This project provides a tested audio fix when running Linux with MrChromebox rw_legacy firmware.
[WIP]




