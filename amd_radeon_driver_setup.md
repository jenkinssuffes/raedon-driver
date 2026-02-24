# AMD Radeon HD 8670M Driver Installation Guide for Ubuntu 24 LTS

## System Information
- Graphics Card: AMD Radeon HD 8670A/8670M/8690M / R5 M330 / M430 / Radeon 520 Mobile
- Device ID: 1002:6660
- Subsystem: Hewlett-Packard Company [103c:1970]

## Overview
The AMD Radeon HD 8670M is an older mobile GPU that should work with open-source drivers available in Ubuntu 24. This guide will help you install the necessary drivers to get your graphics card working properly.

## Step-by-Step Installation Process

### Step 1: Update Your System
```bash
sudo apt update
sudo apt upgrade
```

### Step 2: Install Required Dependencies
```bash
sudo apt install build-essential dkms linux-headers-$(uname -r)
```

### Step 3: Install AMD Open Source Drivers
For your older Radeon card, the open-source "radeon" driver should be used. Install the complete graphics stack:
```bash
sudo apt install mesa-vulkan-drivers mesa-vulkan-drivers:i386
sudo apt install libvulkan1 libvulkan1:i386
sudo apt install libglx-mesa0 libgl1-mesa-glx libgl1-mesa-dri
sudo apt install xserver-xorg-video-radeon
```

### Step 4: Check Current Kernel Modules
Check if the correct kernel modules are loaded:
```bash
lsmod | grep -E "(radeon|amdgpu)"
```

### Step 5: Configure GRUB (if needed)
Sometimes the graphics card needs specific kernel parameters. Edit the GRUB configuration:
```bash
sudo nano /etc/default/grub
```

Add or modify the GRUB_CMDLINE_LINUX_DEFAULT line to include these parameters:
```
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash radeon.modeset=1"
```

Then update GRUB:
```bash
sudo update-grub
sudo reboot
```

### Step 6: Verify Installation
After rebooting, check if your graphics card is detected:
```bash
lspci | grep -i radeon
lspci -nn | grep '\[03'
glxinfo | grep -i radeon
```

### Step 7: Troubleshooting
If the graphics still don't work properly:

#### Option A: Force load radeon module
```bash
echo 'radeon' | sudo tee -a /etc/modules
sudo depmod -a
sudo modprobe radeon
```

#### Option B: Blacklist conflicting modules (if needed)
If you encounter issues with the amdgpu module:
```bash
echo 'blacklist amdgpu' | sudo tee -a /etc/modprobe.d/blacklist-amd.conf
```

Then update initramfs:
```bash
sudo update-initramfs -u
sudo reboot
```

### Step 8: Test Graphics Performance
Once working, test your graphics with:
```bash
glxgears
```

## Alternative Method: Using Ubuntu's Additional Drivers
Ubuntu often includes a GUI tool for proprietary drivers:
```bash
ubuntu-drivers devices
sudo ubuntu-drivers autoinstall
```

## Important Notes
- The Radeon HD 8670M is supported by the open-source radeon driver
- This is an older GCN 1.0 architecture card that does not support the newer AMDGPU driver
- The radeon kernel module is the correct one for this hardware
- Make sure Secure Boot is disabled in BIOS if using custom kernels

## Checking Driver Status After Installation
To verify your driver status after installation, run:
```bash
# Check loaded modules
lsmod | grep radeon

# Check X server info
xdpyinfo | grep -i vendor

# Check OpenGL renderer
glxinfo | grep "OpenGL renderer"

# Check DRI status
glxinfo | grep -i dri
```

## Reverting Changes (if needed)
If you encounter issues, you can remove the changes:
```bash
sudo apt remove --purge mesa-vulkan-drivers xserver-xorg-video-radeon
sudo apt autoremove
sudo apt autoclean
```

Then remove any custom GRUB entries you added and run:
```bash
sudo update-grub
```

## References
- AMD Linux driver documentation
- Ubuntu community wiki on AtiHowto
- Mesa 3D documentation