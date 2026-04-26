# Boot

Katela OS uses [GRUB](https://en.wikipedia.org/wiki/GNU_GRUB) for the bootloader. In the open source, the GRUB directory is located at iso/boot/grub. There is a grub.cfg file there which contains the GRUB settings, but I would not recommend touching them. The _Makefile_ is responsible for building, testing the system, and also for GRUB setup

## Building

If you want to make a distribution for Katela OS, here's what you need:

1. Install packages
```bash
sudo apt update
sudo apt install build-essential nasm grub-pc-bin xorriso qemu-system-x86 make gcc-multilib
```

2. Modify code

3. Build a distro
```bash
make
```
After that, the _katela.iso_ file will appear in the folder. To test it right away, type
```bash
make run
```

# Standart

Standart is the official update manager of Katela. It is responsible for maintaining Katela itself and for supporting other distributions. If you want to modify the package manager named 'standart', go to _include/standart.h_. Standart helps to find out information about this version of the OS, drivers, and other things. Standart is essentially a separate part of the kernel, but one that is responsible not for data, but for system information