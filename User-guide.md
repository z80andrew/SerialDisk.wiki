| Contents  |
| --------- |
| [Prerequisites](#Prerequisites) |
| [Setup](#Setup) |
| [Additional setup](#additional-setup-recommended) |
| [Usage](#Usage) |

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

By default, the Atari ST will be configured to use:  
* Baud rate: 9600bps
* Data bits: 8
* Stop bits: 1
* Parity: None
* Handshake: None

This will be very slow, but is enough to check that everything has been set up correctly. To get more throughput and stability, additional configuration is needed on the Atari ST.

### PC
Extract SerialDisk to a folder.  

## Additional setup (recommended)
### XCONTROL serial port control panel
XCONTROL provides a simple way to change the configuration of the serial port on the Atari ST. Baud rate can be set as high as 19200bps on an ST or STe.

Copy **XCONTROL.ACC** (for USA) or **XCONT_UK.ACC** (for UK) and **MODEM.CPX** to the root directory of the floppy disk and restart the Atari ST.  

In the GEM Desk menu there will now be a Control Panel option. This control panel has a Modem Setup option where you can configure the serial port.

### Serial port driver HS-MODEM
From [http://members.optusnet.com.au/toxicoh/software.htm#modem]()

The original Atari ST came out in 1985 with an MFP chip, when even 14400bps modems were a dream. Naturally the modem routines in TOS were optimised for slower modems of the day.
Later models like the MegaSTe, TT, and Falcon had an SCC chip capable of up to 153600bps using the Modem 2 port.

Shareware replacement modem routine SERFX20 works to speed up downloads on original Atari ST, but is old.

The newer HS-MODEM package allows a regular ST to get up to 19200bps connections, but is tricky to set up (it's in German). You'll need a hardware upgrade to get better modem speeds.

Put DRVIN.PRG into the AUTO folder followed by the MFP.PRG (use SCC.PRG with MegaSTe, TT, or Falcon).

DRVIN.PRG has two user options. FASTINT should be "on", EXOPEN "off".

"Drag and drop" the MFP.PRG (or SCC.PRG) onto SETTER.PRG to configure the driver:

Atari World recommended setting for a standard ST (MFP.PRG):  

| Option | Value         |
|--------|---------------|
| RSVE   | N             |
| HISP   | N             |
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

## Usage
SerialDisk must be run from a command prompt / terminal. 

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

The baud rate, data bits, stop bits, parity and handshake must match the settings on the Atari ST.

Example usage:  
`SerialDisk --disk-size 24 --port COM1 --baud-rate 9600 --data-bits 8 --stop-bits One --parity None --handshake None --logging-level Info --log-filename logfile.txt c:\atari`

While SerialDisk is running, open the M drive on the Atari ST and you should be presented with the contents of your chosen PC directory.

## Parameters / configuration

SerialDisk will look for its settings in the following locations in turn. Any settings provided in a lower level will override those above it.

* Default settings stored in the application  
* Configuration file  
* Command-line parameters  

### Application settings
Application-stored settings are used as defaults and cannot be directly modified

| Parameter | Value |
| --------- | ----- |
| --disk-size | 24 |
| --port | COM1 |
| --baud-rate | 9600 |
| --data-bits | 8 |
| --stop-bits | One |
| --parity | None |
| --handshake | None |
| --logging-level | Info |

### Configuration file  
An optional configuration file name serialdisk.config can be created in the same location as the executable. It is a JSON-formatted text file with the following format:

```json
{
  "LocalDirectoryName": ".",
  "DiskSizeMiB": 12,
  "LoggingLevel": "Verbose",
  "LogFileName": "logfile.txt",

  "SerialSettings": {
    "PortName": "COM1",
    "BaudRate": 9600,
    "DataBits": 8,
    "StopBits": "One",
    "Parity": "None",
    "Handshake": "None"
  }
}
```  
The values given in this file will override the application defaults.  
Command-line parameters will override the values in the configuration file.