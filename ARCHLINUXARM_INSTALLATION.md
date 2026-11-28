# Arch Linux ARM on ROCK 5B NVMe

Install from **BredOS Mainline**, an Arch-based OS booted from a microSD card. The commands below assume the NVMe is `/dev/nvme0n1`.

> **Warning:** Partitioning and formatting erase the NVMe. Verify the device with `lsblk` before proceeding.

## 1. Prepare the NVMe

```sh
sudo pacman -S dosfstools xfsprogs
printf 'label: gpt\n,1G,U\n,,L\n' | sudo sfdisk /dev/nvme0n1
sudo mkfs.fat -F 32 /dev/nvme0n1p1
sudo mkfs.xfs /dev/nvme0n1p2
sudo mkdir -p /mnt/alarm
sudo mount /dev/nvme0n1p2 /mnt/alarm
sudo mkdir -p /mnt/alarm/boot/efi
sudo mount /dev/nvme0n1p1 /mnt/alarm/boot/efi
```

## 2. Extract Arch Linux ARM

Download the current aarch64 root filesystem from [Arch Linux ARM](https://archlinuxarm.org/about/downloads), then extract it as root:

```sh
sudo -i
bsdtar -xpf /home/arch/Downloads/ArchLinuxARM-aarch64-latest.tar.gz -C /mnt/alarm
exit
genfstab -U /mnt/alarm | sudo tee /mnt/alarm/etc/fstab
```

Adjust the archive path if it was saved elsewhere.

## 3. Install kernel and boot tools

```sh
sudo arch-chroot /mnt/alarm
pacman-key --init
pacman-key --populate archlinuxarm
pacman -Syu linux-aarch64 xfsprogs grub efibootmgr
```

If pacman reports that Landlock sandboxing is unsupported by the running microSD kernel, retry the package command with `--disable-sandbox`.

Set passwords and build the initramfs:

```sh
passwd root
passwd alarm
mkinitcpio -P
```

## 4. Install and configure GRUB

Install GRUB to the NVMe EFI partition without changing firmware boot entries:

```sh
grub-install --target=arm64-efi --efi-directory=/boot/efi --removable --no-nvram
```

Get the root partition UUID with `blkid /dev/nvme0n1p2`. Add this entry to `/etc/grub.d/40_custom`, replacing `ROOT_UUID` with that value:

```grub
menuentry 'Arch Linux ARM' --id alarm {
    search --no-floppy --fs-uuid --set=root ROOT_UUID
    linux /boot/Image root=UUID=ROOT_UUID rw rootwait console=tty1
    initrd /boot/initramfs-linux.img
    devicetree /boot/dtbs/rockchip/rk3588-rock-5b.dtb
}
```

Set `GRUB_DEFAULT=alarm` in `/etc/default/grub`, then generate the configuration:

```sh
grub-mkconfig -o /boot/grub/grub.cfg
exit
sudo umount -R /mnt/alarm
```

## 5. Configure firmware for mainline Linux and NVMe boot

The ROCK 5B needs boot firmware in SPI, microSD, or eMMC. If UEFI is currently available only with the microSD inserted, install the official **ROCK 5B** EDK2 firmware to SPI; use the ROCK 5B image, not the 5B+ image. Back up SPI before writing, and keep the microSD as recovery media.

In UEFI setup, set:

**Device Manager → Rockchip Platform Configuration → ACPI / Device Tree → Compatibility Mode: Mainline**

This selects firmware compatibility for the mainline kernel.

After configuring firmware and installing it to SPI, power off, remove the microSD, and boot. The expected path is UEFI → GRUB → Arch Linux ARM. Keep the microSD until NVMe boot succeeds.

## Optional: Plasma and Vulkan

```sh
sudo pacman -S vulkan-panfrost vulkan-tools

sudo pacman -S powerdevil power-profiles-daemon
sudo systemctl enable power-profiles-daemon.service

sudo pacman -S plasma-meta plasma-login-manager konsole dolphin ark alsa-card-profiles pipewire-alsa alsa-utils wireplumber
sudo systemctl enable --now plasmalogin.service
```
