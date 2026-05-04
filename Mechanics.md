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

## Drivers

Katela uses drivers for input (keyboard.c) and for [output(vga.c)](https://en.wikipedia.org/wiki/Video_Graphics_Array). The official kernel has a buffer, and if you somehow change its value, the OS will simply crash due to allocated memory. In future versions, there will be more of these drivers, as the functionality will be expanded. The drivers directly convert bytes into text. Without them, you would see either errors, or nothing, or bytes — and there would be a lot of them. Interesting fact: in early builds of the system, there was a bug with the output driver, which caused the entire screen to be flooded with the dollar sign emoji and the letter 'i'

# Standart

Standart is the official update manager of Katela. It is responsible for maintaining Katela itself and for supporting other distributions. If you want to modify the package manager named 'standart', go to _include/standart.h_. Standart helps to find out information about this version of the OS, drivers, and other things. Standart is essentially a separate part of the kernel, but one that is responsible not for data, but for system information

# Filesystem

Files have a name, an index, and content. Files are in text format and can be changed regardless of their status. The file system is an integral part of Katela. There is a limit on creating files and their content to protect against buffer overflow. Files in Katela do not have the usual formats like in other systems. All files have specific content stored in RAM, which has a name — that name is the name of the file you created

## Swiss

Swiss is a simple, official, and built-in text editor for Katela. You can activate it with the command 'swiss', after which you will see a greeter that says 'Swiss editor (ESC to exit)'. According to that, if you press ESC on your keyboard, you will be able to return to the command line

If you try to delete the previous line, it will start deleting not from the last word, but from the end of the line. Since Katela doesn't have a cursor yet, this is not visible