[Русский](README.md) | [English](README.en.md)

# Pocket Windows

**A portable Windows 11 virtual machine with an isolated network and a built-in kill switch.**

Pocket Windows runs an isolated Windows 11 virtual machine from a single folder using a desktop launcher. All guest network traffic is routed through a dedicated network gateway with a **kill switch**: if the configured connection drops or becomes unavailable, direct internet access is blocked so guest traffic never leaks through the host connection.

## Key Features

- **Isolated virtual machine:** runs Windows 11 on QEMU and Windows Hypervisor Platform without modifying the host OS network configuration. Guest state persists in the folder between sessions.
- **Network gateway & kill switch:** routes all guest traffic through a configured server or proxy (**Hysteria2** for TCP/UDP, **SOCKS5**, **HTTP**, and **HTTPS CONNECT** for TCP over IPv4). When the connection drops, direct internet access remains blocked until the connection is restored.
- **Single launcher UI:** start, focus, and shut down the virtual machine from the main window or the system tray icon.
- **Configurable resources:** adjust allocated RAM, CPU count, and display resolution (`Ctrl+Alt+F` toggles full screen, `Ctrl+Alt+G` releases the mouse).
- **Optional host integration:** bidirectional text clipboard sharing and opt-in host folder sharing (disabled by default).

## System Requirements

| Resource | Requirement |
| --- | --- |
| OS | Windows 11 x64, .NET Framework 4.8 |
| Virtualization | Enabled in BIOS/UEFI, Windows Hypervisor Platform available |
| Free RAM | 6 GiB at default settings (4 GiB for VM, 1 GiB for gateway, 1 GiB headroom) |
| Disk space | ~18 GB for the extracted bundle + at least 2 GiB free to start |
| Network | A working server or proxy of a supported type |

## Documentation

This repository contains the launcher source code, helper scripts, tests, and documentation. OS images and prebuilt runtimes are not stored in Git.

| Document | Description |
| --- | --- |
| [docs/architecture.md](docs/architecture.md) | System architecture and component boundaries |
| [docs/packaging.md](docs/packaging.md) | Bundle preparation and packaging |
| [docs/qemu-build.md](docs/qemu-build.md) | Building QEMU |
| [docs/validation.md](docs/validation.md) | Validation results and known limitations |
| [docs/third-party.md](docs/third-party.md) | Third-party components and licenses |
