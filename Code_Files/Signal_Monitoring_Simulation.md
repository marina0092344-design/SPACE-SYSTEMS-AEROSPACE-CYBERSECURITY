
# 🛰️ GNU Radio Signal Monitoring Simulation

**Project:** Space Systems & Aerospace Cybersecurity

**Presented by:** Madiha Muhammad Buksh

**Environment:** GNU Radio Companion on Kali Linux

---

## 1. Purpose

This practical demonstration uses GNU Radio Companion to generate, combine and visualize two simulated signals.

The objective is to understand basic signal monitoring, frequency spectrum analysis and the concept of unexpected signal components in satellite communication security.

This is a simplified educational simulation. Both signals are artificially generated test tones, not actual GPS or satellite signals.

---

## 2. Tools and Environment

| Component | Details |
|---|---|
| Operating System | Kali Linux |
| Software | GNU Radio Companion |
| Environment | Isolated Virtual Machine |
| Sample Rate | 32,000 samples per second |
| Signal Processing | Add Block |
| Visualization | QT GUI Frequency Sink |
| FFT Size | 1024 |

---

## 3. Configure the Sample Rate

**Action:** Add a Variable block.

### Settings

| Parameter | Value |
|---|---|
| ID | `samp_rate` |
| Value | `32000` |

### Purpose

The sample rate defines the number of signal samples processed per second.

A common sample rate is used throughout the flowgraph to maintain consistent signal processing.

---

## 4. Create the Reference Signal (Tone 1)

**Action:** Add a Signal Source block.

### Settings

| Parameter | Value |
|---|---|
| Frequency | `1000` Hz |
| Waveform | Sine |
| Sample Rate | `samp_rate` |
| Amplitude | `1` |

### Purpose

This block generates a 1 kHz reference tone.

The reference tone represents a simplified model of an expected signal in the educational simulation.

It is not an actual GPS waveform.

---

## 5. Create the Additional Signal (Tone 2)

**Action:** Add a second Signal Source block.

### Settings

| Parameter | Value |
|---|---|
| Frequency | `1200` Hz |
| Waveform | Sine |
| Sample Rate | `samp_rate` |
| Amplitude | `1` |

### Purpose

This block generates an additional tone at 1.2 kHz.

It represents an unexpected signal component in a simplified monitoring scenario used to explain the concept of spoofing.

It does not contain actual GPS navigation data.

---

## 6. Combine Both Signals

**Action:** Add an Add block.

### Connections

- Connect Signal Source 1 to the first input.
- Connect Signal Source 2 to the second input.
- Connect the combined output to the visualization block.

### Purpose

The Add block combines both signals into a single output.

The mathematical representation is:

```text
y(t) = x1(t) + x2(t)
```

Where:

- x1(t) represents the reference signal.
- x2(t) represents the additional signal.
- y(t) represents the combined output.

---

## 7. Configure the Frequency Spectrum

**Action:** Add a QT GUI Frequency Sink block.

### Settings

| Parameter | Value |
|---|---|
| FFT Size | `1024` |
| Center Frequency | `0` Hz |
| Bandwidth | `samp_rate` (32000 Hz) |

### Connection

Connect the output of the Add block to the QT GUI Frequency Sink.

Use compatible signal data types across the connected blocks.

### Purpose

The QT GUI Frequency Sink uses frequency-domain analysis to display the frequency components of the combined signal.

FFT stands for Fast Fourier Transform. It helps transform sampled signal data from the time domain into the frequency domain.

---

## 8. GNU Radio Flowgraph

```text
Variable: samp_rate = 32000

Signal Source 1
Frequency: 1000 Hz
Amplitude: 1
Waveform: Sine
        \
         \
          Add Block ---> QT GUI Frequency Sink
         /               FFT Size: 1024
        /                Bandwidth: 32000 Hz
Signal Source 2
Frequency: 1200 Hz
Amplitude: 1
Waveform: Sine
```

### Actual Simulation Screenshot

<div align="center">

<img src="../../Screenshots/Spoofing%20samulation.png" alt="GNU Radio Simulation Flowgraph" width="850">

