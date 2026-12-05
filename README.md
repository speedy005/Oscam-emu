
<div align="center">

# ⚡ OSCam-Emu | Speedy005

### Open Source CAM with Emulator

**Open Source • Multi-Architecture • Custom Builds • Automated Patch Management**

[![Patch](https://img.shields.io/github/actions/workflow/status/speedy005/Oscam-emu/create-patch.yml?branch=master&style=for-the-badge&logo=githubactions&logoColor=white&label=PATCH)](https://github.com/speedy005/Oscam-emu/actions/workflows/create-patch.yml)
[![License](https://img.shields.io/badge/License-GPL--3.0+-blue?style=for-the-badge&logo=gnu)](https://www.gnu.org/licenses/gpl-3.0.html)
[![Last Commit](https://img.shields.io/github/last-commit/speedy005/Oscam-emu?style=for-the-badge&logo=git)](https://github.com/speedy005/Oscam-emu/commits/master/)

[![Stars](https://img.shields.io/github/stars/speedy005/Oscam-emu?style=flat-square&color=gold)](https://github.com/speedy005/Oscam-emu/stargazers)
[![Forks](https://img.shields.io/github/forks/speedy005/Oscam-emu?style=flat-square&color=blue)](https://github.com/speedy005/Oscam-emu/forks)
[![Issues](https://img.shields.io/github/issues/speedy005/Oscam-emu?style=flat-square)](https://github.com/speedy005/Oscam-emu/issues)
[![Repo Size](https://img.shields.io/github/repo-size/speedy005/Oscam-emu?style=flat-square)](https://github.com/speedy005/Oscam-emu)

---

[📖 Documentation](https://git.streamboard.tv/common/oscam/-/wikis/home) •
[📦 Releases](https://github.com/speedy005/Oscam-emu/releases) •
[💬 Discussions](https://github.com/speedy005/Oscam-emu/discussions) •
[🐛 Report a Bug](https://github.com/speedy005/Oscam-emu/issues/new)

</div>

---

## 🚀 About this project

**OSCam-Emu by Speedy005** is an independently maintained
repository based on the original OSCam and OSCam-Emu projects.

This repository focuses on source code maintenance,
EMU patch integration, automated patch generation
and multi-platform compilation.

### ✨ Project highlights

- 🔄 OSCam and OSCam-Emu source integration
- 🧩 Automated EMU patch generation
- 🛡️ Git-based source integrity verification
- 📦 Multi-architecture build support
- 🔐 Optional OpenSSL integration
- 🌐 Integrated Web Interface
- ⚙️ Flexible build configuration
- 🐧 Linux and embedded system support
- 📜 Open source under the GNU GPL

---

## 🛠️ Speedy005 Project Ecosystem

| Project | Description |
| :--- | :--- |
| [⚡ OSCam-Emu](https://github.com/speedy005/Oscam-emu) | OSCam source code with EMU integration |
| [🔄 OSCam Git](https://github.com/speedy005/oscam-git) | OSCam base source repository |
| [🧩 OSCam Patch Manager New](https://github.com/speedy005/oscam_patch_manager_new) | Patch generation, management and GitHub integration |
| [🏗️ Speedy OSCam Build](https://github.com/speedy005/speedy_oscam_build) | OSCam build project and releases |

---

## 📥 Getting started

Clone the repository:

```bash
git clone https://github.com/speedy005/Oscam-emu.git
cd Oscam-emu
```

Update an existing local repository:

```bash
git pull --ff-only origin master
```

Display available build options:

```bash
make help
```

Build OSCam-Emu:

```bash
make
```

---

## 🖥️ Target architectures

OSCam-Emu can be cross-compiled for different target
architectures using compatible toolchains.

| Architecture | Typical target platforms |
| :--- | :--- |
| x86 | 32-bit Linux systems |
| x86_64 | 64-bit Linux systems |
| ARM | ARM-based embedded devices |
| AArch64 | 64-bit ARM devices |
| MIPS | MIPS-based embedded systems |
| MIPSel | Little-endian MIPS devices |
| SH4 | SuperH-based embedded systems |
| PowerPC | PowerPC-based systems |

Actual compatibility depends on the selected toolchain,
target operating system and build configuration.

---

## 🔨 Building from source

For detailed build instructions, please refer to the
official OSCam documentation:

- [Building OSCam](https://git.streamboard.tv/common/oscam/-/wikis/BuildingOscam)
- [Cross-compilation](https://git.streamboard.tv/common/oscam/-/wikis/CrossCompiling)
- [README.build](README.build)
- [README.config](README.config)

### Cross-compilation

Install a suitable toolchain for your target architecture.

Example for SH4:

```bash
make CROSS=sh4-linux-
```

Using an absolute toolchain path:

```bash
make CROSS=/opt/STM/STLinux-2.3/devkit/sh4/bin/sh4-linux-
```

---

## 📚 Optional dependencies

OSCam-Emu supports various optional external libraries
and hardware-specific integrations.

| Dependency | Build option |
| :--- | :--- |
| 🔐 OpenSSL / libcrypto | `make USE_LIBCRYPTO=1` |
| 🔌 libusb | `make USE_LIBUSB=1` |
| 💳 PCSC | `make USE_PCSC=1` |
| 📡 STAPI | `make USE_STAPI=1` |
| 📡 STAPI5 | `make USE_STAPI5=1` |
| ⚙️ CoolAPI | `make USE_COOLAPI=1` |
| 📺 AZBOX | `make USE_AZBOX=1` |

Example build with optional libraries:

```bash
make USE_LIBCRYPTO=1 USE_LIBUSB=1 USE_PCSC=1
```

The required libraries must be available for the
selected target architecture.

### STAPI / STAPI5

For STAPI support, place `liboscam_stapi.a` inside
the `stapi/` directory.

For STAPI5 support, place `liboscam_stapi5.a` inside
the `stapi/` directory.

---

## 🔄 Patch management

The Speedy005 project ecosystem provides tools for
creating and managing OSCam-Emu patches.

- OSCam base revision selection
- OSCam-Emu source selection
- Git-based patch generation
- Patch validation and application
- LF line-ending preservation
- Git object and file tree verification
- GitHub repository synchronization

[![Patch Manager](https://img.shields.io/badge/OSCam-Patch_Manager_New-0078D4?style=for-the-badge&logo=github)](https://github.com/speedy005/oscam_patch_manager_new)

---

## 📖 Documentation & Configuration

| Resource | Link |
| :--- | :--- |
| Official OSCam Wiki | [Open Wiki](https://git.streamboard.tv/common/oscam/-/wikis/home) |
| Configuration Wiki | [oscam.conf](https://wiki.streamboard.tv/wiki/OSCam/de/Config/oscam.conf) |
| Build Documentation | [Building OSCam](https://git.streamboard.tv/common/oscam/-/wikis/BuildingOscam) |
| Cross-compilation | [Toolchains & CrossCompiling](https://git.streamboard.tv/common/oscam/-/wikis/CrossCompiling) |
| Manual Pages | [Distribution/doc](Distribution/doc) |
| Version History | [Git Commit History](https://github.com/speedy005/Oscam-emu/commits/master/) |

---

## 💬 Help & Support

Found a bug or have a suggestion?

- 🐛 [Report an issue](https://github.com/speedy005/Oscam-emu/issues/new)
- 💬 [Join the discussion](https://github.com/speedy005/Oscam-emu/discussions)
- 🔍 [Browse existing issues](https://github.com/speedy005/Oscam-emu/issues)

When reporting an issue, please include:

- OSCam version and revision
- Target architecture
- Operating system
- Build configuration
- Relevant error messages or logs

Please remove passwords, keys and other sensitive
information before sharing configuration files or logs.

---

## 🤝 Credits & Upstream Projects

This project would not be possible without the
work of the original OSCam and OSCam-Emu developers.

OSCam-Emu is based on the Streamboard mp-cardserver
0.9d by dukat and has been extended by numerous
contributors over the years.

### Upstream repositories

- [Original OSCam – Streamboard](https://git.streamboard.tv/common/oscam)
- [OSCam-Emu Mirror](https://github.com/oscam-mirror/oscam-emu)

Special thanks to all developers, contributors,
testers and members of the open-source community.

---

## ⚖️ License

**OSCam-Emu: Open Source CAM with Emulator**

Copyright (C) 2009–2026 OSCam-Emu developers.

This program is free software: you can redistribute it
and/or modify it under the terms of the GNU General
Public License as published by the Free Software
Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will
be useful, but WITHOUT ANY WARRANTY; without even
the implied warranty of MERCHANTABILITY or FITNESS
FOR A PARTICULAR PURPOSE.

See the GNU General Public License for more details.

You should have received a copy of the GNU General
Public License along with this program. If not, see
https://www.gnu.org/licenses/.

Full license: [COPYING](COPYING)

Use this software only in accordance with applicable
laws and for systems and services you are authorized
to access.

---

<div align="center">

### ⚡ SPEEDY005 • OSCAM DEVELOPMENT

**Open Source. Community Driven. Built with Passion.**

[![GitHub](https://img.shields.io/badge/GitHub-speedy005-181717?style=for-the-badge&logo=github)](https://github.com/speedy005)

⭐ If you like this project, consider giving it a star!

**Made for the OSCam community.**

</div>
