# Cybersecurity-Lab-Setup1
A secure, isolated virtual cybersecurity laboratory configured using VirtualBox and Kali Linux, designed to provide a controlled environment for practicing penetration testing, vulnerability assessment, network security analysis, and other ethical cybersecurity testing techniques without affecting production systems.
<div align="center">

# 🔐 Cybersecurity Virtual Laboratory

**Creating an isolated environment for ethical hacking, penetration testing, and cybersecurity practice**

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Skill-Cybersecurity-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/VirtualBox-v7.2-0070C0?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Kali%20Linux-v2026.2-E87500?style=flat-square&labelColor=000000&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/Skill-Linux-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Network-10.0.0.0%2F24-238F89?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Penetration%20Testing-C00000?style=flat-square&labelColor=000000&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/Skill-Virtualization-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/GitHub-404040?style=flat-square&labelColor=0070C0&logo=github&logoColor=white" />
  <img src="https://img.shields.io/badge/Ethical%20Hacking-E87500?style=flat-square&labelColor=000000&logo=kalilinux&logoColor=white" />
</p>

---

## 📌 Project Overview

This project focuses on creating a **virtual cybersecurity laboratory** using VirtualBox and Kali Linux.

The laboratory provides a controlled and isolated environment for practicing cybersecurity techniques, penetration testing, network reconnaissance, vulnerability assessment, and other security-related activities.

The environment is configured on a private virtual network. Additional virtual machines can be connected to the same network later and used as authorized target systems for cybersecurity exercises.

---

## 🎯 Project Objectives

The primary objectives of this project are to:

* Install and configure VirtualBox.
* Set up Kali Linux as a virtual machine.
* Establish a private NAT Network for the laboratory.
* Configure network communication for Kali Linux.
* Assign a consistent IP address to the Kali virtual machine.
* Test network connectivity and DNS resolution.
* Create a clean snapshot of the configured VM.
* Record the complete laboratory configuration process.
* Prepare the environment for future penetration-testing activities.

---

## 🛡️ Purpose of the Laboratory

The purpose of this laboratory is to provide a safe and controlled environment for learning cybersecurity concepts and conducting authorized security-testing activities.

The environment can be used for:

* Network reconnaissance
* Port scanning
* Vulnerability assessment
* Packet analysis
* Web security testing
* Controlled exploitation exercises
* Cybersecurity tool experimentation

⚠️ **Important:** This environment should only be used against systems that are owned by the user or where explicit authorization has been provided. Cybersecurity tools must not be used against unauthorized systems.

---

## 🏗️ Laboratory Architecture

![](1-screenshot-title-image.png)

The current environment consists of a Windows host system running VirtualBox with Kali Linux operating as the cybersecurity virtual machine.

Additional target machines can be added to the same virtual network as the laboratory is expanded for future cybersecurity exercises.

---

## ⚙️ Laboratory Configuration

| 🧩 Component                 | ⚙️ Configuration   |
| ---------------------------- | ------------------ |
| 🖥️ Host Operating System    | Windows 10         |
| 🧠 Host RAM                  | 8 GB               |
| ⚡ Processor                  | Intel Core i7      |
| 🧰 Hypervisor                | VirtualBox 7.2     |
| 🐉 Security Operating System | Kali Linux 2026.2  |
| 🧠 Kali Linux RAM            | 2048 MB            |
| 🌐 Virtual Network           | NAT Network        |
| 📡 Network Address           | 10.0.0.0/24        |
| 🐧 Kali Linux IP Address     | 10.0.0.2/24        |
| 🚪 Default Gateway           | 10.0.0.1           |
| 🌍 DNS Server                | 8.8.8.8            |
| 🔮 Future VM Address Range   | 10.0.0.3–10.0.0.99 |

---

# 🪜 Laboratory Setup Procedure

## Step 1 – Install 7-Zip

7-Zip was installed to allow the Kali Linux virtual-machine files to be extracted.

Kali Linux virtual-machine packages may be distributed using the `.7z` compression format, making 7-Zip useful for extracting the required files.

**Tool Used:** 7-Zip

---

## Step 2 – Install VirtualBox

VirtualBox was installed on the Windows host computer.

VirtualBox functions as the hypervisor and provides the platform required to create, configure, and operate the Kali Linux virtual machine.

---

## Step 3 – Create the NAT Network

A dedicated NAT Network was created within VirtualBox for the cybersecurity laboratory.

The following configuration was used:

```text
Network Name: NatNetwork
IPv4 Prefix:  10.0.0.0/24
DHCP:         Enabled
IPv6:         Disabled
```

![](2-screenshot-network-settings-1.png)

The NAT Network option was selected because it allows multiple virtual machines connected to the same network to communicate with one another while still providing outbound network connectivity.

This configuration will make it possible to introduce additional attacker and target machines into the laboratory in future exercises.

---

## Step 4 – Import Kali Linux

Kali Linux was downloaded from the official Kali Linux website and imported into VirtualBox.

The network adapter for the Kali Linux virtual machine was configured as follows:

```text
Adapter 1
Attached to: NAT Network
Network:     NatNetwork
Adapter Type: Intel PRO/1000 MT Desktop
```

The virtual machine was assigned:

```text
RAM: 2048 MB
```

![](3-screenshot-kali-linux.png)

A shared folder was also configured to provide a convenient method for transferring files between the Windows host and the Kali Linux virtual machine.

---

## Step 5 – Configure the Kali Linux Network

The network configuration inside Kali Linux was examined and configured to provide a consistent IPv4 address.

The configuration used was:

