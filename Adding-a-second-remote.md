## Abstract

Amlogic devices can have two remotes controllers work in tandem. 

## Basic instructions

1. Create remotesecond.conf

   run `touch remotesecond.conf`

2. Add code

   add `factory_infcode = 1` to remotesecond.conf

3. Initialize

   run `remotecfg remotesecond.conf`

**NOTE**: some devices may require the second remote to be called during startup. To achieve this, add the following to to autostart.sh:

> #!/bin/bash

> (/usr/bin/remotecfg /storage/.config/remotesecond.conf)&

> exit

**IMPORTANT**: The second remote configuration file has to reside in the same directory as the first one.

## Sample remotesecond.conf

For reference, a sample configuration file with the most frequently used commands prelisted, can be found [here](https://pastebin.com/Ma2zyWRE)
