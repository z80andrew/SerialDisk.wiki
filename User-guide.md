# User guide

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

Run SerialDisk --h to view available parameters and the serial ports present on the PC.

The program usage is as follows:

SerialDisk.exe --port=<serial_port_name> [Options] [<virtual_disk_path>]

Options (default):
--disk-size=<disk_size_in_mb> (128)
--baud-rate=<baud_rate> (115200)
--parity=[N|O|E|M|S] (N)
--stop-bits=[N|1|1.5|2] (1)
--data-bits=<data_bits> (8)
--handshake=[None|RTS|RTS_Xon_Xoff|Xon_Xoff] (RTS)
--verbosity=[0|1|2] (0)

