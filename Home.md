Welcome to the LUKS wiki!


NexusOne/CM6.1 as root:

> > mknod /dev/loop0 b 7 0
 > losetup /dev/loop0 /mnt/sdcard/test.img
 > cryptsetup luksFormat -c aes-plain /dev/loop0
> >  ./cryptsetup luksOpen /dev/loop0 crypttest
 ./cryptsetup status crypttest
 /dev/mapper/crypttest is active.
   type:  LUKS1
   cipher:  aes-cbc-plain
   keysize: 256 bits
   device:  /dev/loop0
   offset:  4096 sectors
   size:    2093056 sectors
   mode:    read/write
> >  mke2fs -O uninit_bg,resize_inode,extent,dir_index -L DroidCrypt0 -FF
/dev/mapper/crypttest
 > mount /dev/mapper/crypttest /data/foo
