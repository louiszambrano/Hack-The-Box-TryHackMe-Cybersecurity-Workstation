<div align="center">



# 🚀 HackReady | Hack The Box & TryHackMe Workstation

<img src="assets/hackready-banner.svg" alt="HackReady — Hack The Box and TryHackMe workstation" width="100%">

### From Fresh Install to Hack Ready

**One Kali VM. Two training platforms. One repeatable workflow.**

![Kali](https://img.shields.io/badge/OS-Kali%20Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)
![HTB](https://img.shields.io/badge/Platform-Hack%20The%20Box-9fef00?style=flat-square&logo=hackthebox&logoColor=black)
![THM](https://img.shields.io/badge/Platform-TryHackMe-CC3030?style=flat-square&logo=tryhackme&logoColor=white)
![Bash](https://img.shields.io/badge/Automation-Bash-475569?style=flat-square&logo=gnubash&logoColor=white)
![OpenVPN](https://img.shields.io/badge/VPN-OpenVPN-EA7E20?style=flat-square&logo=openvpn&logoColor=white)

**[🏗️ Architecture](#architecture) · [🖥️ Install Kali](#deployment) · [🔄 Updates](#updates) · [📂 Workspace](#workspace) · [🔐 VPN](#vpn) · [🧪 Validation](#validation) · [📸 Evidence](#screenshots)**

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

## 📋 Prerequisites

- Windows 11 host with hardware virtualization available and Oracle VirtualBox installed.
- Kali Linux amd64 installer ISO from the [official download page](https://www.kali.org/get-kali/). Verify its SHA-256 digest against Kali's published checksum before installation.
- Internet access, adequate free disk space, and accounts on the training platforms.
- A normal Kali user with sudo privileges after installation.

<a id="deployment"></a>
## 🖥️ Phase 1 — Deploy Kali Linux

Create a new VirtualBox VM with these suggested starting settings (adjust to host capacity):

| Setting | Value |
|---|---|
| OS / distribution | Linux / Debian |
| Version | Debian (64-bit) |
| RAM | 4096 MB |
| CPU | 2 vCPUs |
| Disk | 80 GB dynamically allocated |
| Graphics | VMSVGA, 128 MB video memory |
| 3D acceleration | Disabled initially |
| Network | Adapter 1: NAT |
| Shared folders / drag and drop | Disabled initially |

1. In VirtualBox, select **New**, name the VM, attach the Kali ISO and choose Linux / Debian (64-bit). Leave unattended installation unchecked.
2. Start the VM and select **Graphical install**. Choose language, location and keyboard.
3. Set a hostname such as `kali-lab`, leave the domain name blank and create a normal user with a unique password.
4. For a new dedicated virtual disk, select guided partitioning. Verify the selected disk before confirming any destructive changes.
5. Select **Xfce** and **default recommended tools**. The top10 collection is included in default; selecting both is redundant but harmless.
6. Install GRUB to the VM's virtual disk when prompted. Remove the ISO if necessary, reboot and log in.

> NAT limits unsolicited inbound access but does not guarantee isolation from the host or LAN. Only access authorized training targets.

<a id="updates"></a>
## 🔄 Phase 2 — Update & prepare the workstation

Run all following Linux commands inside Kali, not Windows CMD.

```bash
cat /etc/os-release
uname -r
free -h
df -h /
sudo apt update
sudo apt full-upgrade
```

Review package changes before accepting; stop if APT reports errors. `apt update` refreshes indexes; `full-upgrade` resolves upgrades including dependency changes. Reboot after kernel or major system updates:

```bash
sudo reboot
```

Install the baseline tools:

```bash
sudo apt install kali-linux-default openvpn git tree
command -v nmap openvpn git tree
openvpn --version | head -n 1
```

The default metapackage may already be installed. Add specialized tools as required rather than installing every Kali package.

### 🖱️ Optional — Clipboard integration

If clipboard sharing does not work, install or reinstall Kali's guest tools:

```bash
sudo apt install --reinstall virtualbox-guest-x11
sudo reboot
```

In the running VirtualBox window choose **Devices → Shared Clipboard → Bidirectional** when required. Use `Ctrl+Shift+C` and `Ctrl+Shift+V` in the Kali terminal. Disable sharing while handling untrusted files or sensitive host clipboard content. The Extension Pack is not required for this feature.

<a id="workspace"></a>
## 📂 Phase 3 — Provision the HTB / THM workspace

Run as your normal Kali user, without sudo. The following commands work in Bash and create the directory structure without overwriting existing files:

```bash
bash <<'BASH'
set -e
mkdir -p "$HOME/Cybersecurity"/{HackTheBox/{Academy,Challenges,Machines,StartingPoint},TryHackMe/{LearningPaths,Rooms},VPN/{HTB,THM},Scripts,Wordlists,Notes,Reports,Tools}
chmod 700 "$HOME/Cybersecurity/VPN" "$HOME/Cybersecurity/VPN/HTB" "$HOME/Cybersecurity/VPN/THM"
tree -d "$HOME/Cybersecurity"
BASH
```

Expected layout:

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

### ⚡ Optional — Reusable Bash automation

The previous block is enough to provision the workspace. If you prefer a reusable script, copy the following entire block into the Kali terminal as your normal user. It creates a script inside your `Scripts` directory and then executes it. Skip this block if you already have a script with this name that you want to keep.

```bash
mkdir -p "$HOME/Cybersecurity/Scripts"
cat > "$HOME/Cybersecurity/Scripts/setup-workspace.sh" <<'BASH'
#!/usr/bin/env bash
set -euo pipefail
if [[ $EUID -eq 0 ]]; then
  echo 'Run as your normal Kali user, not root or sudo.' >&2
  exit 1
fi
root="$HOME/Cybersecurity"
mkdir -p "$root"/{HackTheBox,TryHackMe,VPN,Scripts,Wordlists,Notes,Reports,Tools}
mkdir -p "$root/HackTheBox"/{Academy,Machines,Challenges,StartingPoint}
mkdir -p "$root/TryHackMe"/{Rooms,LearningPaths}
mkdir -p "$root/VPN"/{HTB,THM}
chmod 700 "$root/VPN" "$root/VPN/HTB" "$root/VPN/THM"
printf 'Workspace ready: %s\n' "$root"
if command -v tree >/dev/null; then tree -d "$root"; else find "$root" -type d | sort; fi
BASH
bash "$HOME/Cybersecurity/Scripts/setup-workspace.sh"
```

The script refuses root execution, stops on errors, creates missing directories using `mkdir -p`, applies private VPN directory permissions, and falls back to `find` if `tree` is unavailable. Re-running the script preserves existing training files. No repository download is required.

### 🗂️ What goes where?

| Directory | Purpose |
|---|---|
| `HackTheBox/Academy` | Module notes and exercises |
| `HackTheBox/Machines` | Machine-specific work |
| `HackTheBox/Challenges` | Challenge notes |
| `HackTheBox/StartingPoint` | Introductory labs |
| `TryHackMe/Rooms` | Individual room work |
| `TryHackMe/LearningPaths` | Learning path notes |
| `VPN/HTB`, `VPN/THM` | Private VPN profiles |
| `Scripts`, `Wordlists`, `Tools` | Reusable resources |
| `Notes`, `Reports` | General study notes and reports |

### 🗂️ Organize each exercise

For example, create an exercise folder with dedicated notes and evidence:

```bash
bash <<'BASH'
mkdir -p "$HOME/Cybersecurity/HackTheBox/Machines/example-lab"/{notes,evidence,screenshots,reports}
mkdir -p "$HOME/Cybersecurity/TryHackMe/Rooms/example-room"/{notes,evidence,screenshots,reports}
BASH
```

Replace example names with your actual assigned exercises. Keep private notes, flags and restricted solutions out of public repositories.

<a id="vpn"></a>
## 🔐 Phase 4 — Connect to training networks

Download your own `.ovpn` profile from [HTB Labs](https://app.hackthebox.com/), [HTB Academy](https://academy.hackthebox.com/) or [TryHackMe Access](https://tryhackme.com/access) inside the guest. HTB Labs and Academy may require different profiles. Save them in their respective private VPN directories. The following example assumes the files were saved with the names shown; substitute actual filenames as necessary.

```bash
chmod 600 "$HOME/Cybersecurity/VPN/HTB/profile.ovpn"
chmod 600 "$HOME/Cybersecurity/VPN/THM/profile.ovpn"
```

### Hack The Box

```bash
sudo openvpn --config "$HOME/Cybersecurity/VPN/HTB/profile.ovpn"
```

Look for `Initialization Sequence Completed`. Keep the terminal running and use a second terminal for verification. Disconnect using Ctrl+C before connecting to the other platform.

### TryHackMe

```bash
sudo openvpn --config "$HOME/Cybersecurity/VPN/THM/profile.ovpn"
```

Use only one training VPN at a time to avoid overlapping routes. Do not upload VPN profiles or authentication material.

<a id="validation"></a>
## 🧪 Phase 5 — Verify the environment

```bash
ip -br addr
ip route
pgrep -a openvpn
stat -c '%a %n' "$HOME/Cybersecurity/VPN" "$HOME/Cybersecurity/VPN/HTB" "$HOME/Cybersecurity/VPN/THM"
tree -d "$HOME/Cybersecurity"
```

Check for a VPN tunnel interface (often `tun0`) and routes to the assigned training network. Use the platform's connection indicator and verify reachability only to your assigned target; a failed ping alone does not prove the VPN is broken.

| Test | Expected result |
|---|---|
| System boots | Kali desktop and normal user login |
| APT upgrade | Successful completion without errors |
| Tools | Required executables present |
| Workspace | All expected directories exist |
| VPN directories | Mode 700 |
| VPN profiles | Mode 600 |
| HTB and THM | Each VPN works independently |

Capture evidence as you perform the tests. Do not mark a test passed until its result is observed.

### 🔁 Daily training workflow

1. Update Kali periodically, reviewing package changes.
2. Connect to the relevant platform VPN.
3. Work inside the assigned exercise folder; record scope, observations, findings and lessons learned.
4. Disconnect when finished and securely back up notes.
5. Share only sanitized material permitted by the training platform.

## 🛠️ Troubleshooting & maintenance

- APT errors: inspect the exact error and official Kali repository configuration; avoid mixing Ubuntu or Debian package repositories into Kali.
- VPN failures: verify guest Internet access, correct platform profile, system time, and route table; disconnect any other training VPN first.
- Clipboard failures: verify guest tools and VirtualBox Shared Clipboard mode, then reboot the guest if necessary.
- Take a powered-off VM snapshot after a clean installation and again after successful validation. Maintain independent backups; snapshots alone are not backups.
- Store personal VPN configurations outside the Git repository. Review `git status` and staged changes before pushing; `.gitignore` does not protect files already tracked.

### 🔒 Prevent accidental disclosure on GitHub

Keep VPN profiles outside your repository. If you publish scripts or permitted notes, the following is an example `.gitignore` (not a substitute for reviewing staged files):

```gitignore
# Private VPN and credentials
*.ovpn
*.key
*.pem
*.p12
*.pfx
.env
.env.*
VPN/
credentials/
secrets/
# Virtual machine assets
*.iso
*.vdi
*.vmdk
*.vbox
*.ova
# Sensitive lab outputs
*.pcap
*.pcapng
flags.txt
```

## 💡 Skills Demonstrated

Linux administration · APT package management · Bash automation · filesystem organization · permissions · virtualization · VPN configuration planning · reproducible documentation.

## ⚠️ Scope & Limitations

This repository documents workstation setup, not exploitation of training targets. Final package upgrades and VPN connectivity have not been confirmed on the Kali guest. Never commit personal VPN profiles, credentials, flags or restricted lab solutions. Review platform publication rules before sharing any training evidence.

## 📚 Documentation & References

- [Official Kali downloads](https://www.kali.org/get-kali/) · [Kali metapackages](https://www.kali.org/docs/general-use/metapackages/)
- [Kali updating guide](https://www.kali.org/docs/general-use/updating-kali/) · [Kali VirtualBox guest setup](https://www.kali.org/docs/virtualization/install-virtualbox-guest-vm/) · [Guest Additions](https://www.kali.org/docs/virtualization/install-virtualbox-guest-additions/)
- [Hack The Box Labs](https://app.hackthebox.com/) · [HTB Academy](https://academy.hackthebox.com/) · [TryHackMe VPN access](https://tryhackme.com/access)

---

<div align="center">

**Build the environment. Master the workflow. Level up your skills. 🚀**

Created by [Louis Zambrano](https://github.com/louiszambrano)

</div>
