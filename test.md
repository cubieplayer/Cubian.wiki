1. Linux
  1. **Unzip** the img
    If the img filename end with `bz2`

        bzip2 -d PATH_TO_CUBIAN.bz2

    If it ends with `7z`

        apt-get install p7zip-full
        7z x PATH_TO_CUBIAN.7z

  1. Write to your device
    
        dd if=PATH_TO_CUBIAN of=/dev/YOUR_DEVICE bs=4096; sync