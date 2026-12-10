<div align="center">

# 🚀 HackReady | Hack The Box & TryHackMe Workstation


<img src="assets/hackready-banner.svg" alt="HackReady — Hack The Box and TryHackMe workstation" width="100%">


### From Fresh Install to Hack Ready

**One Kali VM. Two training platforms. One repeatable workflow.**

![Status](https://img.shields.io/badge/Project-Validation%20Pending-d97706?style=flat-square)
![Kali](https://img.shields.io/badge/OS-Kali%20Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)
![HTB](https://img.shields.io/badge/Platform-Hack%20The%20Box-9fef00?style=flat-square&logo=hackthebox&logoColor=black)
![THM](https://img.shields.io/badge/Platform-TryHackMe-CC3030?style=flat-square&logo=tryhackme&logoColor=white)
![Bash](https://img.shields.io/badge/Automation-Bash-475569?style=flat-square&logo=gnubash&logoColor=white)

**[🏗️ Architecture](#architecture) · [⚡ Quick Start](#quick-start) · [📂 Workspace](#workspace) · [📸 Screenshots](#screenshots) · [🧪 Validation](#validation)**

</div>

---

**🎯 Mission:** Build a dedicated, maintainable Kali Linux workstation for authorized Hack The Box (HTB) and TryHackMe (THM) training, with repeatable system provisioning and a consistent filesystem for labs, notes and reports.

> **Why this project?** Instead of rebuilding a workflow for every room or machine, create a reusable local environment that keeps tools, learning material and private VPN profiles organized.

## 📊 Project at a glance

| Component | Design |
|---|---|
| Host / hypervisor | Windows 11 / Oracle VirtualBox |
| Guest | Kali Linux amd64 / Xfce |
| Training platforms | Hack The Box + TryHackMe |
| Connectivity | VirtualBox NAT + in-guest OpenVPN |
| Automation | Bash workspace provisioning |
| Evidence | Installer screenshots; VM validation pending |

<a id="architecture"></a>
## 🏗️ Lab Architecture

```mermaid
flowchart TD
  H[Windows 11 Host] --> V[Oracle VirtualBox]
  V --> K[Kali Linux / Xfce]
  K --> W[Cybersecurity Workspace]
  W --> A[HTB notes and labs]
  W --> B[THM notes and labs]
  K --> N[NAT / Internet]
  N --> P[OpenVPN — one platform at a time]
  P --> HTB[Hack The Box authorized labs]
  P --> THM[TryHackMe authorized labs]
```

NAT is used for connectivity, not as a guarantee of complete isolation. VPN sessions run inside Kali rather than on the Windows host.

<a id="quick-start"></a>
## ⚡ Quick Start

After installing Kali, run in the guest terminal:

```bash
sudo apt update
sudo apt full-upgrade
sudo apt install kali-linux-default openvpn git tree
```

Review package changes before accepting. Reboot if required. Clone or download this repository, enter its root, then run as your normal user:

```bash
bash scripts/setup-workspace.sh
```

See the [full setup guide](docs/SETUP_GUIDE.md) for prerequisites and detailed commands.

## 🧰 Implementation Roadmap

### 🖥️ Phase 1 — Deploy Kali Linux

Use Linux / Debian (64-bit), Xfce, the default tools and NAT networking. Suggested starting resources: 4 GB RAM, 2 vCPUs and an 80 GB dynamically allocated disk. Leave the domain blank for a standalone workstation.

### 🔄 Phase 2 — Update & Prepare

Refresh APT package indexes, perform a full upgrade and install required packages. Verify the release and kernel with `cat /etc/os-release` and `uname -r`. If clipboard integration is needed, install or reinstall `virtualbox-guest-x11`, reboot and enable Shared Clipboard in VirtualBox. Disable sharing when handling untrusted content.

### 📂 Phase 3 — Automate Workspace Provisioning

The Bash script creates the workspace using `mkdir -p`, restricts access to VPN directories using `chmod 700`, and prints the directory tree. Existing files are not overwritten. No root privileges are needed.

<a id="workspace"></a>
## 📂 One Workspace. Two Platforms.

```text
Cybersecurity/
├── HackTheBox/
│   ├── Academy/
│   ├── Challenges/
│   ├── Machines/
│   └── StartingPoint/
├── TryHackMe/
│   ├── LearningPaths/
│   └── Rooms/
├── VPN/
│   ├── HTB/
│   └── THM/
├── Scripts/
├── Wordlists/
├── Notes/
├── Reports/
└── Tools/
```

Use a separate folder for each exercise, with notes, enumeration output, screenshots and reports. See [workspace organization](WORKSPACE.md) for examples.

### 🔐 Phase 4 — Connect to HTB & THM

Download your personal VPN profile from the relevant platform, place it in the matching private folder and set file permissions to `600`. Connect to one platform at a time:

```bash
sudo openvpn --config ~/Cybersecurity/VPN/HTB/profile.ovpn
# OR, after disconnecting HTB:
sudo openvpn --config ~/Cybersecurity/VPN/THM/profile.ovpn
```

Replace `profile.ovpn` with the actual filename. HTB Academy and Labs may need separate profiles. Check the VPN interface and routes with `ip -br addr` and `ip route`; test only an assigned training target. Disconnect with Ctrl+C.

<a id="validation"></a>
## 🧪 Validation & Evidence

| Test | Expected outcome | Status |
|---|---|---|
| Installer configuration | Kali installer accessible | Observed |
| Software selection | Xfce + default tools selected | Observed |
| Bash provisioning | Directories created; VPN directories mode 700 | Tested in separate Linux environment |
| APT upgrade | Completes without errors | Pending VM evidence |
| Guest integration | Clipboard works when enabled | Pending VM evidence |
| HTB VPN | Tunnel and authorized target reachable | Pending |
| THM VPN | Tunnel and authorized target reachable | Pending |

See [validation checklist](docs/VALIDATION.md) for commands and evidence to capture.

<a id="screenshots"></a>
## 📸 Screenshots — Deployment Evidence

**01 — VM wizard:** Initial installer ISO selection. The wizard shows Ubuntu before the recommended correction to Debian (64-bit); local paths are redacted.

![Initial VirtualBox guest wizard](screenshots/01-vm-configuration.png)

**02 — Network setup:** Standalone domain field left blank at the installer prompt.

![Kali domain prompt](screenshots/02-domain-configuration.png)

**03 — Software selection:** Xfce and recommended tool collections selected.

![Kali software selection](screenshots/03-software-selection.png)

See the [annotated timeline](docs/SCREENSHOT_TIMELINE.md) for context and remaining evidence.

## 💡 Skills Demonstrated

Linux administration · APT package management · Bash automation · filesystem organization · permissions · virtualization · VPN configuration planning · reproducible documentation.

## ⚠️ Scope & Limitations

This repository documents workstation setup, not exploitation of training targets. Final package upgrades and VPN connectivity have not been confirmed on the Kali guest. Never commit personal VPN profiles, credentials, flags or restricted lab solutions. Review platform publication rules before sharing any training evidence.

## 📚 Documentation & References

- [Full setup guide](docs/SETUP_GUIDE.md) · [Workspace guide](WORKSPACE.md) · [Automation script](scripts/setup-workspace.sh)
- [Kali updating guide](https://www.kali.org/docs/general-use/updating-kali/) · [Kali VirtualBox guest setup](https://www.kali.org/docs/virtualization/install-virtualbox-guest-vm/) · [Guest Additions](https://www.kali.org/docs/virtualization/install-virtualbox-guest-additions/)
- [Hack The Box Labs](https://app.hackthebox.com/) · [HTB Academy](https://academy.hackthebox.com/) · [TryHackMe VPN access](https://tryhackme.com/access)

---

<div align="center">

**Build the environment. Master the workflow. Level up your skills. 🚀**

Created by [Louis Zambrano](https://github.com/louiszambrano)

</div>
