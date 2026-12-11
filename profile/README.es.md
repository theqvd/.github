[English](README.md) · Español

# QVD: Quality Virtual Desktop

QVD es una solución de VDI (infraestructura de escritorios virtuales) de código abierto para Linux, desarrollada por [Qindel Group](https://www.qindel.com). Sirve escritorios y aplicaciones Linux desde un servidor central a clientes Linux, macOS y Windows, con una herramienta de administración web (WAT) para los operadores.

## Obtener QVD

| | Dónde |
|---|---|
| **Cliente** (Linux, macOS, Windows) | [theqvd.com/download](https://www.theqvd.com/download/) o la [última release](https://github.com/theqvd/qvd-client-qt/releases/latest) |
| **Cliente en macOS con Homebrew** | `brew install --cask theqvd/qvd/qvd-client` |
| **Servidor** | [Guía de instalación y repositorios de paquetes](https://docs.theqvd.com/) |
| **Documentación** | [docs.theqvd.com](https://docs.theqvd.com/) |

## Repositorios

- [qvd-client-qt](https://github.com/theqvd/qvd-client-qt): el cliente de QVD (Qt). Paquetes para Ubuntu 22.04, 24.04 y 26.04, Rocky Linux / RHEL 9 y 10, macOS (Apple silicon, firmado y notarizado) y Windows de 64 bits (instaladores MSI firmados y versión portable).
- [homebrew-qvd](https://github.com/theqvd/homebrew-qvd): tap de Homebrew para el cliente de macOS.
- [qvd-server](https://github.com/theqvd/qvd-server): código fuente del servidor de QVD 4.x (HKD, L7R, VMA, API, WAT y Portal de usuario).
- [qvd-libqvdclient-c](https://github.com/theqvd/qvd-libqvdclient-c): biblioteca en C para escribir clientes de QVD.
- [qvd-nx-libs](https://github.com/theqvd/qvd-nx-libs): bibliotecas NX que usa el cliente (fork de nx-libs).
- [qvd-pulseaudio](https://github.com/theqvd/qvd-pulseaudio): compilación de PulseAudio que usa el cliente de Windows (fork).
- [qvd-usbipd-win](https://github.com/theqvd/qvd-usbipd-win): soporte de USB/IP que usa el cliente de Windows (fork).
- [qvd-win-sftp-server](https://github.com/theqvd/qvd-win-sftp-server): servidor SFTP que usa el cliente de Windows para compartir carpetas (fork).
- [p5-Linux-USBIP](https://github.com/theqvd/p5-Linux-USBIP): módulo Perl para gestionar conexiones y puertos USB/IP de Linux, que usa QVD.

## Plataformas compatibles

- **Cliente:** Linux (Ubuntu 22.04 / 24.04 / 26.04, Rocky Linux y RHEL 9 / 10), macOS 13 o posterior en Apple silicon, Windows de 64 bits.
- **Servidor:** Rocky Linux 8 / 9 / 10, RHEL 10, Ubuntu 22.04 / 24.04 / 26.04.

## Licencia y soporte

El cliente de QVD ([licencia](https://github.com/theqvd/qvd-client-qt/blob/main/LICENSE)) y la serie 4.x del servidor ([licencia](https://github.com/theqvd/qvd-server/blob/QVD-4.5/LICENSE)) son software libre bajo la GNU GPL v3. El soporte comercial, la formación y los desarrollos a medida los presta Qindel Group: consulta [theqvd.com](https://www.theqvd.com/) o [contacta con nosotros](https://www.theqvd.com/contact).
