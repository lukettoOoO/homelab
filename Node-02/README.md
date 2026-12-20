# 💻 Node-02 (Atlas) Specifications

### Hardware Specs Overview

| Specification           | Details / Value                                                                                  |
| :---------------------- | :----------------------------------------------------------------------------------------------- |
| **Product Model**       | HP EliteDesk 800 G4 (35W)                                                                        |
| **Product Code**        | `69452104`                                                                                       |
| **Condition**           | Used / Refurbished (**Grade A-**)\*                                                              |
| **CPU Manufacturer**    | Intel                                                                                            |
| **CPU Model**           | Core i5-8500T (8th Gen)                                                                          |
| **Cores / Frequency**   | 6 Cores (Hexa-Core) @ 2.10 GHz (2.1 - 2.5 GHz)                                                   |
| **Cache Memory**        | 9 MB SmartCache                                                                                  |
| **RAM Capacity**        | 16 GB                                                                                            |
| **RAM Type**            | DDR4                                                                                             |
| **Storage Capacity**    | 256 GB                                                                                           |
| **Storage Type**        | M.2 NVMe SSD                                                                                     |
| **Graphics (GPU)**      | Integrated (Intel UHD Graphics 630)                                                              |
| **Motherboard Chipset** | Intel Q370                                                                                       |
| **Audio**               | Conexant CX20632                                                                                 |
| **Networking (LAN)**    | Intel i219LM - 10/100/1000 Mbps (Gigabit)                                                        |
| **Optical Drive**       | None                                                                                             |
| **I/O Ports**           | • 2 x DisplayPort<br>• 1 x USB Type-C<br>• 6 x USB 3.1<br>• 1 x RJ-45 (LAN)<br>• 2 x Audio jacks |
| **Operating System**    | No OS                                                                                            |

**Date: 2026-08-03**

- Had to order a Display Port to HDMI adapter since this Mini PC does not have any HDMI ports, only Display Ports
- Downloaded ISO for Proxmox and wrote it on a USB drive to boot the Mini PC from it
- Connected an Ethernet cable to the Mini PC from my router since Proxmox requires an Ethernet connection to install and does not support Wi-Fi

**Date: 2026-08-06**

### Proxmox Installation & Configuration

- Started Proxmox installation
- Installation summary:

| Option                   | Value                  |
| :----------------------- | :--------------------- |
| **Filesystem**           | ext4                   |
| **Disk(s)**              | `/dev/nvme0n1`         |
| **Country**              | Romania                |
| **Timezone**             | Europe/Bucharest       |
| **Keymap**               | en-us                  |
| **Email**                | `mihut.luca@yahoo.com` |
| **Management Interface** | nic0                   |
| **Hostname**             | proxmox                |
| **IP CIDR**              | `192.168.1.201/24`     |
| **Gateway**              | `192.168.1.1`          |
| **DNS**                  | `100.100.1.1`          |

- Successfully logged in to Proxmox VE Web UI at `https://192.168.1.201:8006/` and logged in with `root` username and password used during installation
- Removed enterprise repository subscription since it's not needed and added the no-subscription repository to perform the upgrade successfully

### Windows Server 2022 Installation

- The main purpose of this Windows Server is to run a **remote desktop environment** for me to use from my laptop and also transform it into a **retro-gaming machine** for my friends and I to use.
- I will download directly through URL in Proxmox web interface:
  - Windows Server 2022 ISO
  - VirtIO drivers (for efficient and optimised communication between hypervisor and OS)
- Setting up DNS server for downloading:

```bash
echo "nameserver 1.1.1.1" > /etc/resolv.conf
```

- Creating a new VM in the proxmox node with the following configuration:

| Tab / Section | Parameter / Option                      | Configured Value                   |
| :------------ | :-------------------------------------- | :--------------------------------- |
| **General**   | Node                                    | `proxmox`                          |
| **General**   | VM ID                                   | `100`                              |
| **General**   | Name                                    | `windows-server-2022-dionysus`     |
| **General**   | Resource Pool                           | _(Unspecified)_                    |
| **General**   | Add to HA                               | Unchecked                          |
| **OS**        | Media Source                            | `Use CD/DVD disc image file (iso)` |
| **OS**        | Storage (ISO)                           | `local`                            |
| **OS**        | ISO image                               | `win2022.iso`                      |
| **OS**        | Guest OS Type                           | `Microsoft Windows`                |
| **OS**        | Guest OS Version                        | `11/2022/2025`                     |
| **OS**        | Add additional drive for VirtIO drivers | Checked (`Yes`)                    |
| **OS**        | Storage (VirtIO ISO)                    | `local`                            |
| **OS**        | ISO image (VirtIO)                      | `virtio-win.iso`                   |
| **System**    | Graphic card                            | `Default`                          |
| **System**    | Machine                                 | `q35`                              |
| **System**    | BIOS                                    | `OVMF (UEFI)`                      |
| **System**    | Add EFI Disk                            | Checked (`Yes`)                    |
| **System**    | EFI Storage                             | `local-lvm`                        |
| **System**    | Format (EFI)                            | `Raw disk image (raw)`             |
| **System**    | Pre-Enroll keys                         | Checked (`Yes`)                    |
| **System**    | SCSI Controller                         | `VirtIO SCSI single`               |
| **System**    | Qemu Agent                              | Unchecked (`No`)                   |
| **System**    | Add TPM                                 | Checked (`Yes`)                    |
| **System**    | TPM Storage                             | `local-lvm`                        |
| **System**    | TPM Format                              | `Raw disk image (raw)`             |
| **System**    | TPM Version                             | `v2.0`                             |
| **Disks**     | Bus/Device                              | `VirtIO Block` (Index: `0`)        |
| **Disks**     | Storage                                 | `local-lvm`                        |
| **Disks**     | Disk size (GiB)                         | `70`                               |
| **Disks**     | Format                                  | `Raw disk image (raw)`             |
| **Disks**     | Cache                                   | `Write back`                       |
| **Disks**     | Discard                                 | Unchecked (`No`)                   |
| **Disks**     | IO thread                               | Checked (`Yes`)                    |
| **CPU**       | Sockets                                 | `1`                                |
| **CPU**       | Cores                                   | `2`                                |
| **CPU**       | Type                                    | `host`                             |
| **CPU**       | Total cores                             | `2`                                |
| **Memory**    | Memory (MiB)                            | `6144` (6 GB RAM)                  |
| **Network**   | Bridge                                  | `vmbr0`                            |
| **Network**   | VLAN Tag                                | `no VLAN`                          |
| **Network**   | Firewall                                | Checked (`Yes`)                    |
| **Network**   | Model                                   | `VirtIO (paravirtualized)`         |
| **Network**   | MAC address                             | `auto`                             |

- Since Proxmox uses high-performance virtualized disk controllers (VirtIO), the standard Windows Server installer does not include these drivers out of the box. By pointing to the `viostor/2k22/amd64` folder on the secondary ISO (`virtio-win.iso`), the operating system is instructed on how to communicate with the virtual hard disk created on the Mini PC's SSD.
- The Windows Server 2022 is now installed and is accessible through the proxmox web interface console.

