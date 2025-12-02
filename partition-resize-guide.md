# Partition Resize Guide: Ubuntu Live USB Method

This guide documents the process of resizing partitions after removing Windows from a dual-boot system.

## Overview

**Goal:** Resize partitions to allocate space between `/home/storage` and Ubuntu system partition.

**Current Layout:**
- `nvme0n1p1` (100MB) - EFI boot partition
- `nvme0n1p2` (420GB) - /home/storage (ext4)
- `nvme0n1p5` (57GB) - Ubuntu system partition (ext4)

**Target Layout:**
- `nvme0n1p1` (100MB) - EFI boot partition
- `nvme0n1p2` (200GB) - /home/storage (ext4)
- `nvme0n1p5` (~277GB) - Ubuntu system partition (ext4)

---

## Prerequisites

- Ubuntu Live USB (4GB minimum)
- Backup of important data (recommended)
- Power adapter connected (do not run on battery)
- At least 1-2 hours of time (partition move takes time)

---

## Step 1: Prepare a Live USB

### If you don't have a Live USB:

1. **Download Ubuntu ISO**
   - Visit: https://ubuntu.com/download/desktop
   - Download the latest Ubuntu Desktop ISO

2. **Create Bootable USB**

   **On Ubuntu:**
   - Use "Startup Disk Creator" (search in applications)
   - Select the ISO file
   - Select your USB drive
   - Click "Make Startup Disk"

   **On Windows:**
   - Download Rufus from https://rufus.ie/
   - Select your USB drive
   - Select the Ubuntu ISO
   - Click "Start"

   **On macOS:**
   - Download Etcher from https://www.balena.io/etcher/
   - Select the Ubuntu ISO
   - Select your USB drive
   - Click "Flash"

### If you already have a Live USB:
Skip to Step 2.

---

## Step 2: Boot from Live USB

1. **Insert the USB drive** into your computer

2. **Restart your computer**

3. **Access Boot Menu**
   - Press **F12** during boot (or F2/Del/Esc depending on your Dell Vostro model)
   - You should see a boot device selection menu

4. **Select USB Drive**
   - Choose "Boot from USB" or your USB drive name from the list

5. **Choose "Try Ubuntu"**
   - When the Ubuntu menu appears, select "Try Ubuntu" (NOT "Install Ubuntu")
   - Wait for the Live environment to load

---

## Step 3: Open GParted

Once you're in the Live Ubuntu environment:

**Method 1: Terminal**
```bash
sudo gparted
```

**Method 2: GUI**
1. Click "Show Applications" (9 dots icon)
2. Search for "GParted"
3. Click to open

---

## Step 4: Resize Partitions in GParted

### Important: Perform these operations IN ORDER!

### A. Shrink nvme0n1p2 (/home/storage) to 200GB

1. In GParted, select `/dev/nvme0n1` from the top-right dropdown
2. Right-click on `nvme0n1p2` (the 420GB partition)
3. Select "Resize/Move"
4. In the dialog:
   - Set "New size (MiB)" to `200000` (approximately 200GB)
   - Or drag the right edge of the partition slider to shrink it
5. Click "Resize/Move"
6. **Don't click Apply yet** - we'll apply all changes at once

### B. Move nvme0n1p5 (Ubuntu) to the Left

1. Right-click on `nvme0n1p5` (the 57GB Ubuntu partition)
2. Select "Resize/Move"
3. In the dialog:
   - Drag the partition box ALL THE WAY TO THE LEFT
   - This moves it to start right after nvme0n1p2
   - "Free space preceding" should be 0 or minimal
4. Click "Resize/Move"
5. **Note:** This operation will take 15-30 minutes as it physically moves all your data

### C. Expand nvme0n1p5 to Fill Remaining Space

1. Right-click on `nvme0n1p5` again
2. Select "Resize/Move"
3. In the dialog:
   - Drag the RIGHT edge of the slider all the way to the end
   - Or set "Free space following" to 0
   - This expands it to use all remaining space (~277GB total)
4. Click "Resize/Move"

### D. Apply All Operations

