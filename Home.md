Welcome to the todo wiki!
# Выравнивание разделов

### Определение физического и логического размера сектора диска

In theory, the Linux kernel should return information on the physical sector size in the `/sys/block/sdX/queue/physical_block_size` pseudo-file and on the logical sector size in the `/sys/block/sdX/queue/logical_block_size pseudo-file`, where `sdX` is your device's node name.

In practice, however, the physical block size information is often spurious and disk utilities can't reliably detect the presence of such disks. So you may need to look up your drive's specifications on the manufacturer's website or in other ways. The `/sys/block/sdX/device/model` pseudo-file holds the device's model number, so you can look there, and then check with the manufacturer. If in doubt, assume that your disk is an Advanced Format model – most new disks are.

```
$ cat /sys/block/sda/queue/physical_block_size
512
$ cat /sys/block/sda/queue/logical_block_size
512
$ cat /sys/block/sda/device/model
TOSHIBA MG03ACA2
```

## Ссылки

- [x] [ThomasKrennWiki: Partition Alignment](https://www.thomas-krenn.com/en/wiki/Partition_Alignment). Здесь есть еще много ссылок по теме.
- [x] [Linux on 4KB-sector disks: Practical advice](http://www.ibm.com/developerworks/linux/library/l-4kb-sector-disks/)
- [ ] https://lwn.net/Articles/377897/
- [ ] https://wiki.archlinux.org/index.php/Advanced_Format
- [ ] https://wiki.archlinux.org/index.php/Partitioning#Partition_alignment
- [ ] https://www.thomas-krenn.com/en/wiki/Linux_Software_RAID#Testing_the_Alignment

- [x] http://www.paragon.ru/landing-pages/wp/paragon_alignment_tool.html
