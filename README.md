# labview-rtlsdr-fm-receiver — LabVIEW FM Radio Receiver with RTL-SDR

A software-defined wideband FM (WFM) broadcast receiver built in LabVIEW. IQ samples are acquired in real time from an RTL-SDR dongle, demodulated using the phase method, filtered, decimated to 48 kHz and played back through the computer's sound card.

## Features

- RTL-SDR control (device detection, center frequency, sample rate, AGC, tuner gain),
- live retuning from the front panel without stopping the program,
- FM demodulation by differentiating the unwrapped phase of the IQ signal,
- de-emphasis with a 50 µs time constant (European standard),
- 311-tap FIR low-pass filter loaded from a text file,
- decimation from 2.4 MS/s to 48 kHz and continuous audio playback,
- time-domain waveform and power spectrum (FFT / PSD) displays.

## Architecture

The application follows the **producer–consumer** design pattern, with a queue between the two loops:

- **Producer Loop** — configures the RTL-SDR and continuously reads blocks of raw samples (`read sync.vi`), pushing them into the queue. An event structure handles changes to the *Frequency MHz* control and retunes the tuner (`set center freq.vi`).
- **Consumer Loop** — takes blocks from the queue, demodulates them in `Demod.vi` and sends the audio to the sound card.

Decoupling the loops means acquisition never waits for processing or playback, which reduces audio dropouts.

## Signal Processing Chain

```
RTL-SDR (U8, interleaved I/Q, 2.4 MS/s)
  → U8 offset correction (−127.5)
  → split I/Q → complex samples
  → phase → phase unwrapping (Unwrap Phase)
  → phase derivative = demodulated signal
  → de-emphasis (τ = 50 µs)
  → 311-tap FIR low-pass filter
  → decimation by 50 (2.4 MS/s → 48 kHz)
  → Sound Output Write (48 kHz)
```

The FIR filter is symmetric (linear phase) with unity DC gain. Its passband extends to about 0.01 · fs, i.e. roughly 24 kHz at 2.4 MS/s — half of the 48 kHz output rate — so it acts as the anti-aliasing filter ahead of decimation. Stopband attenuation is about 75 dB.

## Repository Structure

| File | Description |
|---|---|
| `FM receiver.lvproj` | LabVIEW project — start here |
| `main.vi` | top-level VI: front panel, RTL-SDR configuration, producer and consumer loops |
| `Demod.vi` | FM demodulation, filtering, decimation, graphs and audio output |
| `de–emphasis.vi` | de-emphasis filter (inputs: time constant, sample rate) |
| `read_FIR_coefficients.vi` | loads the FIR filter coefficients from a text file |
| `params/FIR_coefficients.txt` | 311 FIR filter coefficients, one per line |
| `labview_fm_demod_albert.png` | block diagram of a reference demodulator implementation (22,050 Hz output, decimation by 13), for comparison |
| `FM receiver.aliases`, `FM receiver.lvlps` | LabVIEW project support files |

## Requirements

**Hardware**

- RTL-SDR dongle (e.g. RTL2832U + R820T/R820T2),
- antenna for the FM broadcast band (87.5–108 MHz),
- sound card / speakers.

**Software**

- LabVIEW 2025 Q1 or later (the project is saved in version 25.0), **Full** or **Professional** edition — `Unwrap Phase.vi`, `FIR Filter.vi`, `Decimate (continuous).vi` and `FFT Power Spectrum and PSD.vi` come from analysis libraries not included in the Base edition,
- the `rtlsdr.lvlib` library installed in `vi.lib\rtlsdr` (VIs: `open`, `set sample rate`, `set center freq`, `read sync`, etc.) together with `librtlsdr` (`rtlsdr.dll`),
- a WinUSB driver for the dongle (e.g. installed with Zadig) in place of the default DVB-T driver.

## Getting Started

1. Plug in the RTL-SDR and make sure the system sees it with the WinUSB driver.
2. Open `FM receiver.lvproj` in LabVIEW.
3. Set the path to the coefficients file in `read_FIR_coefficients.vi` (see below).
4. Open `main.vi`, enter the station frequency in **Frequency MHz** and set **Gain dB** or enable AGC.
5. Run the VI. The frequency can be changed while it is running.
6. Press **STOP** to finish — the program closes the device and the audio task.

If no dongle is found, the program reports the error *No RTL device detected.*

## Configuration

**FIR coefficients path.** `read_FIR_coefficients.vi` has a hard-coded path: `C:\Users\user\Desktop\Main Project\params\FIR_coefficients.txt`. On another machine, change it to the location of `params/FIR_coefficients.txt` in your clone, or select the file in the dialog LabVIEW shows when the file cannot be found.

**Custom filter.** The coefficients file is plain text: one value per line, with a dot as the decimal separator. It can be generated in MATLAB or SciPy, for example. If you change the sample rate or the decimation factor, the filter passband should extend no further than half of the new output rate.

**De-emphasis.** The default time constant is 50 µs (Europe). For reception in North America, change it to 75 µs.

## Default Parameters

| Parameter | Value |
|---|---|
| RTL-SDR sample rate | 2.4 MS/s |
| Audio output rate | 48 kHz |
| Decimation factor | 50 |
| De-emphasis time constant | 50 µs |
| FIR filter length | 311 taps |

## Author

Julita Wasilewska, B.Eng.
