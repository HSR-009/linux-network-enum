# Linux & Network Enumeration Toolkit

A lightweight Bash-based toolkit for automating local Linux system and network enumeration.

## Overview

One of my early cybersecurity projects, developed to gain hands-on experience with Linux, networking, shell scripting, and security automation.

The toolkit consolidates commonly used Linux enumeration commands into a single script and automatically generates a timestamped report.

## Features

- System, operating system and kernel information
- Logged-in user enumeration
- CPU, memory and disk usage information
- Network interface and IP address enumeration
- Routing table inspection
- TCP listening port enumeration
- Running service identification
- Automatic timestamped logging

## Technologies Used

- Bash Scripting
- Kali Linux
- Linux Networking Utilities
- VirtualBox

## Installation & Usage

```bash
git clone https://github.com/HSR-009/linux-network-enum.git
cd linux-network-enum/linux-network-enum
chmod +x enum.sh
./enum.sh
```

Run with elevated privileges when additional access is required.

```bash
sudo ./enum.sh
```

## Screenshots

### System Enumeration

![System Enumeration](linux-network-enum/screenshots/screenshots_run-normal%281%29.png)

### Network Enumeration

![Network Enumeration](linux-network-enum/screenshots/screenshots_run-normal%282%29.png)

### Generated Log File

![Log File](linux-network-enum/screenshots/screenshots_log-file.png)

## Learning Outcomes

- Practical Linux system and network enumeration
- Bash scripting and command automation
- Understanding system privileges and services
- Automated logging and report generation

## Scope & Limitations

This is a beginner-level learning project designed for local system enumeration. It is not a remote network scanner or vulnerability assessment tool.
