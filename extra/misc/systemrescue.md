# Installing from SystemRescue

[Return to the installation guide](../../arch_kde_tutorial.md#optional-using-systemrescue-to-install).

The main guide assumes the official Arch ISO. I sometimes use [SystemRescue](https://www.system-rescue.org/) instead because its XFCE desktop lets me browse documentation and copy configuration examples during installation.

I recommend the official ISO for a first installation. Use this alternative once you are comfortable with the process.

## Start the live environment

Write the latest SystemRescue ISO to a USB drive and boot it. Start XFCE:

```sh
startx
```

Configure the keyboard and network through the desktop, then open a terminal. Run the following commands as root.

## Prepare the package repositories

SystemRescue uses a snapshot of the Arch Linux repositories by default. To install an up-to-date Arch Linux system, we need to use its rolling repository configuration instead.

The mirrorlist included with SystemRescue may contain outdated or discontinued mirrors, resulting in HTTP 404 or 410 errors when synchronizing package databases.

Replace the existing mirrorlist with Arch Linux's geographically distributed Tier 1 mirror:

```sh
echo 'Server = https://geo.mirror.pkgbuild.com/$repo/os/$arch' > /etc/pacman.d/mirrorlist
```

Force a refresh of the rolling package databases:

```sh
pacman --config=/etc/pacman-rolling.conf -Syy
```

Update the Arch Linux signing keys:

```sh
pacman --config=/etc/pacman-rolling.conf -S archlinux-keyring
```

Install Reflector:

```sh
pacman --config=/etc/pacman-rolling.conf -S reflector
```

Do not perform a full system upgrade (`pacman -Syu`) in the SystemRescue environment. Updating packages such as the kernel may render the live environment unstable or unusable.

Follow the main installation guide, using its Reflector commands to generate a mirrorlist appropriate for your location. You can skip installing Reflector again.

## Install the base system

Once the partitions have been prepared and mounted according to the main guide, install the base system using SystemRescue's rolling repository configuration:

```sh
pacstrap -C /etc/pacman-rolling.conf -K /mnt base nano sudo
```

The `-C` option selects the rolling repository configuration, while `-K` initializes a separate package signing keyring for the new installation.

Continue following the main installation guide. Once inside the new system with `arch-chroot`, use the regular `pacman` commands without specifying SystemRescue's rolling configuration.

## Troubleshooting

### Package database download fails

If synchronizing the package databases still fails, check `/etc/pacman-rolling.conf` and ensure that the official repositories use the updated mirrorlist:

```ini
[core]
Include = /etc/pacman.d/mirrorlist

[extra]
Include = /etc/pacman.d/mirrorlist
```

If you are using an older SystemRescue release, remove the obsolete `[community]` repository and its associated `Include` line. Arch Linux permanently removed this repository in March 2025.

Retry synchronization:

```sh
pacman --config=/etc/pacman-rolling.conf -Syy
```

### Partition device reported as busy

Identify the target disk and check whether any of its partitions are mounted:

```sh
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

Unmount any affected partitions and deactivate any active swap on the target disk before proceeding.

Ask the kernel to reread the disk's partition table. For the NVMe example used in the main guide:

```sh
partprobe /dev/nvme0n1
```

Replace `/dev/nvme0n1` with your actual disk if necessary.

Retry the partitioning step once the device is no longer busy.
