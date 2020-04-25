## Operating system support

Current releases

| OS name | Architecture | Development status | Additional notes |
| ------- | ------------ | ------------------ | ---------------- |
| Windows | x64          | Supported since v2.0          | Tested on Windows 10       |
| Windows | x86          | Supported since v2.2      | Tested on Windows 10 |
| Linux   | x64          | Supported since v2.1       | Tested on Ubuntu 19.04 |
| Linux   | ARM64        | Supported since v2.1       | Tested on Raspberry Pi 3 Model B+ / Ubuntu 18.04.02 LTS ARM64 Server |
| Linux   | ARM32        | Supported since v2.1            | Tested on Raspberry Pi 3 Model B+ / Ubuntu 18.04.02 LTS ARMHF Server |

Future releases

| OS name | Architecture | Development status | Additional notes |
| ------- | ------------ | ------------------ | ---------------- |
| MacOS   | x64          | Investigation      | SerialDisk builds are available, but I have no way to test as I don't have a Mac |


Unsupported  

| OS name | Architecture | Development status | Additional notes |
| ------- | ------------ | ------------------ | ---------------- |
| Linux   | x86          | Blocked            | Not supported by .NET Core |

## Planned features  

| Feature | Priority | Progress | Notes |
| ------- | -------- | -------- | ----- |
| Data compression | High | Investigation |  As the data rate is limited, even moderate compression could save large amounts of time during transfers. GZip is natively supported in .NET Core, so I am looking into 68k inflate/deflate routines |  
| MIDI port connection | Low | On hold | MIDI ports can provide increased speeds of 31250bps versus 19200bps over serial. Unable to get cross-platform raw access to MIDI ports (APIs exist but they require MIDI message format compliance)  |  
| Graphical user interface | Low | Investigation | Needs to be cross-platform |  
| Support additional languages | Low | Not started | Kanskje det ville være hyggelig for appen å snakke norsk ;) |  

