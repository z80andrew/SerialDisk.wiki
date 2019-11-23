[What is .NET Core?](#what-is-net-core)

[What operating systems does SerialDisk support?](#what-operating-systems-does-serialdisk-support)

[I don't want to / can't install the .NET Core runtime.](#i-dont-want-to--cant-install-the-net-core-runtime-can-i-still-run-serialdisk)

[What is the largest disk size I can specify?](#what-is-the-largest-disk-size-i-can-specify)

[Which Atari computers does SerialDisk work with?](#which-atari-computers-does-serialdisk-work-with)  

[How do I increase the connection speed?](#how-do-i-increase-the-connection-speed)

[What can I do if the serial connection is unreliable?](#what-can-i-do-if-the-serial-connection-is-unreliable)

## What is .NET Core?
.NET Core is a suite of tools that allow the same code to run on a variety of operating systems. It is similar to Mono.

[.NET Core on GitHub](https://github.com/dotnet/core)  

[Download .NET Core 3.0](https://dotnet.microsoft.com/download/dotnet-core/3.0)  

## What operating systems does SerialDisk support?
Visit the development [[roadmap]] to see a detailed list of [[current and planned operating system support|Roadmap#operating-system-support]].

SerialDisk will eventually run on all [operating systems supported by .NET Core.](https://github.com/dotnet/core/blob/master/release-notes/3.0/3.0-supported-os.md)

Note that serial port support is not yet implemented in .NET Core for MacOS, so SerialDisk cannot work on this OS. It is likely to be implemented in the future though, so if this is important to you then [let Microsoft know](https://github.com/dotnet/core/issues) or persist in the doomed world you have created.

## I don't want to / can't install the .NET Core runtime. Can I still run SerialDisk?
Yes! A "self-contained" version of each SerialDisk release is also available which does not require installation of the .NET Core runtime library. The drawback is that this version is much larger and cannot take advantage of any updates to the .NET Core framework.

## What is the largest disk size I can specify?
32MiB, due to the limits of TOS [[GEM partitions|The-TOS-file-system#gem]]. I hope to increase this to 512MiB in a future release.

## Which Atari computers does SerialDisk work with?
SerialDisk should work with any Atari computer with a serial port running TOS. I have tested it with a UK Atari STe running TOS 1.06. 

## How do I increase the connection speed?  
Install the [[serial port control panel|User-guide#xcontrol-serial-port-control-panel]] and [[HS-MODEM driver|User-guide#serial-port-driver-hs-modem]] as detailed in the user guide.

**An unmodified Atari ST/STe has a maximum transfer speed of 19200bps (2KBps).**

There is a [hardware modification](https://github.com/z80andrew/SerialDisk/wiki/res/files/Atari_ST_serial_port_upgrade.zip) which can increase the maximum possible serial speed on an Atari ST.  

## What can I do if the serial connection is unreliable?
You can try the following:
* Install the [[HS-MODEM driver|User-guide#serial-port-driver-hs-modem]] as detailed in the user guide.
* Reduce the baud rate.
* If HS-MODEM is installed, use RequestToSend handshaking, also known as hardware or RTS/CTS (if your cable supports it).
* Use a different serial port / USB-serial adapter.
* Try not to move the Atari's mouse during transfers. This can apparently interfere at higher serial speeds.  

Known USB-serial adapter chipset compatibility:

| Chipset | Reliability |
| ------- | ----------- |
| Prolific PL2303  | Good        |
| WCH CH340   | Poor        |