## Abstract

soc Amlogic natively manages the NEC protocol for remote control units. Through the file remote.conf, the remote control code can be associated to a Linux system event. The codes for the Linux system events are available in the [**header files of the Linux kernel**](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/input-event-codes.h#n64).

## Basic instructions

1. Connecting to CoreELEC

SSH into CoreELEC with default username and password (root/coreelec)

`ssh root@ip_address`

2. Creating remote.conf

`touch remote.conf`

3. Stopping services

`systemctl stop kodi`

`systemctl stop eventlircd`

4. Scanning for IR Codes

Press a button on the remote control, then run in SSH:

`dmesg -c`

If the remote control is compatible there should be a message:

`[ 9087.000717@0] meson-remote ff808040.meson-remote: invalid custom:0xae517f80`

>**If there is no message, the remote is most likely incompatible.**

5. Enter data into remote.conf

run `vi remote.conf` and enter the data under the corresponding headers.

6. Location

Copy remote.conf to /storage/.config

`copy remote.conf /storage/.config`

7. Reboot

`reboot now`

## Understanding the format

The key command is structured as follows:

0x | AA | BB | CCCC
-- | -- | -- | ----
0x | ae | 51 | 7f80

On soc Amlogic only sections 0x, BB and CCCC are needed for remote.conf.

0xBB is the code send by keypress.

CCCC is the factory code.

The factory code is inserted as `factory_code = 0xCCCC0001`

Mouse events are entered between `mouse_begin` and `mouse_end`

Key events are entered between `key_begin` and `key_end`

Repeat key events are entered between `repeat_key_begin` and `repeat_key_end`

## Example

In this example, the power button on remote control is pressed, then the `dmesg -c` command is executed in SSH.

Reply: [ 9087.000717@0] meson-remote ff808040.meson-remote: invalid custom:`0xae517f80`

The factory code is: `7f80`

Change factory_code to: 0x`7f80`0001

The remote control key code is: `0x51`

The KEY_POWER event from [**input-event-codes.h**](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/input-event-codes.h#n64) is: `116`

In remote.conf this would be entered between `key_begin` and `key_end` as `0x51 116`

**IMPORTANT**: ensure there is a space between the two data `0x51` `116`

Repeat till each key has been mapped.

## Sample remote.conf

For reference, a sample configuration file with the most frequently used commands prelisted, can be found [here](https://pastebin.com/wJhHaBiN)
