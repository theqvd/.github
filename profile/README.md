English · [Español](README.es.md)

# QVD: Quality Virtual Desktop

QVD is an open source VDI (Virtual Desktop Infrastructure) solution for Linux, developed by [Qindel Group](https://www.qindel.com). It serves Linux desktops and applications from a central server to Linux, macOS and Windows clients, with a web administration tool (WAT) for operators.

## Get QVD

| | Where |
|---|---|
| **Client** (Linux, macOS, Windows) | [theqvd.com/download](https://www.theqvd.com/download/) or the [latest release](https://github.com/theqvd/qvd-client-qt/releases/latest) |
| **Client on macOS with Homebrew** | `brew install --cask theqvd/qvd/qvd-client` |
| **Server** | [Installation guide and package repositories](https://docs.theqvd.com/) |
| **Documentation** | [docs.theqvd.com](https://docs.theqvd.com/) |

## Repositories

- [qvd-client-qt](https://github.com/theqvd/qvd-client-qt): the QVD client (Qt). Packages for Ubuntu 22.04, 24.04 and 26.04, Rocky Linux / RHEL 9 and 10, macOS (Apple silicon, signed and notarized) and Windows 64 bit (signed MSI installers and portable version).
- [homebrew-qvd](https://github.com/theqvd/homebrew-qvd): Homebrew tap for the macOS client.
- [qvd-server](https://github.com/theqvd/qvd-server): source code of the QVD 4.x server (HKD, L7R, VMA, API, WAT and User Portal).
- [qvd-libqvdclient-c](https://github.com/theqvd/qvd-libqvdclient-c): C library for writing QVD clients.
- [qvd-nx-libs](https://github.com/theqvd/qvd-nx-libs): NX libraries used by the client (fork of nx-libs).
- [qvd-pulseaudio](https://github.com/theqvd/qvd-pulseaudio): PulseAudio build used by the Windows client (fork).
- [qvd-usbipd-win](https://github.com/theqvd/qvd-usbipd-win): USB/IP support used by the Windows client (fork).
- [qvd-win-sftp-server](https://github.com/theqvd/qvd-win-sftp-server): SFTP server used by the Windows client for folder sharing (fork).
- [p5-Linux-USBIP](https://github.com/theqvd/p5-Linux-USBIP): Perl module for managing Linux USB/IP connections, used by QVD.

## Supported platforms

- **Client:** Linux (Ubuntu 22.04 / 24.04 / 26.04, Rocky Linux and RHEL 9 / 10), macOS 13 or later on Apple silicon, Windows 64 bit.
- **Server:** Rocky Linux 8 / 9 / 10, RHEL 10, Ubuntu 22.04 / 24.04 / 26.04.

## License and support

The QVD client ([license](https://github.com/theqvd/qvd-client-qt/blob/main/LICENSE)) and the 4.x series of the server ([license](https://github.com/theqvd/qvd-server/blob/QVD-4.5/LICENSE)) are free software under the GNU GPL v3. Commercial support, training and custom development are provided by Qindel Group: see [theqvd.com](https://www.theqvd.com/) or [contact us](https://www.theqvd.com/contact).
