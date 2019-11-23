## TOS Configuration

SERDISK2.TOS will load configuration settings from SERDISK.CFG, if present.

SERDISK.CFG contains the character of the drive identifier to use when mounting the virtual disk. Valid drive identifiers are C-P.

If no configuration file is present, the virtual disk will be mounted as drive M.

## PC Configuration

SerialDisk will look for its settings in the following locations in turn. Any settings provided in a lower level will override those above it.

* Default settings stored in the application  
* Configuration file  
* Command-line parameters  

### Application settings
Application-stored settings are used as defaults and cannot be directly modified

| Parameter | Value |
| --------- | ----- |
| --disk-size | 32 |
| --partition-type | GEM |
| --root-directory-sectors | 8 |
| --port | COM1 |
| --baud-rate | 9600 |
| --data-bits | 8 |
| --stop-bits | One |
| --parity | None |
| --handshake | None |
| --logging-level | Info |

### Configuration file  
An optional configuration file `serialdisk.config` can be created in the same location as the executable. It is a JSON-formatted text file with the following structure:

```json
{
  "LocalDirectoryName": ".",
  "LoggingLevel": "Info",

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
    "DiskPartitionType": "GEM",
    "RootDirectorySectors": 8
  }
}
```  
The values given in this file will override the application defaults.  
Command-line parameters will override the values in the configuration file.

### Command-line parameters  

These values have the highest precedence and will override any other specified configuration options.  

`Options (default):`  
`--disk-size <disk_size_in_MiB> (32)`  
`--partition-type [GEM|BGM] (GEM)`  
`--root-directory-sectors <sectors> (8)`  
`--port [port_name] (COM1)`  
`--baud-rate <baud_rate> (9600)`  
`--data-bits <data_bits> (8)`  
`--stop-bits [None|One|Two|OnePointFive] (One)`  
`--parity [None|Odd|Even|Mark|Space] (None)`  
`--handshake [None|XOnXOff|RequestToSend|RequestToSendXOnXOff] (None)`  
`--logging-level [Verbose|Info|Warn|Error] (Info)`  
`--log-filename [log_file_name]`  