**Date: 2026-08-07**

### Windows Server 2022 Configuration

`ipconfig` - command used to check network configuration on Windows; with `/all` option to show all network information.

- Fixed missing network adapter in Windows Server VM (`ipconfig` showed no interfaces)
- Installed the missing VirtIO network driver by right-clicking `netkvm.inf` in `D:\NetKVM\2k22\amd64\` and selecting Install
- Verified network connectivity was restored
- Setting IP address from right-clicking _This PC_, clicking _Properties_, _Ethernet settings_, _Network and Sharing Center_, _Ethernet_, _Properties_, _Internet Protocol Version 4 (TCP/IPv4)_, _Properties_ and setting the IP address, subnet mask and defualt gateway.
- The resulting network configuration can be visualised by running `ipconfig` in the command prompt:

```text
Connection-specific DNS Suffix  . :
IPv6 Address. . . . . . . . . . . : 2a02:2f08:8c0b:cf00:5981:7c5c:69a:9e5f
Link-local IPv6 Address . . . . . : fe80::5981:7c5c:69a:9e5f%6
IPv4 Address. . . . . . . . . . . : 192.168.1.210
Subnet Mask . . . . . . . . . . . : 255.255.255.0
Default Gateway . . . . . . . . . : fe80::5ea6:e6ff:fee6:3d94%6
                                    192.168.1.1
