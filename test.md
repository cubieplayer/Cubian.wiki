1. Mac系统
    1. **解压缩** 镜像

        如果镜像文件以`bz2`结尾

            bzip2 -d PATH_TO_CUBIAN.bz2

    1. unmount SD 卡

            sudo diskutil unmountDisk /dev/diskN

        **注：** 可通过 `diskutil list` 查看 disk 列表， 一般为 **disk1**

    1. 写入镜像到SD卡

            sudo dd if=PATH_TO_CUBIAN of=/dev/YOUR_DEVICE bs=4096; sync
1. Linux
  1. **Unzip** the img
  1. Write to your device  
    

            dd if=PATH_TO_CUBIAN of=/dev/YOUR_DEVICE bs=4096; sync

1. test