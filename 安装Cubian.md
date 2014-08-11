在这篇教程里你将学到如何安装Cubian到你的Cubieboard里，包括Micro-SD卡安装与NAND安装。

# 下载

现在你可以从[官网](http://cn.cubian.org/downloads/)下载Cubian。

# 安装到Micro-SD卡

1. Linux系统
    1. **解压缩** 镜像

        如果镜像文件以`bz2`结尾

            bzip2 -d PATH_TO_CUBIAN.bz2

        如果镜像文件以`7z`结尾

            apt-get install p7zip-full
            7z -x PATH_TO_CUBIAN.7z

    1. 写入镜像到SD卡

        dd if=PATH_TO_CUBIAN of=/dev/YOUR_DEVICE bs=4096; sync

1. Mac系统
    1. **解压缩** 镜像

        如果镜像文件以`bz2`结尾

            bzip2 -d PATH_TO_CUBIAN.bz2

    1. unmount SD 卡

            sudo diskutil unmountDisk /dev/diskN

        **注：** 可通过 `diskutil list` 查看 disk 列表， 一般为 **disk1**

    1. 写入镜像到SD卡

            sudo dd if=PATH_TO_CUBIAN of=/dev/YOUR_DEVICE bs=4096; sync

1. Windows系统
    1. 下载 **镜像写入工具**

        [下载链接一](https://github.com/downloads/openSUSE/kiwi/ImageWriter.exe) [下载链接二](http://cubieplayer.github.io/Cubian/tools/)

            bzip2 -d PATH_TO_CUBIAN.bz2

    1. **解压缩** 镜像

        请使用 [7-zip](http://www.7-zip.org/) 解压缩镜像文件

    1. **重命名** 镜像文件

        **镜像写入工具**目前只识别后缀名为 **raw** 的文件, 所以我们要重命名镜像文件。按住`Windows`+`R`运行`cmd.exe`，执行DOS命令

            rename PATH_TO_CUBIAN PATH_TO_CUBIAN.raw

    1. 写入镜像到SD卡

        ![镜像写入工具截图](https://raw.github.com/cubieplayer/static_files/gh-pages/images/imagewriter.jpg)

# 安装到NAND

安装Cubian到NAND是一件相当简单的事情

1. 首先，你需要按照上面的教程安装系统到SD卡中，然后重启并登录到你的Cubieboard。默认的用户名和密码均为 **cubie**。
2. 一旦登录成功，执行下面的命令即可

        sudo ~/nandinstall/install.sh

    最新发布R5的版本已经移除了nandinstall这个文件夹，因此你需要手动安装运行。安装前要先清除缓存，并更新。否则会安装失败。

        $ sudo rm -rf /var/lib/apt/lists/*
        $ sudo apt-get update
        $ sudo apt-get install cubian-nandinstall
        $ sudo cubian-nandinstall

# 屏幕截图

* Cubian运行在SD卡上的屏幕截图

![Cubian Mirco-SD](https://raw.github.com/cubieplayer/static_files/gh-pages/images/sd-df.jpg)
![Cubian Mirco-SD](https://raw.github.com/cubieplayer/static_files/gh-pages/images/sd-free.jpg)

* Cubian运行在NAND上的屏幕截图

![Cubian Mirco-SD](https://raw.github.com/cubieplayer/static_files/gh-pages/images/nand-df.jpg)
![Cubian Mirco-SD](https://raw.github.com/cubieplayer/static_files/gh-pages/images/nand-free.jpg)