```

#### Setting up Remote Desktop

- Enabling RDP from _System Properties_ -> _Remote_ -> _Allow remote connections to this computer_ -> _Uncheck "Allow connections only from computers running Remote Desktop with Network Level Authentication"_ -> _OK_
- Downloaded Windows App from App Store on my personal Mac to test RDP connection
- Successful connection to RDP on IP `192.168.1.210`

**Date: 2026-08-18**

### Homelab Network Conflict Resolution & Automatic Boot Orchestration

- Resolved a temporary IP collision where an IoT network device intercepted `192.168.1.201` during extended downtime.
- Configured HP EliteDesk BIOS power options to `Power On` automatically after AC power loss.

**Implementing Node 01 Direct-Link Wake-on-LAN Orchestration:**

- Attached a secondary USB-to-Gigabit Ethernet adapter to the HP Mini PC, creating a dedicated direct link to Node 01's internal LAN port.
- Identified the USB interface as `enxc84d4428bc43` using `ip -br link`.
- Installed network wake utilities on Proxmox:

```bash
apt update && apt install -y etherwake wakeonlan
```

**Date 2026-08-21**

### ARP Conflict Remediation, Gateway Hard Reset and Dual-Node Recovery

- Investigated recurring connection drops to Node 02 (`192.168.1.201` Proxmox VE & `192.168.1.210` Windows Server 2022 VM).
- During outage windows, pinging `192.168.1.201` from my personal laptop resulted in abnormal round-trip latencies fluctuating between 80 ms and 170 ms:

```bash
luca@MacBook-Air---Luca [13:22:58] [~]
-> % ping 192.168.1.201
PING 192.168.1.201 (192.168.1.201): 56 data bytes
64 bytes from 192.168.1.201: icmp_seq=0 ttl=64 time=151.695 ms
64 bytes from 192.168.1.201: icmp_seq=1 ttl=64 time=80.695 ms
64 bytes from 192.168.1.201: icmp_seq=2 ttl=64 time=126.559 ms
64 bytes from 192.168.1.201: icmp_seq=3 ttl=64 time=171.863 ms
^C
--- 192.168.1.201 ping statistics ---
4 packets transmitted, 4 packets received, 0.0% packet loss
round-trip min/avg/max/stddev = 80.695/132.703/171.863/34.047 ms
```

- Inspected the local ARP table and decoded the MAC address associated with the IP collision (`30:FF:F6:8F:39:C8` registered to _HangZhou KuoHeng Technology Co., Ltd_).
- A Wi-Fi IoT module (Tuya/smart switch chip - my dad's security camera for the garden) dynamically leased `192.168.1.201` via DHCP, causing severe Layer 2 ARP poisoning and dropping inbound TCP sessions to Proxmox Web UI (`:8006`) and RDP (`:3389`). This definitely an issue when homelabbing without my own router, so I plan on buying a router along with a switch soon.

**Router Factory Reset & DHCP Subnet Segmentation:**

- Attempted to access the gateway admin interface at `192.168.1.1` (TP-Link Archer AX1500 Wi-Fi 6 Router); admin credentials failed after 8 attempts as I didn't remember the credentials.
- Executed a physical hard reset by holding the rear Reset button for 10 seconds until all status LEDs cycled.
- Re-authenticated to the factory Wi-Fi SSID from macOS, accessed 192.168.1.1, configured a new admin password, and applied static subnet boundaries:
  - LAN Gateway: `192.168.1.1 /24`
  - DHCP Dynamic Range: `192.168.1.128` - `192.168.1.199`
  - Static Allocation Zone: Reserved IP blocks `< .128` and `> .199` for infrastructure servers (`.200` for Node 01 Eos, `.201` for Node 02 Proxmox, `.210` for Windows Server VM) to prevent any future DHCP IP collisions.
- Flushed the local macOS ARP cache to drop invalid Layer 2 hardware mappings:

```bash
sudo arp -d 192.168.1.201
```

**Date: 2026-08-22**

### Setting up OpenSSH Server on Windows Server 2022 (Dionysus)

- Instead of relying solely on RDP to manage the Windows Server 2022 VM (`192.168.1.210`), I wanted lightweight CLI access over SSH directly from my MacBook Terminal.
- **Configuring OpenSSH Server via PowerShell:**
  - Installed the native OpenSSH Server capability on Windows Server, enabled the background service to start automatically on system boot, and ensured the inbound firewall rule on port 22 was active:

  ```powershell
  Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
  Start-Service sshd
  Set-Service -Name sshd -StartupType 'Automatic'
  New-NetFirewallRule -Name 'OpenSSH-Server-In-TCP' -DisplayName 'OpenSSH Server (sshd)' -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22
  ```

  - Testing Remote SSH Connection (on macOS):

  ```bash
  ssh Administrator@192.168.1.210
  ```

- Verified and accepted the ED25519 host key fingerprint (SHA256:Cy2YfDUeJO3nDP8k6Ag6YcYpo/pf41sE1U0UeoPg878), authenticated with the Administrator password, and gained an interactive remote Windows command line session directly from my MacBook terminal.

**[Date: 27-08-2026]**

### Migrating Node 02

- **See network setup here:** [setup](../Networking/README.md)

- Since this node still uses the old network settings, I can access the node through the browser Proxmox interface: _proxmox -> Network -> `vmbr0`_:
  - **IPv4:** `10.0.0.20/24`
  - **Gateway (IPv4):** `10.0.0.1`
- Applied the configuration

#### Migrating Windows Server 2022 VM to the new network

- I used the following commands in `powershell` to update the IP address and the DNS settings:

```powershell
Get-NetAdapter | New-NetIPAddress -IPAddress 10.0.0.30 -PrefixLength 24 -DefaultGateway 10.0.0.1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses ("10.0.0.1","1.1.1.1")
```

**[Date: 06-09-2026]**

- Installed Active Directory Domain Services as Server Role on Windows Server
  - Configuring Active Directory Domain Services
    - Setting up the root domain name as: `ad.home.olympus.luca.online`
    - Setting up the NetBIOS domain name as: `DIONYSUS`
  - Full resulted configuration script (PowerShell):

  ```powershell
  #
  # Windows PowerShell script for AD DS Deployment
  #

  Import-Module ADDSDeployment
  Install-ADDSForest `
  -CreateDnsDelegation:$false `
  -DatabasePath "C:\Windows\NTDS" `
  -DomainMode "WinThreshold" `
  -DomainName "ad.home.olympus-luca.online" `
  -DomainNetbiosName "DIONYSUS" `
  -ForestMode "WinThreshold" `
  -InstallDns:$true `
  -LogPath "C:\Windows\NTDS" `
  -NoRebootOnCompletion:$false `
  -SysvolPath "C:\Windows\SYSVOL" `
  -Force:$true
  ```

  - All prerequisite checks passed successfully for the installation
  - The server's previous local `Administrator` account was automatically converted into the Domain Administrator (`DIONYSUS\Administrator`)
  - Actually, the whole Windows Server PC now acts as a domain controller on this account
  - View workflow here: [AD DS & Domain Controller Setup](../Learning/Windows/Advanced%20Windows%20Administration/README.md#5-installing-ad-ds-dns--promoting-a-domain-controller)

- Installed DNS Server as Server Role on Windows Server
  - The DNS zone registered duplicate Host (A) records for both my current IP (`10.0.0.30`) and my old pre-migration IP (`192.168.1.210`) for the domain and Domain Controller.
  - **Resolution / Cleanup:**
    - Configured the network adapter's primary DNS to point to itself (`127.0.0.1`) so AD queries resolve locally, with the gateway as secondary:
      ```powershell
      Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses ("127.0.0.1", "10.0.0.1")
      ```
    - Purged the stale `192.168.1.210` A records from the zone and flushed the cache:
      ```powershell
      Get-DnsServerResourceRecord -ZoneName "ad.home.olympus-luca.online" -RRType A | Where-Object { $_.RecordData.IPv4Address -eq "192.168.1.210" } | Remove-DnsServerResourceRecord -ZoneName "ad.home.olympus-luca.online" -Force
      Get-DnsServerResourceRecord -ZoneName "_msdcs.ad.home.olympus-luca.online" -RRType A | Where-Object { $_.RecordData.IPv4Address -eq "192.168.1.210" } | Remove-DnsServerResourceRecord -ZoneName "_msdcs.ad.home.olympus-luca.online" -Force
      Clear-DnsClientCache
      ```
    - Identified that `New-NetIPAddress` had added `10.0.0.30` as a secondary IP without removing the original `192.168.1.210`, causing the Domain Controller Locator (`wmic ntdomain` / `nltest /dsgetdc`) to advertise the legacy address. Removed the ghost IP from the interface and re-registered DNS/Netlogon records:
      ```powershell
      Remove-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress "192.168.1.210" -Confirm:$false
      ipconfig /flushdns
      ipconfig /registerdns
      nltest /dsregdns
      Restart-Service DNS
      Restart-Service Netlogon
      ```

- **Troubleshooting Network Freezes (Intel `e1000e` Hardware Unit Hang & Sleep Fix):**
  - Node-02 (`10.0.0.20`) and the Windows VM (`10.0.0.30`) intermittently dropped off the network simultaneously while the hypervisor itself was still powered on.
  - Kernel logs (`journalctl -b -1 --grep="nic0|e1000e"`) revealed repeated `e1000e 0000:00:1f.6 nic0: Detected Hardware Unit Hang` events on the Intel i219LM NIC caused by TCP Segmentation Offload (TSO), TX/RX checksum offload, PCIe ASPM power saving, and Energy Efficient Ethernet (EEE).
  - **Fix Applied:**
    1. Permanently masked sleep and suspend targets in systemd:

    ```bash
    systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
    ```

    2. Added PCIe ASPM and Intel power-down disables to `/etc/default/grub`:

    ```text
    GRUB_CMDLINE_LINUX_DEFAULT="quiet pcie_aspm=off e1000e.SmartPowerDownEnable=0"
    ```

    Applied with:

    ```bash
    update-grub
    ```

    3. Expanded ring buffers to 4096 and disabled hardware offloading and EEE on `nic0`:

    ```bash
    ethtool -G nic0 rx 4096 tx 4096
    ethtool -K nic0 tso off gso off gro off tx off rx off
    ethtool --set-eee nic0 eee off
    ```

    4. Persisted the configuration across reboots in `/etc/network/interfaces`:

    ```text
    iface nic0 inet manual
            post-up /usr/sbin/ethtool -G nic0 rx 4096 tx 4096
            post-up /usr/sbin/ethtool -K nic0 tso off gso off gro off tx off rx off
            post-up /usr/sbin/ethtool --set-eee nic0 eee off
    ```

    5. Enabled automatic startup on boot for Windows VM 100:

    ```bash
    qm set 100 -onboot 1
    ```

**[Date: 07-09-2026]**

- Installing IIS Web Server role and features on Windows Server 2022
  - View workflow here: [IIS Web Server Installation & Configuration](../Learning/Windows/Advanced%20Windows%20Administration/README.md#13-internet-information-services-iis-web-server)

**[Date: 14-09-2026]**

- Installing an Ubuntu WSL distribution on Windows Server 2022
  - Enabling WSL features through PowerShell:

  ```powershell
   dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
   dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
  ```

  - Downloading and extracting Ubuntu archive from Microsoft:

  ```powershell
  New-Item -ItemType Directory -Path "C:\WSL" -Force
  Invoke-WebRequest -Uri "https://aka.ms/wslubuntu2204" -OutFile "C:\WSL\Ubuntu.zip" -UseBasicParsing
  Expand-Archive -Path "C:\WSL\Ubuntu.zip" -DestinationPath "C:\WSL\Ubuntu" -Force
  cd C:\WSL\Ubuntu
   if (Test-Path .\*x64.appx) {
     $x64pkg = (Get-ChildItem -Filter *x64.appx).Name
     Rename-Item $x64pkg "x64.zip"
     Expand-Archive -Path "x64.zip" -DestinationPath "C:\WSL\Ubuntu\dist" -Force
     cd "C:\WSL\Ubuntu\dist"
  }
  ```

  - Installing Ubuntu:

  ```powershell
  .\ubuntu.exe
  ```

  ```
  Installing, this may take a few minutes...
  Please create a default UNIX user account. The username does not need to match your Windows username.
  For more information visit: https://aka.ms/wslusers
  Enter new UNIX username: luca
  New password:
  Retype new password:
  passwd: password updated successfully
  Installation successful!
  To run a command as administrator (user "root"), use "sudo <command>".
  See "man sudo_root" for details.
  ```

  Welcome to Ubuntu 22.04.1 LTS (GNU/Linux 4.4.0-20348-Microsoft x86_64)
  - Documentation: https://help.ubuntu.com
  - Management: https://landscape.canonical.com
  - Support: https://ubuntu.com/advantage

  This message is shown once a day. To disable it please create the
  /home/luca/.hushlogin file.
  luca@windows-server-dionysus:~$

  ```
  - The benefit of WSL is that there is no VM overhead: it hares the server's CPU and RAM dynamically without reserving fixed hardware like a traditional Hyper-V / VMware virtual machine
  - I can now drag and drop files directly through Windows Explorer
  ```

- Bridging this Ubuntu instance with the other Linux instances in the homelab:
  - Installing `sshfs` on Ubuntu:
  ```bash
  sudo apt update && sudo apt install -y sshfs
  ```

**[Date: 26-10-2026]**

### Repurposing WSL: Ansible Automation Node & Active Directory Integration Lab

- **Architectural Shift & Role Definition:**
  - Evaluated the original idea of using WSL as an SSHFS filesystem hypervisor.
  - Identified performance and stability bottlenecks: SSHFS user-space FUSE translation layered over WSL's 9P filesystem bridge introduces significant I/O latency, high CPU overhead, and potential Explorer lockups during network hiccups.
  - Re-affirmed that the primary Active Directory Domain Controller (`windows-server-2022-dionysus`) must remain clean, predictable, and resilient, while native file sharing (SMB/NFS) is best handled directly by Node-01.
  - Successfully repurposed the Ubuntu WSL instance for two high-value homelab roles:
    1. **Ansible Control Node & Automation Hub:** Orchestrating Windows Server locally (via WinRM/SSH) and remote Linux nodes (`debian-eos`, `proxmox`, and `MikroTik`) over SSH.
    2. **Active Directory & Linux Integration Lab:** A zero-risk testing sandbox for Kerberos authentication (`kinit`, `klist`) and LDAP queries (`ldapsearch`) directly against the local domain controller.

- **Environment Preparation & Package Provisioning:**
  - Updated APT package repositories and installed foundational utilities:
    ```bash
    sudo apt update
    sudo apt install -y python3 python3-pip git curl dnsutils
    ```
  - Installed Ansible core automation engine:
    ```bash
    sudo apt install -y ansible
    ```

    - Verified installation with `ansible --version` (`ansible 2.10.8` running on Python `3.10.12`).
  - Installed Active Directory, Kerberos 5, and LDAP client tooling:
    ```bash
    sudo apt install -y krb5-user ldap-utils
    ```
  - Configured Kerberos realm parameters (`sudo dpkg-reconfigure krb5-config`):
    - **Default Kerberos Realm:** `AD.HOME.OLYMPUS-LUCA.ONLINE`
    - **KDC / Kerberos Server:** `10.0.0.30`
    - **Administrative Server:** `10.0.0.30`
  - Initialized dedicated workspace directories:
    ```bash
    mkdir -p ~/ansible ~/ad-lab
    ```

**[Date: 05-11-2026]**

### Thermal Overheat Recovery, Hardware Watchdog & Kernel Hardening

- **Incident Diagnosis & Post-Mortem Analysis:**
  - Node-02 (`10.0.0.20`) and Windows VM 100 (`10.0.0.30`) became completely unreachable over ICMP and SSH.
  - Physical inspection revealed the HP EliteDesk chassis was scorching hot while the internal blower fan remained at minimal idle RPM.
  - Journal analysis revealed the node had suffered a silent hard lockup on October 29 without cutting power, leaving hardware components energized and baking inside the 1L chassis for 7 days.
  - Historical boot analysis (`last -x`) uncovered a chronic cycle of thermal-trip crashes every 1–4 hours, after which the BIOS auto-restarted the node (`After Power Loss: Power On`).

- **Fail-Safe Hardening Applied on Proxmox VE:**
  - **Intel Chipset Hardware Watchdog (`iTCO_wdt`):**
    - Enabled the native Intel PCH hardware watchdog module to prevent prolonged unmonitored system lockups:
      ```bash
      echo "iTCO_wdt" >> /etc/modules
      modprobe iTCO_wdt
      ```
    - *Effect:* If the kernel or CPU ever freezes for more than 30 seconds, the hardware watchdog automatically forces a hard reboot. The node will never remain stuck in a frozen state.

  - **Automated Kernel Panic Recovery:**
    - Configured kernel sysctl parameters to automatically reboot 10 seconds after a panic or oops instead of hanging indefinitely:
      ```bash
      cat > /etc/sysctl.d/99-watchdog-panic.conf << 'EOF'
      kernel.panic = 10
      kernel.panic_on_oops = 1
      EOF
      sysctl -p /etc/sysctl.d/99-watchdog-panic.conf
      ```

  - **Cron & Mail Queue Cleanup:**
    - Removed a stale cronjob in `/etc/crontab` that was invoking `etherwake` every 5 minutes against a missing USB Ethernet adapter (`enxc84d4428bc43`).
    - Flushed the stuck Postfix mail delivery queue (`postsuper -d ALL`).

  - **Thermal Prevention Action Items:**
    - Verified that `Increase Idle Fan Speed(%)` in BIOS is currently set to `0%`. Scheduled increasing it to `20%–25%` via HP Computer Setup (F10) to maintain continuous airflow across the copper heatsink.

**[Date: 08-11-2026]**

### Proxmox Node Hostname Migration (`proxmox` → `atlas`) & HP System BIOS / Super I/O Firmware Upgrade

- **Standalone PVE Node Hostname Migration (`proxmox` → `atlas`):**
  - Created a pre-migration backup of `/etc/pve`, `/etc/hosts`, `/etc/hostname`, and `/etc/postfix/main.cf` under `/root/pve-rename-backup/` and gracefully shut down `VM 100` (`qm shutdown 100`).
  - Updated `/etc/hosts` to map `10.0.0.20` to `atlas.home.olympus-luca.online atlas`, applied `hostnamectl set-hostname atlas`, updated `/etc/mailname` and `/etc/postfix/main.cf`, and copied RRD telemetry caches (`/var/lib/rrdcached/db/pve2-{node,storage}/`) to `atlas`.
  - Rebooted Node-02 to initialize `/etc/pve/nodes/atlas/` inside `pmxcfs`, moved `/etc/pve/nodes/proxmox/qemu-server/100.conf` to `/etc/pve/nodes/atlas/qemu-server/100.conf` (updating `/etc/pve/.vmlist`), updated SSH key comments in `/etc/pve/priv/authorized_keys`, regenerated node TLS certificates (`pvecm updatecerts --force`), restarted `pvedaemon`/`pveproxy`/`pvestatd`, and removed the legacy `/etc/pve/nodes/proxmox` directory.

- **HP EliteDesk 800 G4 System BIOS & Super I/O Firmware Upgrade (`Q21 v02.14.01` → `v02.31.00`):**
  - Audited current firmware state via `hp-bioscfg` (`/sys/class/firmware-attributes/hp-bioscfg/attributes/`): confirmed the node was running outdated 2020 firmware (**`Q21 Ver. 02.14.01`**, `10/16/2020`) and **Super I/O `7.9.51`**, with `dmesg` reporting legacy ACPI/WMI table errors (`hp-wmi: Failed to apply initial fan settings: -22` and `hp_bioscfg: Returned error 0x4, "Invalid command type"`).
  - Verified Intel CPU microcode package is active and current (`intel-microcode 3.20251111.1~deb13u1`).
  - Downloaded the official HP Q21 Firmware Pack SoftPaq (`sp161583.exe`, `MD5: 710f9c82e77feace82b678edbe7abac4`), extracted `Q21_023100.bin` and `Q21_023100.inf` via `7z`, and staged the firmware directly onto the internal NVMe EFI System Partition (`/boot/efi/Hewlett-Packard/BIOS/New/`, `/boot/efi/EFI/HP/BIOS/New/`, and `/boot/efi/EFI/HP/DEVFW/firmware.bin`).
  - Applied the update via HP Computer Setup (`F10` → *Update System BIOS* → *Update System and Supported Device Firmware Using Local Media*), upgrading:
    - **System BIOS Version:** `Q21 Ver. 02.14.01 (10/16/2020)` $\rightarrow$ **`Q21 Ver. 02.31.00 (07/08/2025)`**
    - **Super I/O (SIO) Firmware Version:** `7.9.51` $\rightarrow$ **`7.9.55`** (hardware thermal and fan curve controller)
  - Verified `VM 100` (`windows-server-2022-dionysus`) booted cleanly (`status: running`) and purged temporary firmware staging files from `/boot/efi` (`1%` usage, `1013M` free).

**[Date: 17-11-2026]**

### Headless `i915` Display C-State / CPU C-State Crash Fix, `iTCO_wdt` Watchdog Binding & Wake-on-LAN Persistence

- **Root-Cause Analysis (Recurring 1–4h Resets & Headless Idle Lockups):**
  - Following another unlogged idle lockup (`Nov 15 11:17`), `sensors` telemetry confirmed the CPU (`44–46°C`), PCH (`41°C`), and NVMe (`43.9°C`) run completely cool under normal load—ruling out active thermal overheating during operation.
  - Instead, `last -x` and `journalctl -u watchdog-mux` revealed 5–10 daily unlogged resets caused by a well-known **HP EliteDesk 800 G4 Mini (`i5-8500T` Coffee Lake)** headless bug: when running without a monitor connected to DisplayPort, the `i915` GPU driver attempts to enter Display C-States (`DC5`/`DC6`) while the CPU enters deep package C-states, hanging or hard-resetting the system bus (and occasionally locking the CPU at full voltage for days, which previously caused the chassis to heat up while frozen).
  - Additionally, `journalctl -u watchdog-mux` revealed that Proxmox's `watchdog-mux.service` was defaulting to `Software Watchdog` (`softdog`) on `/dev/watchdog0`, leaving `iTCO_wdt` unarmed on `/dev/watchdog1`.

- **Permanent Remediation Applied on `atlas` (`10.0.0.20`):**
  1. **Disabled `i915` Display C-States & Deep CPU C-States in GRUB (`/etc/default/grub`):**
     ```text
     GRUB_CMDLINE_LINUX_DEFAULT="quiet pcie_aspm=off e1000e.SmartPowerDownEnable=0 i915.enable_dc=0 intel_idle.max_cstate=1"
     ```
     Applied via `update-grub` and verified in `/proc/cmdline`.
  2. **Bound Proxmox `watchdog-mux` to Intel Hardware Watchdog (`iTCO_wdt`):**
     ```bash
     echo "WATCHDOG_MODULE=iTCO_wdt" > /etc/default/pve-ha-manager
     echo "blacklist softdog" > /etc/modprobe.d/blacklist-softdog.conf
     ```
     Verified after reboot via `journalctl -u watchdog-mux` (`Loading watchdog module 'iTCO_wdt'` / `Watchdog driver 'iTCO_wdt', version 6` on `/dev/watchdog0`).
  3. **Remote Wake-on-LAN Recovery & Persistence (`nic0`):**
     - Woke `atlas` (`c4:65:16:b5:10:b8`) remotely from `Node-01` (`10.0.0.10`) using an interface-bound UDP Magic Packet (`10.0.0.255:7/9`).
     - Persisted `post-up /usr/sbin/ethtool -s nic0 wol g` inside `/etc/network/interfaces` and confirmed `Wake-on: g` across reboots.

### VM 101 (`arch-desktop-athena`) — Arch Linux & KDE Plasma 6 Remote Desktop Deployment

- **Purpose:** Provision a lightweight, aesthetic remote Linux workstation on `atlas` accessible from macOS (both on the local LAN and remotely via Node-01's Tailscale Subnet Router) over native RDP (`Windows App`) and OpenSSH.
- Downloaded the latest official Arch Linux ISO (`archlinux-x86_64.iso`) directly into `local (atlas)` from `https://geo.mirror.pkgbuild.com/iso/latest/archlinux-x86_64.iso`.
- **Proxmox VM Configuration (`VM 101`):**

| Tab / Section | Parameter / Option | Configured Value                                          |
| :------------ | :----------------- | :-------------------------------------------------------- |
| **General**   | Node               | `atlas`                                                   |
| **General**   | VM ID              | `101`                                                     |
| **General**   | Name               | `arch-desktop-athena`                                     |
| **General**   | Start at boot      | Checked (`onboot: 1`)                                     |
| **OS**        | ISO Image          | `local:iso/archlinux-x86_64.iso` (unmounted post-install) |
| **OS**        | Guest OS Type      | `Linux` (`6.x - 2.6 Kernel`, `l26`)                       |
| **System**    | Graphic card       | `VirtIO-GPU` (`128 MiB` VRAM, upgraded from `Default`)    |
| **System**    | Machine            | `q35`                                                     |
| **System**    | BIOS               | `OVMF (UEFI)`                                             |
| **System**    | EFI Disk           | `local-lvm` (`4 MiB`), **Pre-Enroll keys: Unchecked**     |
| **System**    | SCSI Controller    | `VirtIO SCSI single`                                      |
| **System**    | Qemu Guest Agent   | Checked (`agent: 1`)                                      |
| **Disks**     | Bus/Device         | `VirtIO Block` (`virtio0`, `iothread=on`)                 |
| **Disks**     | Storage / Size     | `local-lvm` / `32 GiB`                                    |
| **CPU**       | Sockets / Cores    | `1` socket / `4` cores, Type: `host`                      |
| **Memory**    | Memory (MiB)       | `8192` (8 GB RAM)                                         |
| **Network**   | Bridge / Model     | `vmbr0` / `VirtIO (paravirtualized)`, Firewall enabled    |
| **Network**   | MAC Address        | `BC:24:11:70:11:CB`                                       |

- **Arch Linux Installation (`archinstall` & Post-Install Chroot):**
  - Configured via `archinstall` with Romania mirrors, default `ext4` layout on `/dev/vda`, `systemd-boot` (UKI enabled), `zram` swap (`zstd`), hostname `arch-athena`, timezone `Europe/Bucharest`, sudo user `luca`, **KDE Plasma** desktop profile (`All open-source` graphics, `sddm` greeter), `NetworkManager`, and `PipeWire`.
  - Installed essential base utilities and enabled background daemons inside the installation `chroot`:
    ```bash
    pacman -S --noconfirm qemu-guest-agent openssh git base-devel nano firefox
    systemctl enable sshd qemu-guest-agent
    ```
  - Powered off the VM, detached the installation ISO (`ide2: none,media=cdrom`), and booted directly into **KDE Plasma 6 (Wayland)** (`Plasma 6.8.3`).

- **Static Networking & Split DNS Integration:**
  - Configured static IPv4 in NetworkManager (`Wired connection 1`): `10.0.0.40/24`, Gateway `10.0.0.1`, DNS `10.0.0.1, 1.1.1.1`.
  - Added static A record `athena.home.olympus-luca.online` $\rightarrow$ `10.0.0.40` on MikroTik (`10.0.0.1`), making SSH (`:22`) and RDP (`:3389`) reachable both locally and over Tailscale without installing a dedicated Tailscale client in the VM.

- **Native Wayland Remote Desktop (`KRDP`) & Unattended Reboot Fix:**
  - Installed KDE's native Wayland RDP server (`sudo pacman -S --needed krdp`), enabled `app-org.kde.krdpserver.service` (`Autostart on login`, port `3389`), and authorized system user `luca` via *System Settings -> Security & Privacy -> Remote Desktop*.
  - **Troubleshooting (`Error 0x204` After Cold Reboot):**
    - Initial reboot testing caused macOS *Windows App* connections to fail with `0x204` despite `app-org.kde.krdpserver.service` being enabled.
    - Diagnostics over SSH (`systemctl --user status app-org.kde.krdpserver.service` and `plasma-workspace.target`) revealed `plasma-workspace.target` was `inactive (dead)` because SDDM auto-login had not been written to `/etc/sddm.conf.d/`, leaving the VM idle at the SDDM login screen (since `krdpserver` is `WantedBy=plasma-workspace.target`).
    - **Resolution:** Explicitly configured SDDM auto-login into the Plasma Wayland session:
      ```bash
      SESSION=$(basename $(ls /usr/share/wayland-sessions/*.desktop | head -n 1))
      sudo mkdir -p /etc/sddm.conf.d
      printf "[Autologin]\nUser=luca\nSession=%s\n" "$SESSION" | sudo tee /etc/sddm.conf.d/autologin.conf
      sudo systemctl restart sddm
      ```
    - Confirmed `app-org.kde.krdpserver.service` enters `active (running)` automatically after boot (`*:3389`) and verified unattended reconnection from macOS *Windows App* (`athena.home.olympus-luca.online`).
    - Disabled automatic sleep/suspend (*Power Management*) and automatic screen locking (*Screen Locking*) to prevent headless session interruption; remote access remains authenticated via KRDP credentials and private LAN/Tailscale boundaries.

- **Workstation Environment, Auto-Tiling & RDP Performance Tuning:**
  - Provisioned desktop/CLI tooling (`konsole`, `kitty`, `dolphin`, `ark`, `spectacle`, `ttf-jetbrains-mono-nerd`, `fastfetch`, `starship`, `btop`, `eza`, `bat`, `papirus-icon-theme`) and `yay` (`yay-bin` from AUR).
  - Configured **Catppuccin Mocha** color scheme (`Breeze Dark` + `Papirus-Dark` icons), opaque top floating panel (`34px`), Catppuccin Mocha `kitty.conf` (`background_opacity 1.0`), `starship` prompt, `eza` aliases, and **Krohnkite** KWin script (via KDE Store) for Hyprland-style automatic window tiling with gaps.
  - **RDP Smoothness Optimization:** Upgraded Proxmox virtual display from `Default` (Standard VGA, 16 MiB) to **`VirtIO-GPU` (`128 MiB` VRAM)**, disabled the KWin `Blur` effect, and set KDE *Animations* to **`Instant`**, eliminating software-compositing choppiness over H.264 RDP streaming.

**[Date: 27-11-2026]**

### VM 100 (`windows-server-2022-dionysus`) — Role Audit, WSUS Decommissioning, RDP Audio, AD Restructuring & Encrypted SMB3 Share

- **Service Health Audit & WSUS Decommissioning:**
  - Triaged Server Manager service alerts across AD DS and Local Server: restarted stopped AD **Intersite Messaging (`IsmServ`)** service and changed non-critical **Google Updater** services from `Automatic` to `Manual` startup.
  - Audited idle memory consumption (~44% of 6 GB RAM) and identified **WSUS** (`SQL Server Windows NT` / WID at ~161 MB, `IIS Worker Process` at ~139 MB, and `WSUS` service at ~35 MB) consuming significant overhead with no other Windows clients to patch on a 70 GB disk.
  - Removed the **Windows Server Update Services (WSUS)** role and **Windows Internal Database (WID)** feature via Server Manager and rebooted cleanly.
  - Cleaned up leftover WSUS artifacts in **IIS Manager** by removing the `WSUS Administration` site and `WsusPool` application pool, leaving the `WEB` site clean for future personal website backup / GitLab CI/CD deployment.

- **RDP Audio Redirection Enablement:**
  - Enabled the **Windows Audio (`Audiosrv`)** service (`Startup type: Automatic`) via `services.msc`.
  - Enabled **Allow audio and video playback redirection** in Local Group Policy (`gpedit.msc` → *Computer Configuration → Administrative Templates → Windows Components → Remote Desktop Services → Remote Desktop Session Host → Device and Resource Redirection*), applied via `gpupdate /force`.
  - Verified `fDisableAudio = 0` under `HKLM\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp` and confirmed **Remote Audio** playback over macOS *Windows App* RDP.

- **DNS Configuration (`0.0.10.in-addr.arpa`):**
  - Verified DNS Forwarders are properly ordered (`10.0.0.1` MikroTik gateway primary, `1.1.1.1` fallback).
  - Created an AD-integrated IPv4 **Reverse Lookup Zone** (`0.0.10.in-addr.arpa`) with secure dynamic updates enabled for `10.0.0.0/24` PTR resolution.

- **Active Directory OU Restructuring (`Olympus`):**
  - Removed legacy tutorial OUs (`Seinfeld` and sub-OUs) after unchecking *Protect object from accidental deletion* via **View → Advanced Features** in ADUC.
  - Built a production-style `Olympus` OU hierarchy under `ad.home.olympus-luca.online`:
    - `Olympus/Users` — migrated primary user account `Luca` into this OU.
    - `Olympus/Groups` — created Global Security Groups `Olympus-Admins` and `Olympus-SMB-Users` (with `Luca` added as member).
    - `Olympus/ServiceAccounts` — provisioned dedicated read-only service account `svc-ldap` (*User cannot change password* + *Password never expires*) for upcoming Proxmox/GitLab/Nextcloud LDAP integration.

- **File & Storage Services — Encrypted SMB3 Share:**
  - Provisioned a new SMB Share (`\\10.0.0.30\Olympus` mapped to `C:\Shares\Olympus`) via Server Manager (*SMB Share - Quick*).
  - Enabled **Access-Based Enumeration** and **Encrypt data access** (enforcing SMB3 transport encryption), and assigned `Modify` NTFS permissions to `Olympus-SMB-Users`.
  - Verified end-to-end Active Directory authentication by mounting `smb://10.0.0.30/Olympus` from macOS Finder (`DIONYSUS\luca`).

**[Date: 11-12-2026]**

### VM 100 (`windows-server-2022-dionysus`) — DHCP Server Migration & Automatic Dynamic DNS (DDNS)

- **Role Installation & Active Directory Authorization:**
  - Installed the **DHCP Server** role and management tools on `Dionysus` (`10.0.0.30`) via Server Manager (*Add Roles and Features*).
  - Completed post-deployment configuration via Server Manager to create the `DHCP Administrators` / `DHCP Users` security groups and authorize `windows-server-dionysus.ad.home.olympus-luca.online` (`10.0.0.30`) inside Active Directory (`DIONYSUS`).

- **Dedicated DDNS Service Account (`svc-dhcp-ddns`):**
  - Provisioned a dedicated low-privilege service account `svc-dhcp-ddns` under `Olympus/ServiceAccounts` in ADUC (*User cannot change password* + *Password never expires*) so the DHCP service does not execute Dynamic DNS updates under the Domain Controller's computer account.
  - Bound `DIONYSUS\svc-dhcp-ddns` in **DHCP Manager** (*IPv4 → Properties → Advanced → Credentials*).

- **Scope & DDNS Policy Configuration (`Olympus-LAN`):**
  - Created IPv4 Scope **`Olympus-LAN`** (`10.0.0.100` – `10.0.0.200`, `/24`, Lease Duration: `12h`), keeping `10.0.0.1` – `10.0.0.99` strictly reserved for static infrastructure nodes (`MikroTik`, `TL-SG108E`, `Eos`, `Atlas`, `Dionysus`, `Athena`).
  - Configured Scope Options:
    - **Option 003 (Router):** `10.0.0.1` (MikroTik Gateway)
    - **Option 006 (DNS Servers):** `10.0.0.30` (Primary — `Dionysus` AD DNS), `10.0.0.1` (Secondary — MikroTik fallback)
    - **Option 015 (DNS Domain Name):** `ad.home.olympus-luca.online`
  - Configured **Scope Properties → DNS** for full forward (`A`) and reverse (`PTR`) registration across both Windows and non-Windows clients (macOS/Linux):
    - *Enable DNS dynamic updates* → **Always dynamically update DNS records**
    - *Discard A and PTR records when lease is deleted*
    - *Dynamically update DNS records for DHCP clients that do not request updates*

- **Cutover & End-to-End Verification:**
  - Disabled `dhcp-olympus` on MikroTik RouterOS (`10.0.0.1`) — retained disabled as an emergency fallback — and activated the `Olympus-LAN` scope on `Dionysus` (`10.0.0.30`).
  - Renewed the wired Ethernet lease on the management MacBook (`Air---Luca`), confirming DHCP assignment (`10.0.0.100/24`, Router `10.0.0.1`, DNS `10.0.0.30, 10.0.0.1`, Search Domain `ad.home.olympus-luca.online`).
  - Verified live lease visibility in **DHCP Manager → Address Leases**, automatic Forward `A` record creation in `ad.home.olympus-luca.online`, automatic Reverse `PTR` record creation in `0.0.10.in-addr.arpa`, and seamless upstream DNS forwarding to MikroTik:
    ```bash
    nslookup 10.0.0.100
    # 100.0.0.10.in-addr.arpa name = Air---Luca.ad.home.olympus-luca.online.

    nslookup gitlab.home.olympus-luca.online
    # Name: gitlab.home.olympus-luca.online -> Address: 10.0.0.10
    ```

**[Date: 12-12-2026]**

### Active Directory & Kerberos Full Infrastructure Integration (WSL, Proxmox VE `Atlas` & Arch Linux `Athena`)

- **Ubuntu 22.04 WSL (`Dionysus`) — Production Kerberos & LDAP Configuration:**
  - Replaced the default MIT/CSAIL `/etc/krb5.conf` template with a clean Olympus configuration targeting `AD.HOME.OLYMPUS-LUCA.ONLINE` (`kdc = windows-server-dionysus.ad.home.olympus-luca.online`, `dns_lookup_kdc = true`, `forwardable = true`, `[domain_realm]` mappings for `.ad.home.olympus-luca.online`).
  - Verified Kerberos TGT issuance and cache inspection (`kinit Luca@AD.HOME.OLYMPUS-LUCA.ONLINE` / `klist` → `krbtgt/AD.HOME.OLYMPUS-LUCA.ONLINE`, 10h AD policy lifetime, 7d renewable).
  - Validated read-only LDAP bind and subtree enumeration via `svc-ldap` (`ldapwhoami` → `u:DIONYSUS\svc-ldap`; `ldapsearch -b "OU=Olympus,DC=ad,DC=home,DC=olympus-luca,DC=online"` → 9 entries across `Users`, `Groups`, and `ServiceAccounts`).
  - Set the `mail` attribute (`E-mail`) on `CN=Luca,OU=Users,OU=Olympus,...` in ADUC for downstream GitLab LDAP compatibility.

- **Proxmox VE (`Atlas` — `10.0.0.20`) — Active Directory Realm & RBAC:**
  - Added an **Active Directory Server** authentication realm **`olympus-ad`** (`ad.home.olympus-luca.online`, server `10.0.0.30:389`) via *Datacenter → Permissions → Realms*, keeping `Linux PAM` (`root@pam`) as default break-glass.
  - Configured **Sync Options** using `CN=svc-ldap,OU=ServiceAccounts,OU=Olympus,DC=ad,DC=home,DC=olympus-luca,DC=online` with scoped LDAP filters:
    - **User Filter:** `(memberOf=CN=Olympus-Admins,OU=Groups,OU=Olympus,DC=ad,DC=home,DC=olympus-luca,DC=online)`
    - **Group Filter:** `(cn=Olympus-Admins)`
    - **Scope:** `Users and Groups`
  - Verified dry-run preview and executed live sync (`Luca@olympus-ad` + `Olympus-Admins-olympus-ad`), granted `/` **Administrator** permissions to group `Olympus-Admins-olympus-ad`, and confirmed Web UI login as `Luca@olympus-ad`.

- **VM 101 (`arch-desktop-athena` — `10.0.0.40`) — Arch Linux AD Domain Join (`winbind`) & Kerberos SSH:**
  - Added static `A` + `PTR` DNS records for `arch-athena.ad.home.olympus-luca.online` (`10.0.0.40`) in Windows DNS Manager and updated NetworkManager (`Wired connection 1`) DNS to `10.0.0.30, 10.0.0.1` with search domain `ad.home.olympus-luca.online`.
  - Installed `samba` alongside `krb5`, configured `/etc/krb5.conf` (`auth_to_local = RULE:[1:DIONYSUS+$1]`) and `/etc/samba/smb.conf` (`security = ADS`, `kerberos method = secrets and keytab`, `winbind separator = +`, RID idmap `10000–999999`), and joined the domain (`sudo net ads join -U Administrator` → `Joined 'ARCH-ATHENA' to dns domain 'ad.home.olympus-luca.online'`).
  - Enabled `winbind.service`, wired `winbind` into `/etc/nsswitch.conf`, `/etc/pam.d/sshd` (`pam_winbind.so` + `pam_mkhomedir.so`), `/etc/sudoers.d/ad-olympus-admins` (`%DIONYSUS+olympus-admins`), and enabled `GSSAPIAuthentication` in `/etc/ssh/sshd_config.d/99-kerberos.conf`.
  - Confirmed AD identity and group resolution (`id 'DIONYSUS+luca'` → `olympus-admins`, `olympus-smb-users`) and verified passwordless Kerberos SSH SSO from Ubuntu WSL (`Dionysus`) directly into `arch-athena.ad.home.olympus-luca.online` as `DIONYSUS+luca`.
  - See `Node-01` (`Eos`), GitLab CE, and Nextcloud AD integration logs in [Node-01 README](../Node-01/README.md#active-directory--kerberos-integration-debian-eos-gitlab-ce--nextcloud).

**[Date: 20-12-2026]**

### VM 100 (`windows-server-2022-dionysus`) — Personal Website IIS Backup & Active-Active HA

- **Objective:** Host an automatically synced replica of the personal portfolio website (`web.olympus-luca.online`) in IIS on `Dionysus` (`10.0.0.30`) with automatic failover if Node-01 (`Eos`) goes offline.

- **IIS `WEB` Site Configuration (GUI):**
  - Created `C:\inetpub\personal-website` and updated the existing `WEB` site in **IIS Manager** (*Basic Settings → Physical path*) from non-existent `C:\web` to `C:\inetpub\personal-website`.
  - Updated site binding (`Bindings…`) to **`http` / `All Unassigned` / Port `8088`** (blank Host name) to match Node-01's port convention for both LAN (`10.0.0.30:8088`) and local tunnel (`127.0.0.1:8088`) traffic.
  - Added custom response header **`X-Served-By: Dionysus-IIS`** under **HTTP Response Headers** to identify which node serves each request during failover testing.
  - Installed **Microsoft IIS URL Rewrite Module 2.1 (`x64`)** and created an inbound **`SPA Fallback`** rule (`.*`, conditions `{REQUEST_FILENAME}` *Is Not a File* and *Is Not a Directory*, action *Rewrite* to `/index.html` with query string appended) matching NGINX's `try_files` behavior.
  - Added Windows Defender Firewall inbound rule **`IIS Personal Website (HTTP 8088)`** allowing TCP `8088` on **Domain** and **Private** profiles.

- **Troubleshooting — `HTTP 500.19` (`0x8007007e` / `DynamicCompressionModule`):**
  - Initial browse to `http://10.0.0.30:8088` returned **`HTTP Error 500.19`** on `DynamicCompressionModule` (`0x8007007e` — module not found).
  - Diagnosed via `Get-WebConfigurationProperty -pspath 'MACHINE/WEBROOT/APPHOST' -filter 'system.webServer/httpCompression/scheme' -name '.'`: uninstalling WSUS previously left an orphaned **`xpress`** compression scheme referencing the deleted `C:\Program Files\Update Services\WebServices\suscomp.dll`.
  - Backed up `C:\Windows\System32\inetsrv\config\applicationHost.config`, removed the dead `<scheme name="xpress" ... />` entry, and restarted IIS. Confirmed `HTTP/1.1 200 OK` with `X-Served-By: Dionysus-IIS`.

- **Automated Hourly Pull Sync (`C:\Scripts\sync-website.ps1` + Task Scheduler):**
  - Generated a dedicated passwordless Ed25519 key (`C:\Users\Administrator\.ssh\id_ed25519_sync`) and authorized it for `luca@10.0.0.10`.
  - Created `C:\Scripts\sync-website.ps1` to pull `/srv/docker/personal-website/dist/*` into a temporary staging folder (`C:\inetpub\personal-website-staging`), verify `index.html` exists (preventing a broken/offline Node-01 from wiping the live IIS copy), mirror into `C:\inetpub\personal-website` using `robocopy /MIR /XF web.config` (preserving IIS headers and URL Rewrite rules), and log results to `C:\Scripts\sync-website.log`.
  - Scheduled via **Task Scheduler** (*`Sync Personal Website from Node-01`*, hourly, *Run whether user is logged on or not*, *Run with highest privileges*, *Run task as soon as possible after a scheduled start is missed*). Confirmed `0x0` exit status and clean log entries (`OK: Synced personal-website from Node-01`).

- **Dedicated HA Cloudflare Tunnel Replica (`personal-website`):**
  - Installed `cloudflared-windows-amd64.msi` and registered the token-based tunnel `personal-website` (`770c4844-9ad4-479c-85e4-a7d1a5d9321b`) as a persistent Windows Service (`Cloudflared agent`, Startup: *Automatic*, Status: *Running*):
    ```powershell
    & "C:\Program Files (x86)\cloudflared\cloudflared.exe" service install <TUNNEL_TOKEN>
    ```
  - Verified **2 Healthy Replicas** (`windows-server-dionysus` + `debian-eos`) in Cloudflare Zero Trust Dashboard with route `web.olympus-luca.online` $\rightarrow$ `http://127.0.0.1:8088`.

- **Two-Way Chaos & Active-Active Load Balancing Verification:**
  - Stopped `cloudflared-website` on Node-01 → `curl -sI https://web.olympus-luca.online` stayed **`HTTP/2 200`** with **`x-served-by: Dionysus-IIS`**.
  - Started `cloudflared-website` on Node-01 and stopped `Cloudflared agent` on Dionysus → stayed **`HTTP/2 200`** served by `debian-eos`.
  - Restarted both replicas → consecutive requests returned mixed **`x-served-by: Dionysus-IIS`** and **`x-served-by: Eos-NGINX`**, confirming live Active-Active distribution across Debian/NGINX and Windows Server/IIS with automatic zero-downtime failover.





