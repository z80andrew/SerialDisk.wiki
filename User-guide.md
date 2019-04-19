## Prerequisites
Software
* SerialDisk PC binaries
* SerialDisk.TOS Atari ST binary
* [.NET Core 3.0+ runtime](https://dotnet.microsoft.com/download) (unless using the SerialDisk portable binaries)

Hardware
* An Atari ST compatible computer
* A PC with Linux or Windows installed
* A PC RS232 serial port. If using a USB-serial adapter I strongly suggest avoiding anything with a CH340 chipset
* A null modem RS232 cable
* A PC floppy disk drive and disk for the file transfer. This disk **must** be Double Sided Double Density (720KB when formatted in DOS) and not Double Sided High Density (1.44MiBwhen formatted in DOS).

## Setup
### Atari ST
Connect the PC to the Atari using the null modem cable.

Copy SerialDisk.TOS onto a floppy disk using a PC.

In GEM desktop, click on any drive icon to highlight it, then in the Options top menu select "Install Disk Drive". Choose "M" as the drive identifier. Optionally name it "SERIAL DISK" and click "Install". 
If you save your desktop using the Options menu, you won't have to do this again next time you start your Atari ST.

Run SerialDisk.TOS (SERIALDI.TOS) from the floppy disk. It will return to the desktop when it has loaded.

### PC
Extract SerialDisk to a folder and open a command prompt / terminal. 

Run `SerialDisk --h` to view available parameters and the serial ports present on the PC.

`SerialDisk.exe [Options] [virtual_disk_path]`

Options (example):  
`--disk-size <disk_size_in_MiB> (31)`  
`--port [port_name] (COM1)`  
`--baud-rate <baud_rate> (9600)`  
`--data-bits <data_bits> (8)`  
`--stop-bits [None|One|Two|OnePointFive] (One)`  
`--parity [None|Odd|Even|Mark|Space] (None)`  
`--handshake [None|XOnXOff|RequestToSend|RequestToSendXOnXOff] (RequestToSend)`  
`--logging-level [Verbose|Info|Warn|Error] (Verbose)`  
`--log-filename [log_file_name]`  

While SerialDisk is running, open the M drive on the Atari ST and you should be presented with the contents of your chosen PC directory.

By default, the Atari ST will be configured to use:  
* Baud rate: 9600
* Data bits: 8
* Stop bits: 1
* Parity: None
* Handshake: None

This will be very slow, but is enough to check that everything has been set up correctly. To get more throughput and stability, additional configuration is needed on the Atari ST.

## Additional setup (recommended)