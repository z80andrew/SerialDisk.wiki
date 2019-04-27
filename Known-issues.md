## Known issues  

These are issues which are not currently scheduled to be fixed. Please see the [issue tracker](https://github.com/z80andrew/SerialDisk/issues) for a list of current issues.

* If changes are made to the PC folder contents during serial communication, these changes are not reflected on the Atari  

Changes are deliberately not synced while the Atari is communicating with the PC, as this can cause conflicts. As a workaround, make another change to the folder contents while the Atari is not communicating with the PC, and then refresh the folder view on the Atari. All of the pending changes will then be applied.  

* Sometimes the Atari ST mouse cursor gets stuck on the bee icon  

If the Atari loses its connection with the PC for any reason, SERDISK1.TOS doesn't automatically handle the problem and will get stuck. The only solution is a reset.  
I known my way around Z80 assembly, but will need to learn 68000 assembly to implement error-handling on the Atari side, so don't expect a fix any time soon (I know how to change the assigned drive letter but that's about it so far).