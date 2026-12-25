# CrimOS

A small hobby operating system whose apps are written in **Crim+**, my own programming language. The kernel and the Crim+ interpreter are written in C, and it boots with Limine.

![CrimOS desktop](screenshot.png)

## Features

- Desktop with windows, taskbar, start menu and right-click menus
- First-time setup, user account and lock screen
- Files app, Trash and `C:\Users\<name>\` folders on a FAT32 disk
- Studio: write Crim+ and run it beside your code
- Notes, Paint, Calculator, Music and System Monitor
- Games: Coins, Snake, Pong, Mines, Blocks and a 3D cube
- 12 wallpapers, 6 accent colors and 16 languages for menus and common messages
- Early networking: `ping`

## Run it

You need [QEMU](https://www.qemu.org/download/). Download `crimos-2.1.iso` and `crimos-fat32-disk.zip` from Releases, unzip the disk, then run this in the same folder:

```
qemu-system-x86_64 -m 256 -rtc base=localtime -boot d -cdrom crimos-2.1.iso -drive file=crimos-fat32.vhd,format=raw,if=ide,index=0 -nic user,model=e1000
```

For sound on Windows, add:

```
-audiodev dsound,id=snd -machine pcspk-audiodev=snd
```

## Build it

On Linux or WSL, with `gcc`, `git` and `xorriso` installed:

```
sh build.sh
```

This makes `crimos.iso`.

## Good to know

- CrimOS runs a **subset** of Crim+, plus some commands made just for the OS.
- It has only been tested in emulators. Don't try it on a computer with data you care about.
- The account password is not strong protection, and files on the disk are not encrypted.

## Credits

- [Limine](https://github.com/limine-bootloader/limine) bootloader
- Built-in font based on DejaVu Sans Mono
  
## Why this exists

This was an experiment: could AI easily understand and write Crim+, and use it to build something it was never meant for? Crim+ is mainly a language for making 2D and 3D games. Here it was used to make the apps for an operating system.

**What happened:** AI wrote Crim+ apps including a shell, file explorer, code editor and games. To make that possible, it also had to write a kernel in C and a new, smaller Crim+ interpreter, and add commands the original language doesn't have. Some of what it wrote was broken at first and needed testing and fixing.

The AI tools used were Claude Sonnet 5.6 and ChatGPT GPT-6, with me deciding what to build and trying it out.
