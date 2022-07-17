## Known issues

Please see the [issue tracker](https://github.com/z80andrew/SerialDisk/issues) for a list of current issues.

* Crashes and instability when using SerialDisk with a hard disk driver (e.g. HD driver, ACSI autoboot driver) 

By default, SerialDisk allocates a new disk buffer to enable large virtual disks, which can interfere with hard disk drivers. If you use a hard disk driver, set the maximum disk size in SERDISK.CFG to 1 (32MiB). You will still be able to use larger virtual disks as the disk buffer is provided by the hard disk driver.

* If changes are made to the PC folder contents during serial communication, these changes are not reflected on the Atari 

Changes are deliberately not synced while the Atari is communicating with the PC to avoid potential conflicts. Pressing Ctrl-R on PC will manually reimport the contents of the local disk. Pressing Esc on the Atari folder view in TOS will then refresh the current directory contents.

## Troubleshooting

If you experience other problems with SerialDisk, try the following:

* Use the default serial settings i.e: baudrate 9600, 8 data bits, 1 stop bit, no parity.
* Disable compression and set buffer RAM to zero (32MiB maximum virtual disk size) in the [TOS configuration file](../Configuration#tos-configuration).
* Use a 32MiB virtual disk and disable compression when launching SerialDisk on PC via [launch parameters](../Configuration#pc-configuration).

If you still experience issues, then please [create a new issue ticket](https://github.com/z80andrew/SerialDisk/issues) or [contact me](../#contact) for further assistance.

