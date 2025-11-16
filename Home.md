Welcome to the NONO_APT_GEN wiki!
---
title: NightmareForge v1.0
description: Python-based modular botnet generator with on-the-fly C payload compilation for Linux systems.
topics: [malware, botnet, ransomware, cryptojacking, worm, redteam]
created_by: @nathan_non12796
released: 2025-11-16
---

![NightmareForge Logo](https://raw.githubusercontent.com/wiki/anon-blackhat/nightmareforge/images/banner.png)

> **WARNING**: This repository is for **educational, research, and red teaming purposes only**.  
> **Unauthorized use is illegal** and may result in severe legal consequences.

---

# NightmareForge v1.0 - Python Botnet Generator

**Author**: [@nathan_non12796](https://x.com/nathan_non12796) (🇲🇺 Mauritius)  
**License**: MIT  
**Language**: Python 3 + C (dynamic GCC)  
**Targets**: Linux servers (x86_64)  
**GitHub**: [teekay92/NONO_APT_GEN](https://github.com/teekay92/NONO_APT_GEN)

---

## Overview

`nightmareforge.py` is a **modular, multi-vector malware builder** that compiles C payloads at runtime using `gcc -x c -`. It generates a single ELF binary (`bot` by default) with embedded capabilities:

- Ransomware (locks `.doc`, `.pdf`)
- XMRig Monero miner
- USB worm propagation
- Keylogger + credential exfil
- Banking trojan (wallet.dat theft)
- Logic bomb (data wiper on 2025-12-31)
- AES-encrypted C2 exfiltration
- Persistence via `/etc/crontab`

---

## Features

| Feature           | Enabled By        | MITRE ATT&CK         |
|-------------------|-------------------|----------------------|
| Dynamic C Compile | `subprocess.run()`| T1505.003            |
| Ransomware        | `--ransom`        | T1486                |
| Crypto Miner      | `--crypto`        | T1496                |
| USB Worm          | `--worm`          | T1091                |
| Keylogger         | Always            | T1056.001            |
| Banking Trojan    | Always            | T1003                |
| Logic Bomb        | Always            | T1565.003            |
| C2 Exfil          | `requests` + AES  | T1041                |
| Persistence       | `/etc/crontab`    | T1053.003            |
| Anti-Debug        | `os.getppid()`    | T1622                |
| Polymorph         | Random seed       | T1027.002            |

---

## Installation

```bash
git clone https://github.com/teekay92/NONO_APT_GEN.git
cd nightmareforge
pip install pycryptodome requests
