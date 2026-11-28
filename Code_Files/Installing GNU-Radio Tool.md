
# 🛠️ Installing GNU Radio on Kali Linux

**Project:** Space Systems & Aerospace Cybersecurity

**Presented by:** Madiha Muhammad Buksh

**Al-Nafi International College**

**Diploma in Cloud Cyber Security | RQF Level 3**

---

## 1. Purpose

This guide explains how to install, verify and launch GNU Radio Companion on Kali Linux.

GNU Radio is used in this academic project to generate simulated signals, combine them and visualize their frequency components.

The practical demonstration introduces basic signal monitoring and frequency spectrum analysis in the context of aerospace cybersecurity.

---

## 2. System Requirements

- Kali Linux operating system.
- Internet connection for package installation.
- Terminal access.
- User account with sudo privileges.
- Graphical desktop environment.
- Sufficient storage for GNU Radio and its dependencies.

The educational simulation does not require physical SDR hardware, an antenna or a satellite receiver.

---

## 3. Update System Package Lists

### Command

```bash
sudo apt update
```

### Purpose

- Refreshes the local package lists.
- Retrieves updated package information from configured repositories.
- Helps the package manager locate available software packages.

---

## 4. Upgrade Installed Packages (Optional)

### Command

```bash
sudo apt upgrade
```

### Purpose

- Installs available upgrades for existing packages.
- Helps maintain system stability and security.

Review the proposed package changes before proceeding.

A full system upgrade is not mandatory for installing GNU Radio.

---

## 5. Install GNU Radio

### Command

```bash
sudo apt install gnuradio
```

### Purpose

- Installs GNU Radio.
- Installs required package dependencies.
- Provides tools for signal generation and digital signal processing.
- Provides GNU Radio Companion for graphical flowgraph development.

Review the installation prompt and confirm when ready.

---

## 6. Verify the Installation

### Check GNU Radio Version

```bash
gnuradio-config-info --version
```

This command displays the installed GNU Radio version.

### Check GNU Radio Companion

```bash
command -v gnuradio-companion
```

This command displays the executable path if GNU Radio Companion is available in the system PATH.

### Verify Python Module

```bash
python3 -c "from gnuradio import gr; print('GNU Radio Python module is available')"
```

If the import succeeds, the GNU Radio Python module is accessible through the selected Python environment.

---

## 7. Launch GNU Radio Companion

### Command

```bash
gnuradio-companion
```

### Purpose

- Opens the GNU Radio Companion graphical interface.
- Allows users to create signal-processing flowgraphs.
- Provides access to signal generation and visualization blocks.
- Allows flowgraphs to be configured, validated and executed.

---

## 8. Required GNU Radio Blocks

The following blocks are used in the practical demonstration.

| Block | Purpose |
|---|---|
| Variable | Defines the sample rate |
| Signal Source 1 | Generates the reference tone |
| Signal Source 2 | Generates the additional tone |
| Add | Combines both signals |
| QT GUI Frequency Sink | Displays the frequency spectrum |

---

## 9. Simulation Configuration

| Parameter | Value |
|---|---|
| Sample Rate | 32000 samples per second |
| Reference Signal Frequency | 1000 Hz |
| Additional Signal Frequency | 1200 Hz |
| Waveform | Sine |
| Reference Signal Amplitude | 1 |
| Additional Signal Amplitude | 1 |
| FFT Size | 1024 |
| Center Frequency | 0 Hz |
| Bandwidth | 32000 Hz |

Both signal sources generate artificial test tones rather than actual GPS signals.

---

## 10. Simulation Flowgraph

```text
Variable: samp_rate = 32000

Signal Source 1 (1000 Hz) ----\
                              Add ---> QT GUI Frequency Sink
Signal Source 2 (1200 Hz) ----/
```

### Working Principle

1. Generate two simulated signals.
2. Combine both signals using the Add block.
3. Display their frequency components using the QT GUI Frequency Sink.
4. Observe and analyze the combined frequency spectrum.

All connected signal-processing blocks must use compatible data types.

---

## 11. Practical Simulation Screenshot

<div align="center">

<img src="../../Screenshots/Spoofing%20samulation.png" alt="GNU Radio Signal Monitoring Simulation" width="850">

*Figure 1: GNU Radio Companion simulation used in this project.*

</div>

For complete block configurations, working principles and output analysis, refer to:

[Signal Monitoring Simulation Documentation](./Signal_Monitoring_Simulation.md)

---

## 12. Basic Troubleshooting

| Problem | Possible Solution |
|---|---|
| Package not found | Refresh package lists using sudo apt update and check configured repositories |
| Installation fails | Check internet connectivity, available storage and terminal error messages |
| GNU Radio Companion does not launch | Verify installation and check terminal error messages |
| Blocks cannot connect | Check block input and output data types |
| Flowgraph does not execute | Validate block parameters and connections |
| Spectrum is not displayed | Check signal connections, sample rate and frequency sink configuration |
| High CPU usage | Consider adding a Throttle block in a software-only flowgraph |

---

## 13. Practical Resources

| Resource | Link |
|---|---|
| Simulation Documentation | [View Simulation Guide](./Signal_Monitoring_Simulation.md) |
| Final Presentation | [Download PDF](../../presentation/space%20and%20aero%20space%20system%20cyber%20security.pdf?raw=true) |
| Demonstration Video | [View Demo Video](../../demo-video/gnu-video1%20%281%29.mp4) |
| Practical Screenshots | [View Screenshots](../../Screenshots/) |
| Main Project Documentation | [View README](../../README.md) |

---

## 14. Safety and Scope

This project uses GNU Radio Companion for educational signal simulation.

The demonstration:

- Generates artificial test tones.
- Does not generate actual GPS navigation waveforms.
- Does not transmit counterfeit satellite signals.
- Does not intentionally interfere with real satellite navigation services.
- Does not require physical radio transmission hardware.

The simulation introduces basic signal monitoring rather than implementing a complete satellite security monitoring system.

---

## 15. Conclusion

GNU Radio Companion provides a graphical environment for developing and studying digital signal-processing flowgraphs.

In this project, it is used to demonstrate signal generation, signal combination and frequency spectrum analysis as part of space systems and aerospace cybersecurity.

---

## 16. References

- [GNU Radio Official Website](https://www.gnuradio.org/)
- [GNU Radio Documentation](https://wiki.gnuradio.org/)
- [GNU Radio Installation Guide](https://wiki.gnuradio.org/index.php/InstallingGR)
- [Kali Linux Official Documentation](https://www.kali.org/docs/)

---

<div align="center">

**Madiha Muhammad Buksh**

Diploma in Cloud Cyber Security | RQF Level 3

Al-Nafi International College

</div>
