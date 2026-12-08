---
title: "NovaDynamics — Ransomware Incident Forensics CTF"
heading: NovaDynamics
subtitle: Ransomware Incident Forensics CTF
description: "An end-to-end digital forensics challenge simulating a ransomware incident, combining network forensics, host forensics, malware analysis and OSINT."
draft: false
author: Giovanni Drago
institution: Politecnico di Torino
course: "Computer Forensics and Cyber Crime Analysis"
project_type: "Academic project / Educational security challenge"
license: "CC BY-NC 4.0"
repository: "https://github.com/Gv32/Forensics-CTF"
repository_label: GitHub repository
tags:
  - Digital Forensics
  - Network Forensics
  - Host Forensics
  - Malware Analysis
  - Reverse Engineering
  - OSINT
  - CTF
---

## Overview

I designed this academic challenge for the Computer Forensics and Cyber Crime Analysis course at Politecnico di Torino and developed its custom educational ransomware sample in C.

Participants reconstruct a simulated ransomware incident at NovaDynamics, a fictional organisation. The investigation includes seven flags, realistic digital artefacts, and a fictional adversary.

## My contribution

- Designed the investigation scenario and created its network and host forensic artefacts.
- Developed the educational ransomware sample in C and designed static analysis and reverse engineering exercises around it.
- Created steganography and OSINT investigation tasks.
- Tested and validated the challenge and prepared a private technical solution write-up.

## Challenge structure

### Network forensics

Examine network traffic to reconstruct the simulated incident.

### Host forensics

Correlate Linux system logs, shell history, image metadata, and other digital artefacts.

### Malware analysis

Use static analysis and reverse engineering to examine the custom educational sample.

### OSINT

Investigate a fictional adversary using digital evidence and online profiles created for the challenge.

## Tools and technologies

C, Linux, Wireshark, Ghidra, ExifTool, Steghide, Git, and OSINT tools.

## Repository and documentation

The linked repository contains the investigation brief and challenge rules in the `docs/` directory.

## Safety notice

This challenge is for educational use. **The repository contains a functional ransomware sample.** Handle it only in an isolated, disposable virtual machine with no network access or shared folders. Never open or run it on a host or production system.

## License

[Creative Commons Attribution–NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/).
