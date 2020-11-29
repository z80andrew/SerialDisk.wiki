## Known issues  

Please see the [issue tracker](https://github.com/z80andrew/SerialDisk/issues) for a list of current issues.

* If changes are made to the PC folder contents during serial communication, these changes are not reflected on the Atari  

Changes are deliberately not synced while the Atari is communicating with the PC to avoid potential conflicts. Pressing Ctrl-R on PC will manually reimport the contents of the local disk. Pressing Esc on the Atari folder view in TOS will then refresh the current directory contents.