## Known issues  

Please see the [issue tracker](https://github.com/z80andrew/SerialDisk/issues) for a list of current issues.

* If changes are made to the PC folder contents during serial communication, these changes are not reflected on the Atari  

Changes are deliberately not synced while the Atari is communicating with the PC to avoid potential conflicts. As a workaround, make a change to the folder contents while the Atari is not communicating with the PC, and then refresh the folder view on the Atari. All of the pending changes will then be applied.  

* Sometimes the Atari ST mouse cursor gets stuck on the bee icon  

Fix is in progress, see [issue progress](https://github.com/z80andrew/SerialDisk/issues/13).