1. Click the green checkmark ✓ button (or Edit → Apply All Operations)
2. A warning dialog will appear - read it carefully
3. Click "Apply" to confirm
4. **Wait patiently** - the process will take time:
   - Shrinking: 5-10 minutes
   - Moving partition: 15-30 minutes
   - Expanding: 5-10 minutes
5. When complete, you'll see "All operations successfully completed"
6. Click "Close"

### E. Verify in GParted

Check that the layout now shows:
- `nvme0n1p1` - 100MB (fat32) - EFI
- `nvme0n1p2` - ~200GB (ext4) - /home/storage
- `nvme0n1p5` - ~277GB (ext4) - Ubuntu system

---

## Step 5: Reboot into Your System

1. Close GParted
2. Click the power icon in the top-right corner
3. Select "Restart"
4. **Remove the USB drive** when prompted or after the screen goes black
5. The system will boot into your Ubuntu installation

---

## Step 6: Verify the Results

After booting back into your Ubuntu system, open a terminal and run:

```bash
# Check partition layout
lsblk /dev/nvme0n1

# Check Ubuntu system partition size
df -h /

# Check storage partition size
df -h /home/storage
```

### Expected Output:

**lsblk output:**
```
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
nvme0n1     259:0    0 476.9G  0 disk
├─nvme0n1p1 259:1    0   100M  0 part /boot/efi
├─nvme0n1p2 259:2    0   200G  0 part /home/storage
└─nvme0n1p5 259:5    0   277G  0 part /
```

**df output:**
- `/` should show approximately 277GB total
- `/home/storage` should show approximately 200GB total

---

## Troubleshooting

### Issue: "Device or resource busy" error in GParted

**Solution:** Make sure you booted from the Live USB, not your installed system.

### Issue: Can't move partition 5

**Solution:**
- Make sure partition 2 has been shrunk first
- Ensure there's unallocated space between partitions 2 and 5

### Issue: System won't boot after resize

**Solution:**
1. Boot from Live USB again
2. Open terminal and run:
   ```bash
   sudo mount /dev/nvme0n1p5 /mnt
   sudo mount /dev/nvme0n1p1 /mnt/boot/efi
   sudo grub-install --boot-directory=/mnt/boot --efi-directory=/mnt/boot/efi /dev/nvme0n1
   sudo umount /mnt/boot/efi
   sudo umount /mnt
   ```
3. Reboot

### Issue: Partition move is taking very long

**Explanation:** Moving a partition physically relocates all data on disk. With 50GB+ of data, this can take 20-40 minutes depending on disk speed. Be patient and don't interrupt the process.

---

## What Was Changed

### Before:
- Windows partitions: ~442GB (deleted)
- Ubuntu system: 57GB
- Storage partition: 420GB (newly created from Windows space)

### After:
- Storage partition: 200GB (resized)
- Ubuntu system: ~277GB (expanded)
- Total Ubuntu storage: ~477GB

---

## Additional Notes

- The `/home/storage` partition automatically mounts on boot (configured in `/etc/fstab`)
- Windows has been completely removed from your system
- The EFI partition contains only Ubuntu boot files
- GRUB bootloader has been updated to remove Windows entries

---

## Backup Recommendation

Before performing major disk operations, always backup:
- Important files from `/home/lindon/`
- Any data in `/home/storage/`
- System configuration files if customized

You can backup to external drive or cloud storage.

---

## Summary of Commands Used (For Reference)

```bash
# View partition layout
lsblk /dev/nvme0n1
df -h

# Check partition table
sudo parted /dev/nvme0n1 print free

# Get partition UUID
sudo blkid /dev/nvme0n1p2

# Update GRUB
sudo update-grub

# Reload systemd
sudo systemctl daemon-reload
```

---

**Document Created:** 2025-12-02
**System:** Dell Vostro 15-3510
**Disk:** Micron 2210S NVMe 512GB
**Original OS:** Ubuntu/Windows Dual Boot
**Final OS:** Ubuntu Single Boot

---

## Support

If you encounter issues not covered in the troubleshooting section:
1. Check Ubuntu Forums: https://ubuntuforums.org/
2. Ask Ubuntu: https://askubuntu.com/
3. GParted documentation: https://gparted.org/documentation.php
