## Abstract

Find a list of tools needed to create configuration files.

## Basic tools

* [PuTTy](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) is an SSH and Telnet client for Windows.
* [macOS](https://osxdaily.com/2017/04/28/howto-ssh-client-mac/) & [Linux](https://www.ssh.com/academy/ssh/command) users can make use of the `ssh root@ip_address` shell command.
* [vi](https://www.cs.colostate.edu/helpdocs/vi.html) is a basic command line editor that can be used for editing files from within an SSH session.
* [Kodi Keymap Editor](https://kodi.wiki/view/Add-on:Keymap_Editor) is a GUI for configuring mappings for remotes, keyboard and other inputs supported by Kodi.
* [ir_keytable](http://manpages.ubuntu.com/manpages/focal/en/man1/ir-keytable.1.html) a swiss-knife tool to handle Remote Controllers.
* [irc-ctl](http://manpages.ubuntu.com/manpages/focal/en/man1/ir-ctl.1.html) a swiss-knife tool to handle raw IR and to set lirc options.

## References

* [rc_keymap](http://manpages.ubuntu.com/manpages/focal/en/man5/rc_keymap.5.html) - toml file describing remote control keymap
* [input-event-codes.h](https://github.com/CoreELEC/remotes/blob/main/resources/Code/input-event-codes.h) - list of Linux event codes

## Samples

* [remote.conf](https://github.com/CoreELEC/remotes/blob/main/resources/AmRemote/remote.conf) - sample AmRemote configuration file
* [rc_maps](https://github.com/CoreELEC/remotes/blob/main/resources/Meson_IR/rc_maps.cfg) - sample Meson_IR rc_maps.cfg
* [KEYMAP](https://github.com/CoreELEC/remotes/blob/main/resources/Meson_IR/KM_S905X) - sample Meson_IR KEYMAP (KM_S905X)







