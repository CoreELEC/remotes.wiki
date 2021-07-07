## Scenarios:

* When trying to read IR key codes by executing the command `ir-keytable -t` error  `/sys/class/rc/: No such file or directory. No devices found` shows
* No input shows when using dmesg -u

## Troubleshooting steps:

1. **Test the IR remote with a camera.** (1)
   
    Test the IR remote with a digital camera connected to a diplay, such as for example a mobile phone, tablet, webcam or DSLR camera:<br />

    Point the remote at the camera lens, then push a remote button. If the IR transmitter LED turns on or flashes in the display when pressing a key on the remote, the hardware is functional. <br />

    **IMPORTANT**: For Bluetooth remote controls, use the green power button to test for an IR signal.

![Emitter](https://user-images.githubusercontent.com/49594656/124686686-2bbb7480-de99-11eb-8666-e247af1d60f7.png)

2. Remove all instances of Meson_IR and AmRemote configuration files on /storage and /flash partition.

   To make /flash accessible run in ssh: `mount -o remount,rw /flash`

   OR

   remove SD/Emmc and use a PC.

3. Reboot / restart / startup the device once all configuration files have been removed.

4. ssh into the device:

`ssh root@<ip_of_device>`

5. Stop kodi and eventlircd:

`systemctl stop kodi` <br />
`systemctl stop eventlircd` <br />

6. Try:

`ir-keytable -p NEC,RC-5,RC-6,JVC,SONY -t` <br />
`ir-keytable -u` (2) <br />
`ir-keytable -u -v` <br />

7. Another way is to "reset" the decoder status by removing these files:

`/flash/remote.disable` <br />
`/storage/.config/remote.disable`

8. Meson-ir also can be forced by touching (2):

`/flash/remote.force_meson_ir` <br />
`/storage/.config/remote.force_meson_ir`

  **NOTES**: 

(1) Some mobile phones can't be used because its built-in cameras have a filter that removes IR light. Use a different device. <br />
(2) `ir-keytable -u` starts the `IRMP` decoder containing most of the known IR protocols. <br />
(3) this should make the presence of (a) remote configuration file(s) irrelevant.

_If there is still no output on the console when pushing buttons on the remote, it is likely the IR transmitter is incompatible or the receiver broken_.