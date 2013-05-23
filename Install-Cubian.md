In this tutorial you will learn how to install Cubian to your Cubieboard on both micro-SD card and NAND.

### Download

***

Currently you can download Cubian at [Github.io](http://cubieplayer.github.io/Cubian/dist/). So far, the newest version is **r1**.

### Install to Micro-SD card

***

* Linux
  1. **Unzip** the img
```bash
bzip2 -d PATH_TO_CUBIAN.bz2
```
  1. Write to your device
```bash
dd if=PATH_TO_CUBIAN of=/dev/YOUR_DEVICE bs=1M
```
* Windows users
  1. Download **Image writer**.  
[Link1](https://github.com/downloads/openSUSE/kiwi/ImageWriter.exe) [Link2](http://cubieplayer.github.io/Cubian/tools/)
  1. **Unzip** the img  
Please use [7-zip](http://www.7-zip.org/) to unzip the IMG file
  1. **Rename** the img  
Our **Image writer** only recognize file with a **raw** extension, so rename the image file.Press `windows` and `R`,run `cmd.exe` and then execute the DOS command
```
rename PATH_TO_CUBIAN PATH_TO_CUBIAN.raw
```
  1. Write the Img to your device  
![Image Writer Screenshot](https://raw.github.com/cubieplayer/static_files/gh-pages/images/imagewriter.jpg)

### Install to NAND

***

Install Cubian to NAND is pretty simple. 
* First, you need to install it to Micro-SD card by the tutorial above, then boot and login to your Cubieboard. the default username and password is **cubie**
* Once you logged in, execute the following command  
```
sudo ~/nandinstall/install.sh
```

### Screenshots

***

* Screenshots of Cubian running on Mirco-SD card

![Cubian Mirco-SD](https://raw.github.com/cubieplayer/static_files/gh-pages/images/sd-df.jpg)
![Cubian Mirco-SD](https://raw.github.com/cubieplayer/static_files/gh-pages/images/sd-free.jpg)

* Screenshots of Cubian running on NAND

![Cubian Mirco-SD](https://raw.github.com/cubieplayer/static_files/gh-pages/images/nand-df.jpg)
![Cubian Mirco-SD](https://raw.github.com/cubieplayer/static_files/gh-pages/images/nand-free.jpg)