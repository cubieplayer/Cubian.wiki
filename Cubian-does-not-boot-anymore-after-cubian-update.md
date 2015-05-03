This is a little howto what to do if cubieboard does not boot anymore after "update-cubian".

Obviously something goes wrong with the uboot part, but your actual installation in nand memory remains in order.
So what i did was that i booted from fresh cubian sd-card image, wrote contents of /dev/nandc to gzipped tar container on a usb-stick. Adjusted user and group ids on the sdcard image to be equal to the ones on nand. Then performed a nand-install from sd-card, deleted all contents of /dev/nandc and copied the before created tar.gz container to /dev/nandc.

1. Create fresh sd-card image and boot from sd-card
2. plug in usb stick 
3. mount usbstick 
```bash
sudo mkdir /mnt/flash
sudo mount /dev/sda1 /mnt/flash (where sda1 should be your usb-stick)
```
    
4. mount nand contents 
```bash 
sudo mkdir /mnt/nand
sudo mount /dev/nandc /mnt/nand
```

5. copy contents of /dev/nandc to usb stick
```bash
sudo tar -zcvf backup_dev_nandc.tar.gz /mnt/nand
```
6. adjust user and groups on the sd-image to be the same as on nand
```bash
sudo cp /mnt/nand/etc/passwd /etc/passwd
sudo cp /mnt/nand/etc/group /etc/group
```

7. Unmount nand
```bash
sudo umount /mnt/nand
```

8. Install SD-Image to nand
```bash
apt-get install cubian-nandinstall
sudo cubian-nandinstall
```

9. Delete contents from nand root filesystem
```bash
sudo mount /dev/nandc /mnt/nand
sudo rm -R /mnt/nand/*
```

10. unpack contents from your backup file on usb-stick to nandc
```bash
sudo tar -C / -zxvf /mnt/flash/backup_dev_nandc.tar.gz
```
This is where tar needs userid and groupid to be identical on sd-card boot image and the to be restored nand system otherwise it will complain.

11. Reboot
```bash
sudo shutdown -h now
```

12. remove sd-card
13. power up cubieboard


Hopefully that will be it.



