# FAQs

[What is .NET Core?](#what-is-net-core)

[What operating systems does SerialDisk support?](#what-operating-systems-does-serialdisk-support)

[I don't want to / can't install the .NET Core runtime.](#i-dont-want-to--cant-install-the-net-core-runtime)

[What is the largest disk size I can specify?](#what-is-the-largest-disk-size-i-can-specify)

[Which Atari computers does SerialDisk work with?](#which-atari-computers-does-serialdisk-work-with)

## What is .NET Core?
.NET Core is a suite of tools that allow the same .NET code to run on a variety of operating systems. It is similar to Mono.

[.NET Core on GitHub](https://github.com/dotnet/core)

## What operating systems does SerialDisk support?
SerialDisk will run on all [operating systems supported by .NET Core.](https://github.com/dotnet/core/blob/master/release-notes/3.0/3.0-supported-os.md)

However, serial port support is not yet implemented in MacOS so SerialDisk will not work on this OS. It it likely to be implemented in the future though, so if this is important to you then [let Microsoft know.](https://github.com/dotnet/core/issues)

## I don't want to / can't install the .NET Core runtime.
A "portable" version of SerialDisk is available which does not require the installtion of the .NET Core runtime library, but it is is **far** larger than the non-portable version.

## What is the largest disk size I can specify?
Currently 31MiB, but this may increase this in a future release.

## Which Atari computers does SerialDisk work with?
SerialDisk should work with any Atari computer with a serial port running TOS. I have only tested it with an Atari STe running TOS 1.06 as that's the computer I have. 