## Operating system support

Current releases

| OS name | Architecture | Development status | Additional notes |
| ------- | ------------ | ------------------ | ---------------- |
| Windows | x64          | Supported since v2.0          | Tested on Windows 10       |
| Linux   | x64          | Supported since v2.1       | Tested on Ubuntu 19.04 |
| Linux   | ARM64        | Supported since v2.1       | Tested on Raspberry Pi 3 Model B+ / Ubuntu 18.04.02 LTS ARM64 Server |
| Linux   | ARM32        | Supported since v2.1            | Tested on Raspberry Pi 3 Model B+ / Ubuntu 18.04.02 LTS ARMHF Server |

Future releases

| OS name | Architecture | Development status | Additional notes |
| ------- | ------------ | ------------------ | ---------------- |
| Windows | x86          | Done, not released       | I'm not releasing this for the time being to keep the number of release binaries manageable. If you need a Windows x86 build, [let me know](mailto:z80andrew@outlook.com) and I'll make it available. |
| Windows | ARM          | Planned            | Raspberry Pi 3 Model B+ / Windows 10 IoT x64|


Unsupported  

| OS name | Architecture | Development status | Additional notes |
| ------- | ------------ | ------------------ | ---------------- |
| Linux   | x86          | Blocked            | Not supported by .NET Core |
| MacOS   | Any          | Blocked            | Waiting for .NET Core to support [System.IO.Ports on MacOS](https://github.com/dotnet/corefx/pull/33963) |

## Planned features  

| Feature | Priority | Progress | Notes |
| ------- | -------- | -------- | ----- |
| Increase maximum virtual disk size beyond 32MiB | High | In progress | Investigating... |  
| Handle serial timeouts | Medium | In progress | Investigating... |  
| Graphical user interface | Low | Not started | Needs to be cross-platform |  
| Support additional languages | Low | Not started | Kanskje det ville være hyggelig for appen å snakke norsk ;) |  