*Figure 1: GNU Radio signal monitoring simulation.*

</div>

---

## 9. Execute the Flowgraph

1. Check all block parameters.
2. Verify that the blocks are connected correctly.
3. Validate the flowgraph.
4. Click Execute the Flowgraph.
5. Observe the QT GUI Frequency Sink window.
6. Examine the frequency components of the combined signal.

---

## 10. Frequency Spectrum Output

<div align="center">

<img src="../../Screenshots/Specturm%20analysis.png" alt="GNU Radio Frequency Spectrum Output" width="850">

*Figure 2: Frequency spectrum analysis of the simulated signals.*

</div>

### Output Analysis

| Observation | Interpretation |
|---|---|
| Reference tone at 1 kHz | First simulated signal |
| Additional tone at 1.2 kHz | Second simulated signal |
| Combined frequency spectrum | Displays frequency components of both signals |
| Equal configured amplitudes | Both signal sources have an amplitude of 1 |
| Frequency separation of 200 Hz | Difference between the two configured tones |

The two configured frequencies are close together and may appear as closely spaced peaks.

The exact appearance of the spectrum depends on the signal data type, FFT configuration and visualization settings.

Mouse cursor coordinates displayed in the spectrum window represent the pointer position. They should not be interpreted as measured signal peak values unless the pointer is positioned correctly on a peak.

---

## 11. Security Interpretation

This simulation illustrates how frequency spectrum analysis can help identify unexpected signal components.

In satellite communication security, signal monitoring can support the investigation of abnormal signal behavior.

However, frequency spectrum analysis alone cannot verify the authenticity of a satellite signal.

Additional validation and appropriate security mechanisms are required to determine whether an unexpected signal represents interference, spoofing or another condition.

---

## 12. Demonstration Limitations

- Both signals are artificially generated test tones.
- The simulation does not generate actual GPS or GNSS waveforms.
- No real satellite signal reception is performed.
- Both signals have the same configured amplitude.
- The simulation does not demonstrate a counterfeit signal overpowering a genuine GPS signal.
- A spectral peak alone does not confirm GPS spoofing.
- Cryptographic authentication of satellite telemetry is not implemented.
- This is a basic signal monitoring simulation, not a complete operational spoofing detection system.

---

## 13. Learning Outcomes

Through this practical demonstration, the following concepts are explored:

- Signal generation using GNU Radio.
- Sample rate configuration.
- Signal frequency and amplitude.
- Combining multiple signals.
- Frequency spectrum visualization.
- Basic FFT-based signal analysis.
- Identification of unexpected frequency components.
- Limitations of spectrum analysis in cybersecurity.
- Importance of signal authenticity and validation.

---

## 14. Practical Resources

| Resource | Link |
|---|---|
| Final Presentation | [Download PDF](../../presentation/space%20and%20aero%20space%20system%20cyber%20security.pdf?raw=true) |
| Demonstration Video | [View Demo Video](../../demo-video/gnu-video1%20%281%29.mp4) |
| Simulation Screenshot | [View Flowgraph](../../Screenshots/Spoofing%20samulation.png) |
| Spectrum Output | [View Spectrum](../../Screenshots/Specturm%20analysis.png) |
| Project README | [View Main README](../../README.md) |

---

## 15. References

- [GNU Radio Official Website](https://www.gnuradio.org/)
- [GNU Radio Documentation](https://wiki.gnuradio.org/)
- [GNU Radio Signal Source](https://wiki.gnuradio.org/index.php/Signal_Source)
- [GNU Radio QT GUI Frequency Sink](https://wiki.gnuradio.org/index.php/QT_GUI_Frequency_Sink)

---

## 16. Educational Disclaimer

This simulation is conducted for academic and educational purposes in an isolated software environment.

No actual GPS signals are generated or transmitted, and no real satellite communication or navigation services are intentionally interfered with.

---

<div align="center">

**Madiha Muhammad Buksh**

Diploma in Cloud Cyber Security | RQF Level 3

Al-Nafi International College

</div>
