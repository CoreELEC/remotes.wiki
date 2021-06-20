## Abstract

This part of the Wiki contains everything needed to create a configuration file

* Tools to access the device and create configuration files
* Reference files
* Example configuration files

## Basic tools

* [PuTTy](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) - SSH (and Telnet) client for Windows
* [macOS](https://osxdaily.com/2017/04/28/howto-ssh-client-mac/) & [Linux](https://www.ssh.com/academy/ssh/command) - from terminal execute: `ssh root@<device_ip>` 
* [vim](https://www.vim.org/download.php) - improved version [vi](https://www.cs.colostate.edu/helpdocs/vi.html), the editor distributed with UNIX systems. `For Windows, Linux, macOS, OS/2, Amiga & more`
* [Kodi Keymap Editor](https://kodi.wiki/view/Add-on:Keymap_Editor) - GUI for configuring mappings for input devices supported by Kodi _`Kodi repository`_
* [ir_keytable](http://manpages.ubuntu.com/manpages/focal/en/man1/ir-keytable.1.html) - swiss-knife tool to handle Remote Controllers. _`Build in`_
* [irc-ctl](http://manpages.ubuntu.com/manpages/focal/en/man1/ir-ctl.1.html) - swiss-knife tool to handle raw IR and to set lirc options. _`Build in`_
* [dmesg](https://man7.org/linux/man-pages/man1/dmesg.1.html) - tool to print or control the kernel ring buffer. _`Build in`_

## References

* [rc_keymap](http://manpages.ubuntu.com/manpages/focal/en/man5/rc_keymap.5.html) - toml file describing remote control keymap
* [input-event-codes.h](https://github.com/CoreELEC/remotes/blob/main/resources/Code/input-event-codes.h) - list of Linux event codes
* [How to change the IR for Mbox](http://openlinux.amlogic.com/@api/deki/files/81/=How_to_change_the_IR_for_Mbox.pdf) - Amlogic application notes
* [Introducing 'IRMP' as "Infrared-Multiprotocol-Decoder"](https://www.mikrocontroller.net/articles/IRMP_-_english) - English translation of the German document.


## Manuals

* [Installing the Flirc GUI app](https://support.flirc.tv/hc/en-us/sections/200669829-Installing-the-Flirc-GUI-app) - Flirc Adapter Guide
* [Waking up a computer with Flirc](https://support.flirc.tv/hc/en-us/articles/200904676-Getting-flirc-to-wake-up-your-computer) - Flirc Adapter Guide

## Samples

* [remote.conf](https://github.com/CoreELEC/remotes/blob/main/resources/AmRemote/remote.conf) - sample AmRemote configuration file
* [rc_maps](https://github.com/CoreELEC/remotes/blob/main/resources/Meson_IR/rc_maps.cfg) - sample Meson_IR rc_maps.cfg
* [KEYMAP](https://github.com/CoreELEC/remotes/blob/main/resources/Meson_IR/KM_S905X) - sample Meson_IR KEYMAP (KM_S905X)
