# SSH ramdisk on the iPad Air 1 with iOS 10.3.3

Steps are from the Legacy iOS Kit wiki page "SSH Ramdisk":
https://github.com/LukeZGD/Legacy-iOS-Kit/wiki/SSH-Ramdisk

## What you need

- A Linux or macOS computer. CachyOS is supported.
- The iPad Air 1 on iOS 10.3.3.
- A data cable. Use a USB 2 port if the exploit fails.

## Steps

1. Get the kit and start it:

   ```
   git clone https://github.com/LukeZGD/Legacy-iOS-Kit.git
   cd Legacy-iOS-Kit
   ./restore.sh
   ```

2. In the menu, pick `Useful Utilities`, then `SSH Ramdisk`.
3. Let the kit put the iPad in pwned DFU and boot the ramdisk. A7 is a checkm8 chip, so the kit can do this by itself.
4. If the kit asks which ramdisk iOS build to use, pick the iOS 10.3.3 build or a newer one. A ramdisk older than the installed iOS cannot reach the data partition.
5. When the ramdisk is up, connect (password `alpine`):

   ```
   ssh -p 6414 root@127.0.0.1
   ```

   Or use FileZilla with `sftp://127.0.0.1`, port `6414`, user `root` or `mobile`, password `alpine`.
6. Mount the root filesystem (iOS 10.3.x and newer):

   ```
   mount_apfs /dev/disk0s1s1 /mnt1
   ```

7. Mount the data partition and read it:

   ```
   mount_apfs /dev/disk0s1s2 /mnt2
   ls /mnt2
   ```

   Then copy files out with `scp` or FileZilla.

## What does not work below iOS 11.3

- The `mount_filesystems` command is for iOS 11.3 and newer only. Do not use it on 10.3.3.
- Writing to the data partition has issues on 64-bit devices below iOS 11.3.
- Mounting the filesystems on a version below 11.3 can put the iPad in a bootloop. The kit's own warning says this.
- So on 10.3.3, plan to read `/mnt2` and copy files out. Do not count on writing to it.
- The kit also warns that `mount_filesystems` has issues on tether-downgraded devices.

## If the data mount fails

- Check that you picked an iOS 10.3.3 or newer ramdisk.
- The kit's menu has `Reboot Device` and `Exit`. `Exit` leaves the ramdisk running, so you can connect again.
- You can connect to a running ramdisk again with `./restore.sh --sshrd-menu`.
