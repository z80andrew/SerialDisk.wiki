| Contents  |
| --------- |
| [Prerequisites](#Prerequisites) |
| [Setup](#Setup) |
| [Additional setup](#additional-setup-recommended) |
| [Usage](#Usage) |

## Prerequisites
Software
* SerialDisk PC binaries
* SERDISK1.TOS Atari ST binary (included with SerialDisk binaries)
* [.NET Core 3.0+ runtime](https://dotnet.microsoft.com/download) (optional but recommended)

Hardware
* An Atari computer running TOS with an available serial port
* A PC running a [[supported operating system|Roadmap#operating-system-support]]
* A PC RS232 serial port. If using a USB-serial adapter I strongly suggest avoiding anything with a CH340 chipset
* A null modem RS232 cable
* A PC floppy disk drive and disk for the file transfer. This disk **must** be Double Sided Double Density (720KB when formatted in DOS) and not Double Sided High Density (1.44MiB when formatted in DOS).

## Setup
### Atari ST
Connect the PC to the Atari using the null modem cable.

Copy SERDISK1.TOS from the atari/bin folder onto a floppy disk using a PC.

In GEM desktop, click on any drive icon to highlight it, then in the Options top menu select "Install Disk Drive". Choose "M" as the drive identifier. Optionally name it "SERIAL DISK" and click "Install". 
If you save your desktop using the Options menu, you won't have to do this again next time you start your Atari ST.

Run SERDISK1.TOS from the floppy disk. It will return to the desktop when it has loaded.

By default, the Atari ST will be configured to use:  
* Baud rate: 9600bps
* Data bits: 8
* Stop bits: 1
* Parity: None
* Handshake: None

This will be very slow, but is enough to check that everything has been set up correctly. To get more throughput and stability, additional configuration is needed on the Atari ST.

### PC
Extract the SerialDisk files from the compressed download to a folder.  

## Additional setup (recommended)
### Run SerialDisk automatically when the Atari boots
It is not possible to run .TOS files automatically by placing them in the AUTO folder. To run SerialDisk when the Atari boots, do the following:  

1. Select (highlight) SERDISK1.TOS, then in the GEM menu select Options -> Install Application
2. Ensure the Application Type is set to TOS
3. Click install  

SERDISK1.TOS will now automatically run after anything in the AUTO folder.  

### XCONTROL serial port control panel
XCONTROL provides a simple way to change the configuration of the serial port on the Atari ST. **The baud rate can be set as high as 19200bps (2KBps) on an ST or STe.**

Copy **XCONTROL.ACC** (for USA) or **XCONT_UK.ACC** (for UK) and **MODEM.CPX** to the root directory of the floppy disk and restart the Atari ST.  

In the GEM Desk menu there will now be a Control Panel option. This control panel has a Modem Setup option where you can configure the serial port.

### Serial port driver HS-MODEM

Installing this driver fixes some bugs in the inbuilt serial drivers on the Atari, and makes the connection more reliable and error-free.  

From [http://members.optusnet.com.au/toxicoh/software.htm#modem]():

The original Atari ST came out in 1985 with an MFP chip, when even 14400bps modems were a dream. Naturally the modem routines in TOS were optimised for slower modems of the day.
Later models like the MegaSTe, TT, and Falcon had an SCC chip capable of up to 153600bps using the Modem 2 port.

Shareware replacement modem routine SERFX20 works to speed up downloads on original Atari ST, but is old.

The newer HS-MODEM package allows a regular ST to get up to 19200bps connections, but is tricky to set up (it's in German). You'll need a hardware upgrade to get better modem speeds.

Put DRVIN.PRG into the AUTO folder followed by the MFP.PRG (use SCC.PRG with MegaSTe, TT, or Falcon).

DRVIN.PRG has two user options. FASTINT should be "on", EXOPEN "off".

"Drag and drop" the MFP.PRG (or SCC.PRG) onto SETTER.PRG to configure the driver. If that doesn't work, copy MFP.PRG/SCC.PRG to the same directory as SETTER.PRG, then run SETTER.PRG and enter the name of the file you copied when prompted.

Atari World recommended setting for a standard ST (MFP.PRG):  

| Option | Value         |
|--------|---------------|
| RSVE   | N             |
| HISP   | N (This option may be skipped automatically) | 
| REPL   | U (six times) |
| DTR    | Y             |
| RBL    | 16384         |
| TBL    | 8192          |

Atari World recommended setting for MegaSTe and Falcon (SCC.PRG):  

| Option | Value |
| ------ | ----- |
| M2TT   | U     |
| M1EMU  | U     |
| LANBIT | N     |
| LANEXT | N     |
| LAN_S2 | U     |
| DTRM2  | Y     |
| DTRS2  | Y     |
| RBLM2  | 16384 |
| TBLM2  | 8192  |
| RBLS2  | 16    |
| TBLS2  | 16    |

Now HS-MODEM is configured. Copy DRVIN.PRG to the AUTO folder on your boot disk, then MFP.PRG/SCC.PRG to the AUTO folder. **The order in which the files are copied is very important!** Restart your Atari and the new drivers will be loaded.

## Usage

SerialDisk must be run from a command prompt / terminal.  

### Windows

Run `SerialDisk.exe --help` to view available parameters and serial ports.

Usage:  
`SerialDisk.exe [Options] [virtual_disk_path]`  

Example usage:  
`SerialDisk.exe --port COM1 c:\atari`

### Linux x64 / Linux ARM

Grant SerialDisk execute permission with `sudo chmod a+x ./SerialDisk`  

Run `./SerialDisk --help` to view available parameters and serial ports.

Grant read/write access to your serial port (your device name may differ) with `sudo chmod a+rw /dev/ttyUSB0`  

Ensure the current user has read/write permissions for the target folder.

Usage:  
`./SerialDisk [Options] [virtual_disk_path]`  

Example usage:  
`./SerialDisk --port /dev/ttyUSB0 /ubuntu/home/atari`

***


For more information see [[Configuration|Configuration]]

The baud rate, data bits, stop bits, parity and handshake must match the settings on the Atari ST.

While SerialDisk is running, open the M drive on the Atari ST and you should be presented with the contents of your chosen PC directory.  