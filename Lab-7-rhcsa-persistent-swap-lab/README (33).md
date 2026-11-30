# RHCSA Lab — Configure Persistent Swap

## Practice question

Create a 2 GiB swap partition that activates automatically at boot while preserving the original swap.

## Worked answer

Create a partition in free disk space, set its type to Linux swap, and initialize it with `mkswap`. Append its swap UUID to `/etc/fstab`, then verify that both the new and existing swap areas are active after reboot.

This lab uses `/dev/sdb` and adds `/dev/sdb2`. Use the device names and UUID from your own VM when repeating the exercise.

## 1. Inspect the disk and existing swap

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
swapon --show
sudo fdisk -l
```

| Command | What it shows and why it matters |
| --- | --- |
| `lsblk -o …` | Shows the selected columns for disks and partitions. Check their names, sizes, formats, and mount points before editing the disk. |
| `swapon --show` | Lists active swap areas. Record them so you can check that they are still active after the change. |
| `sudo fdisk -l` | Lists partition tables and sector boundaries. Use it to identify the target disk and whether it uses MBR or GPT. |

## 2. Create the partition

```bash
sudo fdisk /dev/sdb
```

| Input | Purpose |
| --- | --- |
| `p`, then `F` | Review the partition table and locate contiguous unallocated space. |
| `n`, then `p`, then `2` | Create primary partition 2 on the lab's MBR disk. |
| Enter at **First sector** | Accept the default after confirming it points to the intended free region. |
| `+2G` at **Last sector** | Request a 2 GiB partition when enough space is available. |
| `t`, then `2`, then `82` | Set partition 2 to Linux swap on MBR. On GPT, select **Linux swap** from the type list. |
| `p`, then `w` | Verify the new partition's size and type, then write the partition table. Use `q` to discard unsaved changes. |

**Lab result.** The free region contained 4,192,256 sectors of 512 bytes, or 2,146,435,072 bytes. The lab used the default last sector to consume the remaining space. The resulting partition was 1 MiB short of exactly 2 GiB and displayed as `2G`. For an exact 2 GiB partition, use a free region that can accommodate `+2G`.

## 3. Initialize swap and configure it for boot

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE /dev/sdb
sudo mkswap /dev/sdb2
sudo blkid /dev/sdb2
sudo vim /etc/fstab
```

1. Use `lsblk` to confirm the kernel sees the new partition. Verify its device name before running `mkswap`, which writes to the specified partition.
2. Use `mkswap` to write the swap header and generate its UUID. The partition type set in `fdisk` describes the intended use. The header prepares the space for swap.
3. Use `blkid` to confirm `TYPE="swap"` and copy the `UUID` value.
4. In `/etc/fstab`, keep the existing swap entries and append the new entry. Replace the example UUID with your own if repeating the lab.

```fstab
UUID=8ac788a1-92d2-4ae0-9885-81b56234f985 none swap defaults 0 0
```

| Field | Meaning |
| --- | --- |
| `UUID=…` | Identifies the swap area even if its device name changes. |
| `none` | The entry has no filesystem mount point. |
| `swap` | Declares the entry as swap. |
| `defaults` | Uses the default options. |
| First `0` | Excludes the entry from `dump`. |
| Second `0` | Excludes the entry from boot-time filesystem checks. |

In Vim, press `G`, then `o` to append the line. Press Escape, type `:wq`, and press Enter to save.

## 4. Activate and verify

```bash
sudo systemctl daemon-reload
sudo swapon -a
swapon --show
```

`daemon-reload` refreshes systemd's generated units after the configuration change. `swapon -a` activates eligible `/etc/fstab` swap entries immediately. `swapon --show` confirms which swap areas are active.

Reboot the lab VM with `sudo reboot`. After logging in, run `swapon --show` before manually activating swap. In this lab, the output listed `/dev/dm-1`, `/dev/sdb1`, and the new `/dev/sdb2`. Seeing all three immediately after reboot verifies boot activation and preservation of existing swap.

## Practice and troubleshooting Q&A

**1. What is swap, and what does `USED 0B` mean?**  
Linux can move inactive memory pages to swap to free RAM. `0B` means the active swap area is currently empty.

**2. Why did `fdisk` return “Value out of range”?**  
The partition number prompt expects a number such as `2`, and the first sector prompt expects a location. Enter `+2G` at the last sector prompt.

**3. How do I check the exact partition size?**  
Run `lsblk -b -o NAME,SIZE /dev/sdb2`. The `-b` option displays bytes so you can see the difference hidden by the rounded `2G` display.

**4. What is the difference between `UUID` and `PARTUUID`?**  
`UUID` identifies the swap signature created by `mkswap`. `PARTUUID` identifies the partition table entry. Copy the swap UUID for the `UUID=` field used here.

**5. Why edit `/etc/fstab` before running `swapon -a`?**  
`swapon -a` reads `/etc/fstab`. After saving the new entry, the command can activate it now and the boot process can activate it later.

**6. What if `swapon` cannot find the UUID?**  
Run `sudo blkid /dev/sdb2`, compare its UUID with the saved entry, and fix any typo. Reload systemd, rerun `sudo swapon -a`, and check `swapon --show`.

**7. How do I verify that the original swap was preserved?**  
Compare the active swap list from before the change with the list after reboot. The original entries should appear alongside the new partition.

**8. Which swap area does Linux use first?**  
Linux prefers higher-priority swap. In the lab output, `-2` was higher than `-3` and `-4`, so `/dev/dm-1` had the highest priority.