```text
IP Address:   10.0.0.2
Subnet Mask:  255.255.255.0
Gateway:      10.0.0.1
DNS:          8.8.8.8
```

Using a consistent IP address makes the Kali machine easier to identify and reference during future penetration-testing and cybersecurity activities.

![](4-screenshot-kali-network-settings.png)

---

## Step 6 – Create a Clean Virtual Machine Snapshot

After completing the initial Kali Linux configuration, a VirtualBox snapshot was created.

The snapshot was given the following name:

```text
Clean Kali - Network Setup
```

This snapshot represents the clean baseline configuration of the laboratory.

If a future experiment changes the system or causes configuration problems, the Kali Linux virtual machine can be restored to this original state.

---

# 🔎 Laboratory Verification

Several tests were performed to confirm that the virtual laboratory was configured correctly.

| ✅ Test                        | 🧾 Command                      | 🎯 Expected Result                   |
| ----------------------------- | ------------------------------- | ------------------------------------ |
| 🌐 Check IP address           | `ip a`                          | Correct Kali IP address is displayed |
| 📡 Test gateway               | `ping 10.0.0.1`                 | Successful replies from gateway      |
| 🌍 Test Internet connectivity | `ping 8.8.8.8`                  | Successful replies received          |
| 🔎 Test DNS resolution        | `nslookup networkwalks.com`     | Domain resolves successfully         |
| 🧰 Verify Nmap                | `nmap --version`                | Nmap version is displayed            |
| 🔄 Verify snapshot            | Restore snapshot and run `ip a` | Baseline configuration is restored   |

### Example Configuration Results

```text
IP Address:
10.0.0.2/24

Gateway:
10.0.0.1

DNS:
8.8.8.8
```

These tests help confirm that the Kali Linux VM has the correct network settings and that communication through the laboratory network is functioning as expected.

---

# 🐞 Problems Encountered & Solutions

During the laboratory setup, a number of technical issues were encountered. The following sections document the problems and the methods used to resolve them.

---

## Problem 1 – Internet Connectivity After Static IP Configuration

After manually setting the IPv4 configuration, Internet access may not function correctly depending on the Kali Linux network configuration and NetworkManager settings.

One workaround used during the setup was:

```bash
sudo nmcli connection modify "Wired connection 1" ipv4.dad-timeout 0
```

The network connection was then restarted or the Kali Linux system was rebooted. Connectivity was subsequently tested again.

> **Important:** The connection name may be different on another Kali Linux installation. The actual network connection name should be identified before running the `nmcli` command.

---

## Problem 2 – VirtualBox VT-x / Hardware Virtualization Error

The virtual machine initially failed to start because hardware virtualization was disabled in the computer's BIOS/UEFI settings.

The problem was resolved using the following steps:

1. Restart the computer.
2. Enter the BIOS/UEFI configuration.
3. Locate the hardware virtualization option.
4. Enable Intel VT-x or the appropriate virtualization feature.
5. Save the BIOS/UEFI configuration.
6. Restart the computer.
7. Launch the Kali Linux virtual machine again.

Once hardware virtualization was enabled, the Kali Linux VM started successfully.

---

# 💡 What I Learned

Completing this project provided practical experience in virtualization, Linux networking, and cybersecurity laboratory configuration.

The major concepts and skills gained include the following.

### 1. NAT and NAT Network

I learned that a standard NAT configuration and a NAT Network are designed for different purposes.

A NAT Network allows multiple virtual machines to communicate with each other while also providing network address translation for external connectivity.

This makes the configuration useful when creating a cybersecurity laboratory containing multiple virtual machines.

---

### 2. Virtual Machine Networking

I gained experience with VirtualBox networking and learned how virtual network adapters connect virtual machines to different network environments.

The selected networking mode determines how virtual machines communicate with each other and how they access external networks.

---

### 3. Static IP Configuration

The project provided practical experience configuring IPv4 network settings within Kali Linux.

This included configuring and verifying:

* IP addresses
* Subnet masks
* Default gateways
* DNS servers

Understanding these settings is important when preparing machines for network-based cybersecurity exercises.

---

### 4. Virtual Machine Snapshots

I learned the importance of creating a clean snapshot before beginning potentially risky or experimental cybersecurity activities.

A snapshot provides a known-good recovery point that can be used to restore the virtual machine if an experiment causes unwanted changes.

---

### 5. Technical Documentation

Another important lesson from this project was the value of proper technical documentation.

Recording the commands, configuration settings, screenshots, problems, and solutions makes the laboratory easier to troubleshoot, reproduce, maintain, and expand.

---

# 🔐 Security & Ethical Use

This laboratory is intended strictly for **educational purposes and authorized cybersecurity testing**.

All reconnaissance, scanning, vulnerability assessment, exploitation, and other security-testing activities should only be performed on systems that are owned by the tester or where explicit permission has been granted.

Unauthorized testing of external computers, networks, websites, or services should not be conducted.

---

# 🔗 Tools & Resources

* **7-Zip:** https://7-zip.org/download.html
* **VirtualBox:** https://virtualbox.org/wiki/Downloads
* **Kali Linux:** https://kali.org/get-kali

---

# 👤 Author

**Kemar Goulbourne**
**Cybersecurity**
**B082 – Batch A442**

**LinkedIn:**
https://www.linkedin.com/in/kemar-gouldbourne-a5008317a/

---

## 📌 Project Information

**Student Name:** Kemar Goulbourne
**Program:** Cybersecurity
**Student ID:** B082
**Batch:** A442
**Week:** 01
**Project:** Cybersecurity and Penetration-Testing Laboratory Setup
**Repository:** GitHub

---
