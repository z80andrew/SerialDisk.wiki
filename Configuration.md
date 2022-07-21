## TOS Configuration

SERDISK2.TOS will load configuration settings from SERDISK.CFG, if present.

SERDISK.CFG structure: 

\[Drive letter\]\[Disk buffer\]\[Compression flag\]

### Drive letter
Valid drive identifiers are C-P.

### Disk buffer

| Value | Maximum disk size  |
| ----- | ---------- |
| 5 |  512 MiB   |
| 4 |  256 MiB   |
| 3 |  128 MiB   |
| 2 |   64 MiB   |
| 1 |   32 MiB   |

Note that this sets the _maximum_ available disk size. It doesn't need to exactly match the size of the virtual disk you wish to use.

**!! Important !!**

When using a separate hard disk driver such as ICD or AHDI, always leave this setting as 1 and configure the disk buffer with the tools included with your drivers.

e.g. for AHDI

<a href="https://github.com/z80andrew/SerialDisk/wiki/res/image/Configuration/AHDI_config.png" target="_blank"> <img src="https://github.com/z80andrew/SerialDisk/wiki/res/image/Configuration/AHDI_config.png" alt="AHDI configuration screen" height="250"/> </a>

and for ICD

<a href="https://github.com/z80andrew/SerialDisk/wiki/res/image/Configuration/ICD_config.png" target="_blank"> <img src="https://github.com/z80andrew/SerialDisk/wiki/res/image/Configuration/ICD_config.png" alt="ICD configuration screen" height="250"/> </a>

As a guide, the sector sizes should be:

| Maximum disk size  | Sector size |
| ---------- | ---------- |
|  512 MiB   |  8192    |
|  256 MiB   |  4096    |
|  128 MiB   |  2048    |
|  64 MiB   |  1024    |
|  32 MiB   |  512    |

Please check your driver documentation for details.

### Output compression flag
Disable or enable compression when sending data.  
0: Compression disabled.  
1: Compression enabled.

### Examples:
| Config  | Description |
| --- | ------------------------------------------------------------------ |  
| M51 | Drive letter M with a maximum size of 512MiB. Compression enabled. |  
| P30 | Driver letter P with a maximum size of 128MiB. Compression disabled. |  

If no configuration file is present, the virtual disk will be mounted as drive M with a maximum size of 512MiB.

## PC Configuration

### Parameters

| Parameter | Valid values | Default | Description |
| --------- | ------------ | ------- | ----------- |
| disk-size | 32 - 512 | 32 | The size of the virtual disk in MiB. Maximum is 512MiB for TOS version 1.04+, otherwise 256MiB |
| root-directory-sectors | Any number | 8 | The number of available sectors for file and folder entries in the root directory. Larger values allow more files in the root directory |
| compression | True \| False | True | Enables or disables LZ4 compression when sending data from PC to the Atari |
| port | Any present serial port name | COM1 (Windows) <br/> /dev/ttyS0 (Linux) <br/> /dev/cu.usbserial (macOS) | The COM port used for serial communication |
| baud-rate | 0 - 19200 | 9600 | The data rate used to communicate with TOS. Higher values require hardware modifications. This must match the setting in TOS |
| data-bits | 5 - 8 | 8 | The number of data bits used for a character. This must match the setting in TOS |
| stop-bits | None \| One \| Two \| OnePointFive | One | Number of bits to be sent after each character. Used for synchronisation. This must match the setting in TOS |
| parity | None \| Odd \| Even | None | Parity used for basic error checking. This must match the setting in TOS |
| handshake | None \| XOnXOff \| RequestToSend \| RequestToSendXOnXOff | None | aka flow control. Used for managing data transmission. This must match the setting in TOS. RequestToSend = Rts/Cts in TOS |
| logging-level | All \| Debug \| Info | Info | Controls the amount of information recorded | 
| log-filename | Valid path to a new or existing file | N/A | Specifies a file to write logging data | 

### Configuration 

SerialDisk will look for its settings in the following locations in turn. 

* Command-line parameters
* Configuration file
* Application default settings

Any settings provided in a higher level will override those below it.

#### Command-line parameters  

These values have the highest precedence and will override any other specified configuration options.  

`Options:`  
`--disk-size <disk_size_in_MiB>`  
`--root-directory-sectors <sectors>`  
`--compression [True|False]`  
`--port [port_name]`  
`--baud-rate <baud_rate>`  
`--data-bits <data_bits>`  
`--stop-bits [stop_bits]`  
`--parity [parity}`  
`--handshake [handshake]`  
`--logging-level [logging_level]`  
`--log-filename [log_file_name]`  

#### Configuration file  
An optional configuration file `serialdisk.config` can be created in the same location as the executable. It is a JSON-formatted text file with the following structure:

```json
{
  "LocalDirectoryName": ".",
  "IsCompressionEnabled": true,
  "LoggingLevel": 0,

  "SerialSettings": {
    "PortName": "COM1",
    "BaudRate": 9600,
    "DataBits": 8,
    "StopBits": "One",
    "Parity": "None",
    "Handshake": "None"
  },

  "DiskSettings": {
    "DiskSizeMiB": 32,
    "RootDirectorySectors": 8
  }
}
```  
The values given in this file will override the application defaults.  
Command-line parameters will override the values in the configuration file.
