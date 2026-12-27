# Internet of Things (IoT) Security (IS-441)

Course materials for **IS-441 — Internet of Things (IoT) Security**, an undergraduate course taught by **Ammar Hassan** in the Department of Information Security, **Military College of Signals (MCS), National University of Sciences & Technology (NUST)**.

The course builds a complete picture of IoT security — from what IoT devices are and how they are architected, through the threats and attacks that target them, to the methodologies used to test and secure them. It covers the OWASP Top 10 for IoT, firmware security testing, IoT penetration-testing methodology, the messaging and application-layer protocols that connect devices (MQTT, CoAP, AMQP) and the Web of Things, threat modelling, exploitation of zero-configuration networking (UPnP), hardware hacking (UART/JTAG/SWD), and operational-technology (OT/SCADA) security including Modbus. Theory is paired throughout with a hands-on lab programme against intentionally vulnerable practice targets (OWASP IoTGoat, publicly available vendor firmware, Shodan, Azure IoT Hub) in an isolated lab environment.

- **Programme:** BE Information Security (BEIS)
- **Credit hours:** 2 + 1 (theory + lab)
- **Prerequisite:** IS-241
- **Instructor:** Ammar Hassan · `ammar.hassan@mcs.nust.edu.pk`
- **Delivered:** Spring 2024

> **Tip:** every file below is a clickable link — click to open or download it directly.

See the full [course handout](course-handout.pdf) for the weekly plan, objectives, outcomes (CLOs), and policies.

---

## Lectures

All sixteen decks were **authored by Ammar Hassan** for this course.

| # | Lecture | Slides |
|---|---------|--------|
| 1 | Introduction — IoT fundamentals, applications, drivers of adoption | [01-introduction.pdf](lectures/01-introduction.pdf) |
| 2 | IoT Components & Architecture — things, sensors, actuators, the IoT lifecycle, architecture layers | [02-iot-components-and-architecture.pdf](lectures/02-iot-components-and-architecture.pdf) |
| 3 | OWASP Top 10 IoT Threats | [03-owasp-top-10-iot-threats.pdf](lectures/03-owasp-top-10-iot-threats.pdf) |
| 4 | IoT Security Challenges — threat spectrum, threats by layer, botnets (Mirai), DDoS, countermeasures | [04-iot-security-challenges.pdf](lectures/04-iot-security-challenges.pdf) |
| 5 | Firmware Testing Methodology — the OWASP FSTM, binwalk, firmwalker, emulation, dynamic analysis | [05-firmware-testing-methodology.pdf](lectures/05-firmware-testing-methodology.pdf) |
| 6 | Security Testing Methodology — IoT pentest (black/white/grey box), attack-surface mapping, passive recon, FCC ID, Shodan | [06-security-testing-methodology.pdf](lectures/06-security-testing-methodology.pdf) |
| 7 | Privacy Violation & Data Leakage Attacks | [07-privacy-violation-and-data-leakage.pdf](lectures/07-privacy-violation-and-data-leakage.pdf) |
| 8 | Application Layer Protocols — IoT messaging protocols: MQTT, CoAP, AMQP | [08-application-layer-protocols.pdf](lectures/08-application-layer-protocols.pdf) |
| 9 | Web of Things — WoT model, REST, JSON/JSON-LD, WebSockets, findability, Node.js | [09-web-of-things.pdf](lectures/09-web-of-things.pdf) |
| 10 | Threat Modeling an IoT System — STRIDE & DREAD, worked smart-parking example | [10-threat-modeling.pdf](lectures/10-threat-modeling.pdf) |
| 11 | Exploiting Zero-Configuration Networking — UPnP & SSDP, Mirai/CallStranger, Belkin Wemo case study | [11-zero-configuration-networking.pdf](lectures/11-zero-configuration-networking.pdf) |
| 12 | OT Security — OT vs IT, PERA, OT protocols, SCADA/DCS, patch management, standards (NERC CIP, IEC 62443, NIST SP 800-82) | [12-ot-security.pdf](lectures/12-ot-security.pdf) |
| 13 | Modbus Exploitation — Modbus RTU/TCP/ASCII, registers & function codes, Metasploit SCADA modules | [13-modbus-exploitation.pdf](lectures/13-modbus-exploitation.pdf) |
| 14 | Hardware Hacking — UART, JTAG & SWD, logic analyzers, OpenOCD/GDB, securing hardware | [14-hardware-hacking.pdf](lectures/14-hardware-hacking.pdf) |
| 15 | Securing Embedded Systems — secure-design principles, data-at-rest protection | [15-securing-embedded-systems.pdf](lectures/15-securing-embedded-systems.pdf) |
| 16 | Securing SCADA Systems | [16-securing-scada-systems.pdf](lectures/16-securing-scada-systems.pdf) |

