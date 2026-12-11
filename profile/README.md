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
- [theqvd](https://github.com/theqvd/theqvd): source code of the QVD 4.x server, client libraries and WAT.

## Supported platforms

- **Client:** Linux (Ubuntu 22.04 / 24.04 / 26.04, Rocky Linux and RHEL 9 / 10), macOS 13 or later on Apple silicon, Windows 64 bit.
- **Server:** Rocky Linux and RHEL 8 / 9 / 10, Ubuntu 22.04 / 24.04.

## License and support

The QVD client is free software under the [GNU GPL v3](https://github.com/theqvd/qvd-client-qt/blob/main/LICENSE). Commercial support, training and custom development are provided by Qindel Group: see [theqvd.com](https://www.theqvd.com/) or [contact us](https://www.theqvd.com/contact).
