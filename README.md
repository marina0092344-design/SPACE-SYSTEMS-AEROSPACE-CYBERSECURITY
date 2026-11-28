
<div align="center">

# بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ

# 🛰️ Space Systems & Aerospace Cybersecurity

### Understanding Components, Threats & Security in Satellite Systems

**Presented by: Madiha Muhammad Buksh**

**Al-Nafi International College**

Diploma in Cloud Cyber Security | RQF Level 3

![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![GNU Radio](https://img.shields.io/badge/GNU_Radio-F37726?style=for-the-badge)
![Cybersecurity](https://img.shields.io/badge/Cybersecurity-00599C?style=for-the-badge)
![RQF Level 3](https://img.shields.io/badge/RQF-Level_3-success?style=for-the-badge)

*Protecting satellite communications is essential for reliable navigation, communication and safe space operations.*

</div>

---

## 📖 Project Overview

This academic project explores the cybersecurity of space systems, satellites, ground stations and communication links.

The project covers system architecture, secure satellite data flow, vulnerabilities, cyber attacks, encryption, authentication, international cybersecurity standards, open-source tools, cloud architecture and system recovery.

A practical demonstration using GNU Radio Companion illustrates basic signal monitoring and frequency spectrum analysis through a simplified two-tone simulation.

---

## 📥 Project Resources

| Resource | Access |
|---|---|
| Final Presentation (18 Slides) | [Download PDF](./presentation/space%20and%20aero%20space%20system%20cyber%20security.pdf?raw=true) |
| Practical Demonstration | [Watch or Download Demo Video](./demo-video/gnu-video1%20%281%29.mp4) |
| Practical Code and Documentation | [View Code Files](./Code_Files/) |
| Simulation Screenshots | [View Screenshots](./Screenshots/) |

> If GitHub cannot display the PDF preview, download the presentation and open it using a PDF reader.

---

## 📋 Table of Contents

| No. | Section |
|---|---|
| 1 | [Key Learning Objectives](#1-key-learning-objectives) |
| 2 | [Aerospace Cybersecurity and Why It Matters](#2-aerospace-cybersecurity-and-why-it-matters) |
| 3 | [Satellite System Architecture](#3-satellite-system-architecture) |
| 4 | [Secure Satellite Data Flow](#4-secure-satellite-data-flow) |
| 5 | [Vulnerabilities in Space Systems](#5-vulnerabilities-in-space-systems) |
| 6 | [Common Cyber Attacks](#6-common-cyber-attacks) |
| 7 | [GPS Spoofing](#7-gps-spoofing) |
| 8 | [Real-World Case Study](#8-real-world-case-study) |
| 9 | [Encryption and Authentication](#9-encryption-and-authentication) |
| 10 | [Cybersecurity Frameworks and Standards](#10-cybersecurity-frameworks-and-standards) |
| 11 | [Open-Source Tools](#11-open-source-tools) |
| 12 | [Cloud Architecture](#12-cloud-architecture) |
| 13 | [Practical Demonstration](#13-practical-demonstration) |
| 14 | [Failure and Recovery](#14-failure-and-recovery) |
| 15 | [Cybersecurity Countermeasures](#15-cybersecurity-countermeasures) |
| 16 | [Conclusion](#16-conclusion) |
| 17 | [Repository Structure](#17-repository-structure) |
| 18 | [References](#18-references) |

---

## 1. Key Learning Objectives

- Understand aerospace cybersecurity and its importance.
- Explore space, ground and user segments.
- Understand secure satellite communication and data flow.
- Identify vulnerabilities in satellite systems.
- Analyze common cyber attacks.
- Examine GPS spoofing and a real-world case study.
- Understand encryption and authentication.
- Explore aerospace cybersecurity frameworks and international standards.
- Understand secure monitoring of satellite communication data.
- Explore open-source tools and cloud security architecture.
- Demonstrate basic signal monitoring using GNU Radio.
- Understand failure, recovery and cybersecurity countermeasures.

---

## 2. Aerospace Cybersecurity and Why It Matters

Aerospace cybersecurity involves protecting satellites, ground stations, onboard systems and communication links against cyber threats.

It includes the protection of:

- Radio signals travelling between satellites and Earth.
- Commands sent from ground stations to satellites.
- Software and networks controlling space systems.
- Satellite telemetry and navigation information.

### Why It Matters

| Application | Importance |
|---|---|
| Navigation | Supports ships, aircraft and GPS-enabled devices |
| Communication | Supports satellite communication services |
| Timing | Provides precise timing for dependent systems |
| Mission Operations | Supports reliable satellite control and monitoring |

Cyber attacks against these systems can disrupt critical services and create real-world safety risks.

---

## 3. Satellite System Architecture

Satellite systems consist of three main segments.

| Segment | Components | Potential Security Risks |
|---|---|---|
| Space Segment | Satellites, transponders and onboard systems | Unauthorized commands and compromised software |
| Ground Segment | Mission control centres, uplink stations and IT networks | Network attacks and command injection |
| User Segment | Phones, aircraft, ships and GPS receivers | GPS spoofing and misleading navigation information |

### Architecture Overview

```text
           SPACE SEGMENT
       Satellites and Onboard Systems
                ▲       │
                │       │
             Uplink   Downlink
                │       │
                │       ▼
           GROUND SEGMENT
       Ground Station / Mission Control

           DOWNLINK SERVICES
                   │
                   ▼
             USER SEGMENT
       Phones / Ships / Aircraft
```

Different satellite services use different communication arrangements. GNSS receivers normally receive navigation broadcasts directly from satellites.

Each segment requires appropriate cybersecurity controls.

---

## 4. Secure Satellite Data Flow

The presentation illustrates a simplified protected command and telemetry communication process.

```text
Ground Operator
       |
       v
Protected Command
       |
       v
Satellite Uplink
       |
       v
Satellite Command Validation
       |
       v
Telemetry Downlink
       |
       v
Ground Station Data Validation
       |
       v
Protected Network / Cloud
       |
       v
Authorized Users
```

### Security Process

1. The ground operator prepares and protects a command.
2. The command is transmitted through the uplink.
3. The satellite verifies command authenticity, authorization and freshness.
4. Telemetry is transmitted through the downlink.
5. The ground station validates received data.
6. Authorized users access information through protected connections.

### Security Controls

| Control | Purpose |
|---|---|
| Encryption | Protects message confidentiality |
| HMAC | Verifies message integrity and authenticity |
| Freshness Checks | Help prevent replay attacks |
| CRC | Detects accidental transmission errors |
| TLS/mTLS | Protects supported ground network connections |

**Important:** CRC is an error-detection mechanism, not cryptographic authentication.

Security mechanisms depend on the requirements and capabilities of the satellite mission.

---

## 5. Vulnerabilities in Space Systems

| Level | Vulnerabilities |
|---|---|
| Signal Level | Weak satellite signals, interference and lack of built-in authentication in legacy civilian GPS signals |
| Network Level | Vulnerable or misconfigured ground station networks |
| Receiver Level | Vulnerable firmware and poor signal validation |
| Operational Level | Weak passwords, poorly managed keys and security misconfiguration |

### Ground Network Security Example

The 2022 Viasat cyber incident illustrates how vulnerabilities in ground network infrastructure can affect satellite communication services.

Ground infrastructure must be protected along with the space segment.

---

## 6. Common Cyber Attacks

| Attack | Description | Potential Impact |
|---|---|---|
| Command Injection | Introduction of unauthorized commands | Disruption of satellite operations |
| Jamming | Interference with legitimate radio signals | Communication or navigation disruption |
| GPS Spoofing | Counterfeit signals mislead vulnerable receivers | Incorrect position or timing |
| Signal Hijacking | Unauthorized control of a communication link or session | Compromised communication |

These attacks can target different segments of satellite systems.

---

## 7. GPS Spoofing

GPS spoofing is a signal-level attack in which counterfeit navigation signals may mislead a vulnerable receiver.

### Conceptual Attack Flow

```text
Genuine GPS Signals ---------+
                             |
                             v
                        GPS Receiver
                             ^
                             |
Counterfeit GPS Signals -----+
                             |
                             v
                   Incorrect Position
                    or Timing Output
```

### Working Principle

1. Genuine GPS signals provide navigation and timing information.
2. Counterfeit navigation signals are introduced.
3. A vulnerable receiver may track counterfeit signals.
4. The receiver may report incorrect position or timing information.

Receiver behavior depends on signal characteristics and receiver security mechanisms.

---

## 8. Real-World Case Study

### Black Sea GPS Incident — 2017

Multiple ships reported incorrect GPS positions near Gelendzhik Airport while operating in the Black Sea.

GPS spoofing was suspected.

| Aspect | Details |
|---|---|
| Incident | Incorrect GPS position reports |
| Location | Black Sea |
| Year | 2017 |
| Suspected Attack | GPS spoofing |
| Impact | Unreliable navigation and potential maritime safety risks |

### Key Lessons

- Monitor navigation information for unexpected changes.
- Cross-check navigation data using independent sources.
- Maintain backup navigation systems.

The incident demonstrates the importance of trustworthy navigation information.

**Reference:** [Inside GNSS — Black Sea GPS Spoofing Report](https://insidegnss.com/reports-of-mass-gps-spoofing-attack-in-the-black-sea-strengthen-calls-for-pnt-backup/)

---

## 9. Encryption and Authentication

### Encryption

Encryption protects the confidentiality of satellite data and command messages.

AES is an example of a symmetric encryption algorithm.

### Authentication

Authentication helps verify that a message or command comes from a trusted source.

HMAC can provide message integrity and authenticity when a shared secret key is used securely.

### Security Comparison

| Mechanism | Security Purpose |
|---|---|
| Encryption | Protects message content from unauthorized reading |
| Authentication | Verifies message or source authenticity |
| Integrity Protection | Detects unauthorized modification |
| Freshness Validation | Helps prevent replay of old messages |

Encryption alone does not necessarily provide authentication or integrity protection.

These controls work together to reduce cybersecurity risks.

---

## 10. Cybersecurity Frameworks and Standards

| Framework or Standard | Purpose |
|---|---|
| CCSDS | Space communication and data system standards |
| NIST SP 800-53 | Security and privacy control catalogue |
| ISO/IEC 27001 | Information security management systems |
| ISO/IEC 27033 | Network security guidance |
| ECSS-E-ST-80C | Security in space system lifecycles |

### Application in Space Systems

- Protect ground station networks.
- Improve communication security.
- Manage access to critical systems.
- Support security throughout the space system lifecycle.
- Reduce operational and cybersecurity risks.

These standards are discussed for academic understanding. The project does not claim formal certification or compliance.

---

## 11. Open-Source Tools

### GNU Radio

GNU Radio is an open-source software-defined radio development toolkit.

It supports:

- Signal generation.
- Digital signal processing.
- Frequency spectrum visualization.
- Educational signal monitoring simulations.

[GNU Radio Official Website](https://www.gnuradio.org/)

### Kubernetes

Kubernetes is an open-source platform for managing containerized applications.

It supports:

- Container orchestration.
- Application workload management.
- Access control.
- Network policies when appropriately configured.

[Kubernetes Official Website](https://kubernetes.io/)

### SatNOGS

SatNOGS is an open-source satellite ground station network.

It supports:

- Satellite observations.
- Distributed ground station collaboration.
- Collection of satellite observation data.

[SatNOGS Official Website](https://satnogs.org/)

### Tool Usage in This Project

| Tool | Purpose | Project Usage |
|---|---|---|
| GNU Radio | Signal processing and spectrum visualization | Practical simulation |
| Kubernetes | Cloud application management | Conceptual discussion |
| SatNOGS | Satellite observation | Conceptual discussion |
| Kali Linux | Practical working environment | GNU Radio demonstration |

---

## 12. Cloud Architecture

Cloud services can support satellite data storage, processing and analysis.

### Proposed Architecture

```text
           Ground Station
                  |
                  v
        Protected Data Transfer
                  |
                  v
           Cloud Environment
                  |
                  v
       Encrypted Data / Processing
                  |
                  v
          Kubernetes Pods
                  |
                  v
            Access Control
                  |
                  v
          Authorized Analyst
```

### Cloud Security Controls

| Component | Security Purpose |
|---|---|
| Protected Data Transfer | Reduces exposure during data transmission |
| AES-256 Encryption | Can protect stored satellite data |
| Kubernetes | Supports workload management and isolation with appropriate configuration |
| Access Control | Restricts access to authorized users |
| Analyst Access | Supports authorized data analysis |

This architecture is a conceptual design rather than a deployed cloud environment.

---

## 13. Practical Demonstration

### 🔬 GNU Radio — Signal Monitoring Simulation

The practical demonstration illustrates basic frequency spectrum monitoring using two artificially generated signals.

### Tools and Environment

| Component | Details |
|---|---|
| Operating System | Kali Linux |
| Software | GNU Radio Companion |
| Signal Generation | Signal Source Blocks |
| Signal Processing | Add Block |
| Visualization | QT GUI Frequency Sink |

### Signal Parameters

| Signal | Frequency | Purpose |
|---|---|---|
| Signal Source 1 | 1000 Hz (1 kHz) | Simulated reference signal |
| Signal Source 2 | 1200 Hz (1.2 kHz) | Additional simulated signal |

### Simulation Flowgraph

```text
Signal Source 1
    1000 Hz
       \
        \
         Add Block ---> QT GUI Frequency Sink
        /
       /
Signal Source 2
    1200 Hz
```

### Screenshot 1 — GNU Radio Simulation

<div align="center">

<img src="./Screenshots/Spoofing%20samulation.png" alt="GNU Radio Signal Simulation" width="850">

*Figure 1: GNU Radio practical simulation.*

</div>

### Working Principle

1. The first Signal Source generates a reference tone.
2. The second Signal Source generates an additional tone.
3. The Add block combines the two signals.
4. The QT GUI Frequency Sink displays their frequency components.
5. The spectrum is examined to understand basic signal monitoring.

### Screenshot 2 — Frequency Spectrum Analysis

<div align="center">

<img src="./Screenshots/Specturm%20analysis.png" alt="GNU Radio Frequency Spectrum Analysis" width="850">

*Figure 2: Frequency spectrum analysis of the simulated signals.*

</div>

### Output Analysis

| Signal Component | Interpretation |
|---|---|
| 1 kHz Tone | Simulated reference signal |
| 1.2 kHz Tone | Additional simulated signal |
| Combined Spectrum | Illustrates how multiple signal components can be visualized |
| Additional Frequency Component | Demonstrates a simplified unexpected-signal monitoring scenario |

### Why This Demonstration Matters

Frequency analysis helps analysts examine signal characteristics and identify unexpected components that may require further investigation.

However, additional analysis and validation are required to determine whether an anomaly represents an actual cyber attack.

### Demonstration Limitations

- Both signals are artificially generated.
- The signals are not actual GPS or GNSS waveforms.
- No real satellite signal reception is performed.
- A spectral peak alone does not confirm GPS spoofing.
- Cryptographic validation of satellite telemetry is not implemented.
- The simulation demonstrates basic signal monitoring rather than a complete operational satellite security monitoring system.

### 🎥 Practical Demonstration Video

[Watch or Download GNU Radio Demonstration](./demo-video/gnu-video1%20%281%29.mp4)

### 📂 Practical Resources

- [Code Files and Documentation](./Code_Files/)
- [GNU Radio Simulation Screenshot](./Screenshots/Spoofing%20samulation.png)
- [Frequency Spectrum Screenshot](./Screenshots/Specturm%20analysis.png)

---

## 14. Failure and Recovery

Cyber attacks can affect satellite operations, ground services and navigation systems.

| Situation | Possible Failure | Recovery Action |
|---|---|---|
| Compromised Software | Unexpected software behavior | Isolate affected systems and restore verified software where supported |
| Misused Account | Unauthorized account activity | Revoke access, change credentials and review logs |
| Service Disruption | Ground services become unavailable | Filter malicious traffic and use a tested backup path |
| Unreliable Navigation | Incorrect position or timing | Flag suspect data and cross-check independent navigation sources |

### Recovery Objective

Restore trusted services, verify safe system operation and reduce the possibility of repeated incidents.

---

## 15. Cybersecurity Countermeasures

### Secure Ground Networks

- Separate satellite control networks from office networks.
- Implement network segmentation.
- Restrict access to authorized users.

### Protect Satellite Communication

- Use encryption such as AES to protect command content.
- Authenticate commands before execution.
- Reject unauthorized commands.
- Use HMAC to verify command integrity and authenticity.

### Supply Chain Security

- Check hardware before deployment or launch.
- Verify firmware integrity.
- Use trusted software sources.

These measures help reduce cybersecurity risks across satellite systems.

---

## 16. Conclusion

- Space systems face cyber threats across all segments.
- Encryption and authentication protect communications.
- Open-source tools help monitor signals and identify anomalies.
- Security standards and cloud security controls reduce risks.
- Incident response supports safe system recovery.

Protecting space systems requires security controls across satellites, ground infrastructure, communication links and user systems.

---

## 17. Repository Structure

```text
SPACE-SYSTEMS-AEROSPACE-CYBERSECURITY/
│
├── README.md
│
├── Code_Files/
│
├── Screenshots/
│   ├── Specturm analysis.png
│   └── Spoofing samulation.png
│
├── demo-video/
│   ├── # Demo Video
│   └── gnu-video1 (1).mp4
│
└── presentation/
    ├── .gitkeep
    └── space and aero space system cyber security.pdf
```

### Repository Navigation

| Folder | Description |
|---|---|
| [Code_Files](./Code_Files/) | Practical code and supporting documentation |
| [Screenshots](./Screenshots/) | GNU Radio simulation and spectrum analysis |
| [demo-video](./demo-video/) | Practical demonstration video |
| [presentation](./presentation/) | Final academic presentation |

---

## 18. References

1. [GNU Radio Official Website](https://www.gnuradio.org/)
2. [GNU Radio Documentation](https://wiki.gnuradio.org/)
3. [SatNOGS Official Website](https://satnogs.org/)
4. [Kubernetes Official Documentation](https://kubernetes.io/docs/)
5. [Consultative Committee for Space Data Systems — CCSDS](https://ccsds.org/)
6. [NIST SP 800-53 Revision 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
7. [International Organization for Standardization — ISO](https://www.iso.org/)
8. [European Cooperation for Space Standardization — ECSS](https://ecss.nl/)
9. [Inside GNSS — Black Sea GPS Spoofing Incident](https://insidegnss.com/reports-of-mass-gps-spoofing-attack-in-the-black-sea-strengthen-calls-for-pnt-backup/)

---

## ⚠️ Educational Disclaimer

This project is developed for academic and educational purposes.

The GNU Radio demonstration uses artificially generated signals in a software simulation. It does not involve transmitting interference or counterfeit signals into real satellite communication systems.

---

<div align="center">

## 👩‍💻 Author

**Madiha Muhammad Buksh**

Cybersecurity Student

Diploma in Cloud Cyber Security | RQF Level 3

Al-Nafi International College

[GitHub Profile](https://github.com/marina0092344-design)

---

**Thank You**

</div>