---

## Assignments

| # | Focus | File |
|---|-------|------|
| 1 | OSINT & reconnaissance — footprint a chosen target organisation | [assignment-1.pdf](assignments/assignment-1.pdf) |
| 2 | Firmware integrity — how major vendors verify firmware integrity during boot | [assignment-2.pdf](assignments/assignment-2.pdf) |
| 3 | CEP — evaluate the security posture of cheap smart-LED TVs by analysing their firmware | [assignment-3-cep.pdf](assignments/assignment-3-cep.pdf) |

---

## Labs

The [lab manual](lab-manual.pdf) covers the full hands-on programme — Azure IoT Hub, IoT OSINT with Shodan, setting up and exploiting **OWASP IoTGoat** (scanning, backdoors, brute-force, firmware extraction, command injection, the secret developer page, CSRF/XSS), firmware analysis with binwalk / Firmware-Mod-Kit / ATTIFY, firmware emulation and remote code execution, and MAC-address interception with Burp Suite — all against intentionally vulnerable targets and publicly available vendor firmware.

The lab manual was **prepared by Lab Engr. Hafiza Fareeha Jabeen** under the supervision of Ammar Hassan, and is reproduced here with that authorship credit retained.

A couple of additional standalone lab worksheets are included under `labs/`:

| Lab | Focus | File |
|-----|-------|------|
| Virtual CPS with CounterFit | Build a virtual light-sensor + LED nightlight CPS using Microsoft CounterFit (fake IoT hardware) and Python | [lab-counterfit-virtual-cps.pdf](labs/lab-counterfit-virtual-cps.pdf) |
| MQTT traffic analysis | Capture and analyse cleartext MQTT traffic with Mosquitto + Wireshark, showing why unauthenticated MQTT leaks credentials | [lab-mqtt-traffic-analysis-wireshark.pdf](labs/lab-mqtt-traffic-analysis-wireshark.pdf) |

---

## Repository layout

```
.
├── course-handout.pdf          # outline, objectives, CLOs, weekly plan, policies
├── lectures/                   # 16 lecture decks (PDF)
├── assignments/                # 3 assignment briefs (incl. the CEP)
├── lab-manual.pdf              # hands-on lab manual
├── labs/                       # standalone lab worksheets
└── LICENSE
```

---

## A note on content

These are teaching materials for **authorized, defensive and educational security work**. Every technique is demonstrated against intentionally vulnerable practice targets (OWASP IoTGoat, publicly available vendor firmware, lab devices) inside an isolated lab.

Several lectures build on, and adapt figures and examples from, well-known published sources, credited on the slides and listed here for reference:

- **Firmware Testing Methodology** follows the OWASP Firmware Security Testing Methodology (FSTM); **OWASP Top 10 IoT Threats** uses the OWASP IoT Top 10.
- **Security Testing Methodology** and **Hardware Hacking** draw on *The IoT Hacker's Handbook* by Aditya Gupta.
- **Web of Things** draws on *Building the Web of Things* by Dominique Guinard & Vlad Trifa (Manning).
- **OT Security** draws on *Operational Technology: The Beginner's Guide* by W. J. Bickerstaffe.
- The **Belkin Wemo** case study in *Exploiting Zero-Configuration Networking* is adapted from INE/eLearnSecurity course material (watermarks retained on-slide).

All third-party tool names, logos, screenshots, figures and research results reproduced for illustration remain the property of their respective owners and are included here under fair use for education; they are **not** covered by the license below.

---

## License

The teaching materials **authored for this course** — the lecture decks, the course handout, the assignment briefs, the standalone lab worksheets, and the lab manual (credited to Hafiza Fareeha Jabeen) — are released under the
[Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](LICENSE) license —
free to share and adapt for non-commercial use with attribution.

Any third-party tool names, logos, screenshots, figures and research results reproduced for illustration throughout remain the property of their respective owners and are included here under fair use for education; they are **not** covered by the license above.

---

*Maintained by Ammar Hassan · [ammarhassan.me](https://ammarhassan.me)*
