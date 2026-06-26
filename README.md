# Magnetic Particle Imaging (MPI): Scanning Trajectory Guideline and Hardware Experimental Protocol

This repository contains two companion documents for Magnetic Particle Imaging (MPI) work: a methodological guideline for selecting and optimizing scanning trajectory parameters, and a hardware experimental protocol covering coil calibration, MPI signal acquisition, and image reconstruction.

---

## Contents

**[Part I. Methodological Guideline for the Selection and Optimization of Scanning Trajectory Parameters for Magnetic Particle Imaging and Other Scanning Systems](#part-i-methodological-guideline-for-the-selection-and-optimization-of-scanning-trajectory-parameters-for-magnetic-particle-imaging-and-other-scanning-systems)**

- [1. General Provisions](#1-general-provisions)
- [2. Theoretical Background](#2-theoretical-background)
- [3. Scanning Trajectories Considered](#3-scanning-trajectories-considered)
- [4. Selection of the Field of View (FOV)](#4-selection-of-the-field-of-view-fov)
- [5. Selection of the Frequency Ratio Coefficient](#5-selection-of-the-frequency-ratio-coefficient)
- [6. Scanning Frequency Configuration](#6-scanning-frequency-configuration)
- [7. Configuration of Scan Repetitions](#7-configuration-of-scan-repetitions)
- [8. Trajectory Selection According to Imaging Objectives](#8-trajectory-selection-according-to-imaging-objectives)
- [9. System Configuration Procedure](#9-system-configuration-procedure)
- [10. Final Recommendations](#10-final-recommendations)

**[Part II. Hardware Experimental Protocol for Magnetic Particle Imaging (MPI)](#part-ii-hardware-experimental-protocol-for-magnetic-particle-imaging-mpi)**

- [1. Objective and Scope](#1-objective-and-scope)
- [2. MPI Hardware System Overview](#2-mpi-hardware-system-overview)
- [3. Coil Specifications](#3-coil-specifications)
- [4. Pre-Experiment Preparation](#4-pre-experiment-preparation)
- [5. Experiment 1: Excitation Coil Calibration](#5-experiment-1-excitation-coil-calibration)
- [6. Experiment 2: Drive Coil x-Axis Calibration](#6-experiment-2-drive-coil-x-axis-calibration)
- [7. Experiment 3: Drive Coil z-Axis Calibration](#7-experiment-3-drive-coil-z-axis-calibration)
- [8. Experiment 4: Receive Coil and Cancellation Coil Adjustment](#8-experiment-4-receive-coil-and-cancellation-coil-adjustment)
- [9. Experiment 5: Signal Processing and MPI Reconstruction](#9-experiment-5-signal-processing-and-mpi-reconstruction)
- [10. Experiment 6: MPI Signal Acquisition with Nanoparticles](#10-experiment-6-mpi-signal-acquisition-with-nanoparticles)
- [11. Experiment 7: Comparison between Simulation and Hardware Measurement](#11-experiment-7-comparison-between-simulation-and-hardware-measurement)
- [12. Acceptance Criteria](#12-acceptance-criteria)
- [13. Troubleshooting Guide](#13-troubleshooting-guide)
- [14. Final Experimental Checklist](#14-final-experimental-checklist)
- [15. Conclusion](#15-conclusion)

---

# Part I. Methodological Guideline for the Selection and Optimization of Scanning Trajectory Parameters for Magnetic Particle Imaging and Other Scanning Systems

## 1. General Provisions

### 1.1 Purpose of the Guideline

This methodological guideline has been developed to assist in the selection, configuration, and optimization of scanning trajectory parameters for Magnetic Particle Imaging (MPI) systems, as well as other scanning platforms that employ point- or line-based scanning trajectories, including:

- Magnetic Particle Imaging (MPI);
- Atomic Force Microscopy (AFM);
- MEMS-based scanning systems;
- Laser scanning systems;
- LiDAR systems;
- Optical imaging systems;
- Robotic mapping and navigation systems.

The guideline is intended for researchers, engineers, and developers working with scanning and imaging technologies.

## 2. Theoretical Background

The quality of a reconstructed image is determined by several key factors:

- scanning trajectory type;
- pixel size;
- spatial resolution;
- scanning time;
- uniformity of Field-of-View (FOV) coverage;
- dwell time spent by the scanning point within each pixel.

When designing a scanning system, a balance must be achieved among:

- image quality;
- scanning speed;
- computational cost;
- hardware complexity.

## 3. Scanning Trajectories Considered

This guideline evaluates four commonly used scanning trajectories.

### 3.1 Bidirectional Cartesian (BC)

The scanning process follows a raster-like pattern using consecutive horizontal lines.

#### Advantages

- Simple implementation;
- High operational stability;
- Minimal control-system requirements.

#### Limitations

- Lower sampling density;
- Larger effective pixel size;
- Possible information gaps between adjacent scan lines.

#### Recommended Applications

- Rapid image acquisition;
- Preliminary scanning;
- Real-time imaging systems.

### 3.2 Triangular Lissajous (TL)

The trajectory is generated using two triangular waveforms with different frequencies.

#### Advantages

- Most uniform coverage of the FOV;
- Consistent sampling density throughout the image;
- Uniform error distribution.

#### Limitations

- Reconstruction quality is slightly lower than that of the optimized sinusoidal trajectory.

#### Recommended Applications

- Precision measurements;
- System calibration;
- Metrological applications.

### 3.3 Sinusoidal Lissajous (SL)

The trajectory is generated using two sinusoidal signals with different frequencies.

#### Advantages

- Provides the highest image reconstruction quality;
- High structural similarity to the original object;
- Excellent robustness against noise.

#### Limitations

- Non-uniform point density across the FOV;
- Higher sampling density near boundaries.

#### Recommended Applications

- Medical imaging;
- Magnetic Particle Imaging;
- Vascular imaging;
- Cancer diagnostics.

### 3.4 Radial Lissajous (RL)

The trajectory consists of radial scanning paths intersecting at the center.

#### Advantages

- Highest point density;
- Smallest calculated pixel size.

#### Limitations

- Incomplete coverage of the FOV;
- Missing information in corner regions;
- Inferior image reconstruction quality.

#### Recommended Applications

Use is generally not recommended for biomedical imaging applications.

## 4. Selection of the Field of View (FOV)

### 4.1 Determining the FOV Size

Before configuring scanning parameters, the dimensions of the target imaging region must be defined.

Recommended categories:

| **Imaging Task** | **Typical FOV Size** |
| --- | --- |
| Small Objects | Up to 20 mm |
| Medium Objects | 20–50 mm |
| Large Objects | Above 50 mm |

### 4.2 Resolution Scaling

The study demonstrated that the ratio between pixel size and FOV size is scale-invariant.

This implies that:

- maintaining the same frequency ratio coefficient (N) preserves the relative image resolution;
- parameters optimized for small FOVs can be scaled to larger FOVs without changing the underlying scanning behavior.

## 5. Selection of the Frequency Ratio Coefficient

### 5.1 Purpose of the Frequency Ratio Coefficient

The coefficient N defines the ratio between the driving frequencies along the X and Y axes and directly influences:

- trajectory density;
- pixel size;
- spatial resolution;
- time required to complete one scan.

### 5.2 Recommended Value

Based on the results of this study, the optimal value is:

N = 100

This value provides:

- high scanning density;
- minimal aliasing;
- excellent image reconstruction quality;
- acceptable computational requirements.

## 6. Scanning Frequency Configuration

### 6.1 Standard Operating Mode

The commonly used excitation frequency is:

f = 25 kHz

This frequency is widely adopted in existing MPI systems.

### 6.2 Recommended Operating Mode

The study demonstrated that increasing scanning time by reducing the scanning frequency significantly improves image quality.

Recommended value:

f = 12.5 kHz

Benefits include:

- longer pixel dwell time;
- improved signal-to-noise ratio;
- higher PSNR and SSIM values;
- lower reconstruction error.

### 6.3 Limitations

Reducing the frequency below 12.5 kHz increases acquisition time without producing substantial improvements in image quality.

Therefore, frequencies such as:

- 6.25 kHz;
- 3.125 kHz;

are generally not recommended for practical operation.

## 7. Configuration of Scan Repetitions

The number of repetitions corresponds to the number of complete trajectory cycles performed during image acquisition.

The following cases were investigated:

- 1 repetition;
- 2 repetitions;
- 4 repetitions;
- 8 repetitions.

### Recommendation

Use:

1 repetition

The results indicate that increasing the number of repetitions provides negligible improvement in reconstruction quality while significantly increasing total acquisition time.

## 8. Trajectory Selection According to Imaging Objectives

### Medical Imaging

Recommended trajectory:

Sinusoidal Lissajous (SL)

Parameters:

- N = 100;
- f = 12.5 kHz;
- 1 repetition.

### Vascular Imaging

Recommended trajectory:

Sinusoidal Lissajous (SL)

Parameters:

- N = 100;
- f = 12.5 kHz.

### Cancer Imaging and Diagnostics

Recommended trajectory:

Sinusoidal Lissajous (SL)

Parameters:

- N = 100;
- f = 12.5 kHz.

### System Calibration

Recommended trajectory:

Triangular Lissajous (TL)

Parameters:

- N = 100;
- f = 25 kHz.

### MEMS and AFM Applications

Recommended trajectory:

Triangular Lissajous (TL)

Parameters:

- N = 100;
- f = 25 kHz.

### High-Speed Scanning

Recommended trajectory:

Triangular Lissajous (TL)

Parameters:

- N = 100;
- f = 25 kHz.

## 9. System Configuration Procedure

### Step 1

Determine the dimensions of the Field of View (FOV).

### Step 2

Define the imaging objective and application requirements.

### Step 3

Set the frequency ratio coefficient:

N = 100

### Step 4

Select the appropriate scanning trajectory:

- SL for maximum image quality;
- TL for maximum uniformity;

### Step 5

Set the operating frequency:

12.5 kHz for high-accuracy image reconstruction.

### Step 6

Set the number of repetitions:

1 repetition

### Step 7

Perform a test scan and evaluate reconstruction quality using:

- Peak Signal-to-Noise Ratio (PSNR);
- Structural Similarity Index Measure (SSIM);
- Normalized Root Mean Square Error (NRMSE);
- Normalized Sum of Squared Error (NSSE).

## 10. Final Recommendations

For most Magnetic Particle Imaging applications, the following configuration is recommended:

- Trajectory: Sinusoidal Lissajous (SL);
- Frequency Ratio Coefficient: N = 100;
- Excitation Frequency: 12.5 kHz;
- Number of Repetitions: 1;
- Field of View: rectangular or square.

This configuration provides the optimal balance among spatial resolution, image reconstruction quality, acquisition time, and computational efficiency. It is therefore recommended as the default operating mode for modern MPI systems and can serve as a reference configuration for other trajectory-based scanning applications.

---

# Part II. Hardware Experimental Protocol for Magnetic Particle Imaging (MPI)

*Step-by-Step Procedure for Coil Calibration, MPI Signal Acquisition, and Image Reconstruction*

Prepared based on the provided MPI hardware presentation and experimental setup.

| **Item** | **Information** |
| --- | --- |
| Document type | Experimental protocol |
| System | Magnetic Particle Imaging hardware prototype |
| Main focus | Hardware preparation, coil calibration, MPI signal acquisition, and reconstruction |
| Software environment | MATLAB and/or LabVIEW |
| Data acquisition | Oscilloscope and/or PXI/DAQ system |
| Status of missing values | Frequency, sampling rate, nanoparticle type/concentration, filter settings, and measurement duration should be completed after laboratory confirmation. |

> **Important note on unspecified parameters.** Several practical parameters were not fully specified in the provided presentation, including excitation frequency, drive frequency, DAQ sampling rate, nanoparticle concentration, measurement duration, and filter cut-off frequencies. In this protocol, these fields are marked as "To be filled" and should be completed using the actual laboratory settings before formal submission or publication.

## 1. Objective and Scope

The objective of this protocol is to describe a detailed experimental procedure for operating and validating a hardware Magnetic Particle Imaging (MPI) prototype. The protocol covers system preparation, safety checking, excitation coil calibration, drive coil calibration along the x- and z-axes, receive coil and cancellation coil adjustment, background measurement, nanoparticle signal acquisition, data processing, and preliminary MPI image reconstruction.

The procedure is intended for laboratory-scale MPI hardware validation. It can be used as a standard experimental guide for reporting coil performance, signal quality, and reconstruction feasibility.

- Verify that the excitation coil can generate the required excitation magnetic field.
- Verify that the drive coils can generate the target scanning magnetic field.
- Minimize direct feedthrough from the excitation field using the cancellation coil.
- Acquire background and nanoparticle MPI signals under repeatable conditions.
- Process measured signals using filtering, background subtraction, and harmonic analysis.
- Reconstruct preliminary 1D or 2D MPI images and compare them with MATLAB simulation results.

## 2. MPI Hardware System Overview

The hardware MPI system contains magnetic field generation units, receive signal detection units, signal conditioning electronics, data acquisition hardware, and reconstruction software. The general operation sequence is as follows: the excitation coil excites the magnetic nanoparticles, the drive coil changes the field-free region or scanning position, the receive coil detects the nonlinear magnetization response of the nanoparticles, and the measured signal is processed to reconstruct the MPI signal distribution.

<p align="center">
  <img src="images/figure-01.png" alt="Figure 1" width="80%">
</p>
<p align="center"><sub>Figure 1</sub></p>

### 2.1 Main Hardware Components

| **Component** | **Function in the MPI System** |
| --- | --- |
| Excitation coil | Generates the alternating excitation magnetic field that drives the nonlinear response of SPIONs. |
| Drive coil, x-axis | Generates the scanning magnetic field along the x-axis. |
| Drive coil, z-axis | Generates the scanning magnetic field along the z-axis. |
| Receive coil | Detects the voltage induced by the nonlinear magnetization response of nanoparticles. |
| Cancellation coil | Reduces direct inductive coupling from the excitation field into the receive coil. |
| Permanent magnets | Generate a background gradient field and help form the field-free point/region. |
| Function generator | Provides sinusoidal or scanning excitation signals. |
| Power amplifier | Amplifies the function generator signal to supply sufficient current to the coils. |
| Oscilloscope | Displays and checks time-domain voltage signals during measurement. |
| PXI/DAQ system | Records measured signals for digital processing. |
| Filter circuit | Removes unwanted noise and frequency components before acquisition. |
| MATLAB/LabVIEW | Performs visualization, signal processing, and reconstruction. |

### 2.2 General Signal Flow

**Step 1. **The function generator produces the excitation or drive waveform.

**Step 2. **The waveform is amplified by the power amplifier.

**Step 3. **The amplified current is supplied to the selected excitation or drive coil.

**Step 4. **The magnetic nanoparticles respond nonlinearly to the excitation magnetic field.

**Step 5. **The receive coil detects the induced voltage signal.

**Step 6. **The cancellation coil is adjusted to reduce direct feedthrough.

**Step 7. **The signal passes through the filter circuit.

**Step 8. **The oscilloscope or DAQ/PXI system records the signal.

**Step 9. **The data are exported to MATLAB or LabVIEW for processing and reconstruction.

## 3. Coil Specifications

The coil specifications used in this protocol follow the MPI hardware presentation. The design specifications and experimental test parameters are listed separately because some prototype coils were tested with slightly different dimensions and number of turns.

### 3.1 Design Specifications

| **Coil** | **Turns** | **Inner Diameter** | **Outer Diameter / Structure** | **Coil Length** | **Wire** |
| --- | --- | --- | --- | --- | --- |
| Drive coil, x-axis | 300 | 0.060 m | 0.190 m | 0.110 m | Litz wire |
| Drive coil, z-axis | 260 | 0.040 m | 0.126 m | 0.030 m | Litz wire |
| Receive coil | 400 | 0.042 m | Single layer | 0.060 m | Litz wire |
| Cancellation coil | 200 | 0.042 m | Single layer | 0.015 m | Litz wire |
| Excitation coil | 44 | 0.050 m | Single layer | 0.110 m | Litz wire |

### 3.2 Experimental Test Parameters

| **Tested coil** | **Experimental parameters** | **Target / measured result** |
| --- | --- | --- |
| Excitation coil | Length = 100 mm; turns = 60; current = 10 A; inner diameter/FOV = 40 mm. | Maximum measured magnetic field: approximately 3 mT. |
| Drive coil, x-axis | Length = 100 mm; turns = 400; current = 6.5 A; inner diameter/FOV = 40 mm. | Target magnetic field: approximately 25 mT. |
| Drive coil, z-axis | Length = 30 mm; turns = 285; current = 5 A; resistance = 938.80 mOhm; inductance = 4.24 mH; inner diameter/FOV = 40 mm. | Target magnetic field: approximately 25 mT. |

## 4. Pre-Experiment Preparation

### 4.1 Laboratory Safety Check

Before energizing any coil, the laboratory area and electrical connections must be inspected carefully. The MPI prototype uses high-current coils and permanent magnets; therefore, safety and thermal monitoring are essential.

**Step 1. **Clear the workspace and remove unnecessary metallic objects near the permanent magnets.

**Step 2. **Fix the MPI coil assembly on a stable optical table or laboratory bench.

**Step 3. **Check all cables for insulation damage, loose contacts, or exposed conductors.

**Step 4. **Confirm that the emergency power-off option is available and accessible.

**Step 5. **Keep magnetic storage devices and sensitive electronics away from the magnets.

**Step 6. **Verify that all instruments share a safe grounding configuration to reduce ground-loop noise.

**Step 7. **Confirm that the coil temperature is at room temperature before starting the experiment.

**Step 8. **Operate the amplifier at low output first, then increase current gradually.

**Step 9. **Stop the experiment immediately if abnormal heating, odor, vibration, or unstable current is observed.

### 4.2 Instrument Check

| **Instrument** | **Check before use** |
| --- | --- |
| Function generator | Confirm waveform type, frequency, amplitude, offset, and output channel. Start with low amplitude. |
| Power amplifier | Confirm input/output connections, current limit, load compatibility, and cooling condition. |
| Oscilloscope | Check probe attenuation, voltage scale, time scale, trigger source, and coupling mode. |
| Gauss meter | Zero the probe if required and confirm probe orientation with respect to the measured axis. |
| DAQ/PXI system | Check input channel, voltage range, sampling rate, acquisition duration, and file-saving path. |
| Filter circuit | Confirm filter type, cut-off frequency, gain, and power supply. |
| Computer | Open MATLAB/LabVIEW acquisition program and confirm that acquired data can be saved. |

### 4.3 Required Experimental Records

- Date, operator name, and sample ID.
- Coil type, number of turns, geometry, and axis of operation.
- Current, voltage, waveform type, and frequency for each coil.
- Magnetic field amplitude measured by the Gauss meter.
- DAQ sampling rate and acquisition duration.
- Filter type, cut-off frequency, and gain.
- Nanoparticle type, concentration, sample volume, and sample position.
- Temperature before and after each measurement.
- Raw file name and processed file name.

## 5. Experiment 1: Excitation Coil Calibration

### 5.1 Purpose

The purpose of this experiment is to verify the magnetic field generated by the excitation coil. The excitation field is responsible for exciting the magnetic nanoparticles and producing the nonlinear magnetization response required for MPI signal detection.

### 5.2 Connection Setup

Connect the system as follows: Function generator -> Power amplifier -> Excitation coil. Place the Gauss meter probe at the center of the field of view (FOV). The probe must be aligned with the main magnetic field direction of the excitation coil.

### 5.3 Step-by-Step Procedure

**Step 1. **Place the excitation coil on the experimental platform and fix it mechanically.

**Step 2. **Measure and record the coil resistance if a multimeter is available.

**Step 3. **Place the Gauss meter probe at the geometric center of the FOV.

**Step 4. **Align the Gauss meter probe with the expected excitation field direction.

**Step 5. **Connect the function generator output to the power amplifier input.

**Step 6. **Connect the power amplifier output to the excitation coil terminals.

**Step 7. **Set the function generator waveform to sinusoidal excitation.

**Step 8. **Set the excitation frequency to the laboratory value. If not confirmed, record it as "To be filled".

**Step 9. **Set the initial signal amplitude to a low value.

**Step 10. **Turn on the function generator and then turn on the amplifier.

**Step 11. **Increase the current gradually while monitoring the Gauss meter reading.

**Step 12. **Record magnetic field amplitude at several current levels.

**Step 13. **Increase the current up to 10 A if the coil temperature remains safe.

**Step 14. **Measure the maximum magnetic field at the center of the FOV.

**Step 15. **Record whether the measured field is approximately 3 mT.

**Step 16. **Turn off the amplifier first, then turn off the function generator.

**Step 17. **Record the final coil temperature and wait until the coil cools if necessary.

<p align="center">
  <img src="images/figure-02.png" alt="Figure 2" width="80%">
</p>
<p align="center"><sub>Figure 2</sub></p>

<p align="center">
  <img src="images/figure-03.png" alt="Figure 3" width="80%">
</p>
<p align="center"><sub>Figure 3</sub></p>

### 5.4 Data Table

| **Trial** | **Current I (A)** | **Voltage (V)** | **Frequency (Hz)** | **Measured Field (mT)** | **Coil Temperature** | **Notes** |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 |  | To be filled |  |  | Low-current check |
| 2 | 2 |  | To be filled |  |  |  |
| 3 | 4 |  | To be filled |  |  |  |
| 4 | 6 |  | To be filled |  |  |  |
| 5 | 8 |  | To be filled |  |  |  |
| 6 | 10 |  | To be filled | Approximately 3 mT expected |  | Target test point |

### 5.5 Expected Result

The measured excitation field should increase with the applied current within the linear operating range of the coil. With the tested configuration, the magnetic field should reach approximately 3 mT at 10 A. If the measured value is much lower, check the probe orientation, current level, cable contact, amplifier output limit, and coil geometry.

## 6. Experiment 2: Drive Coil x-Axis Calibration

### 6.1 Purpose

The purpose of this experiment is to verify the magnetic field generated by the x-axis drive coil. The drive field is used to scan the sensitive MPI region along the x-direction.

### 6.2 Connection Setup

Connect the system as follows: Function generator -> Power amplifier -> Drive coil x-axis. Place the Gauss meter probe at the FOV center and align it with the x-axis.

### 6.3 Step-by-Step Procedure

**Step 1. **Mount the x-axis drive coil in the MPI system and ensure that its axis is correctly aligned.

**Step 2. **Check the coil terminal connections and confirm that no cable is loose.

**Step 3. **Place the Gauss meter probe at the FOV center.

**Step 4. **Align the probe along the x-axis field direction.

**Step 5. **Connect the function generator to the power amplifier input.

**Step 6. **Connect the amplifier output to the x-axis drive coil.

**Step 7. **Set the waveform to the required drive waveform, typically sinusoidal for field calibration.

**Step 8. **Set the drive frequency to the laboratory value and record it.

**Step 9. **Start from a low current and gradually increase the amplifier output.

**Step 10. **Measure the x-axis magnetic field at each current level.

**Step 11. **Increase the current up to 6.5 A if the coil temperature remains acceptable.

**Step 12. **Record the magnetic field at 6.5 A and compare it with the target of approximately 25 mT.

**Step 13. **Repeat the measurement at least three times to check repeatability.

**Step 14. **Turn off the amplifier and function generator.

**Step 15. **Record coil temperature and experimental notes.

<p align="center">
  <img src="images/figure-04.png" alt="Figure 4" width="80%">
</p>
<p align="center"><sub>Figure 4</sub></p>

<p align="center">
  <img src="images/figure-05.png" alt="Figure 5" width="80%">
</p>
<p align="center"><sub>Figure 5</sub></p>

### 6.4 Data Table

| **Trial** | **Current I (A)** | **Voltage (V)** | **Drive Frequency (Hz)** | **Measured Bx (mT)** | **Deviation from 25 mT** | **Notes** |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 |  | To be filled |  |  | Low-current check |
| 2 | 2 |  | To be filled |  |  |  |
| 3 | 4 |  | To be filled |  |  |  |
| 4 | 6.5 |  | To be filled | Approximately 25 mT expected |  | Target test point |
| 5 | 6.5 |  | To be filled |  |  | Repeatability check |
| 6 | 6.5 |  | To be filled |  |  | Repeatability check |

### 6.5 Expected Result

The x-axis drive coil should generate a magnetic field close to 25 mT at 6.5 A. If the measured field is lower than expected, verify the actual current, coil orientation, Gauss meter probe position, amplifier current limit, and cable resistance.

## 7. Experiment 3: Drive Coil z-Axis Calibration

### 7.1 Purpose

The purpose of this experiment is to verify the z-axis drive coil field. This coil has an experimentally measured resistance of 938.80 mOhm and inductance of 4.24 mH. Because the coil is inductive, the amplifier capability and frequency response should be checked carefully.

### 7.2 Connection Setup

Connect the system as follows: Function generator -> Power amplifier -> Drive coil z-axis. Place the Gauss meter probe at the FOV center and align it with the z-axis.

### 7.3 Step-by-Step Procedure

**Step 1. **Mount the z-axis drive coil in the MPI system.

**Step 2. **Record the coil resistance and inductance before testing.

**Step 3. **Place the Gauss meter probe at the FOV center.

**Step 4. **Align the probe with the z-axis field direction.

**Step 5. **Connect the function generator output to the amplifier input.

**Step 6. **Connect the amplifier output to the z-axis drive coil.

**Step 7. **Set the waveform to sinusoidal drive for calibration.

**Step 8. **Set the drive frequency to the laboratory value and record it.

**Step 9. **Start with a low current to confirm safe operation.

**Step 10. **Increase the current step by step while monitoring the magnetic field and temperature.

**Step 11. **Measure the z-axis magnetic field at each current level.

**Step 12. **Increase the current up to 5 A if the coil remains thermally stable.

**Step 13. **Record the magnetic field at 5 A and compare it with the target of approximately 25 mT.

**Step 14. **Repeat the target measurement at least three times.

**Step 15. **Turn off the amplifier and function generator.

**Step 16. **Record final temperature and wait for cooling if needed.

<p align="center">
  <img src="images/figure-06.png" alt="Figure 6" width="80%">
</p>
<p align="center"><sub>Figure 6</sub></p>

<p align="center">
  <img src="images/figure-07.png" alt="Figure 7" width="80%">
</p>
<p align="center"><sub>Figure 7</sub></p>

### 7.4 Data Table

| **Trial** | **Current I (A)** | **Voltage (V)** | **Drive Frequency (Hz)** | **Measured Bz (mT)** | **R (mOhm)** | **L (mH)** | **Notes** |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 |  | To be filled |  | 938.80 | 4.24 | Low-current check |
| 2 | 2 |  | To be filled |  | 938.80 | 4.24 |  |
| 3 | 3 |  | To be filled |  | 938.80 | 4.24 |  |
| 4 | 5 |  | To be filled | Approximately 25 mT expected | 938.80 | 4.24 | Target test point |
| 5 | 5 |  | To be filled |  | 938.80 | 4.24 | Repeatability check |
| 6 | 5 |  | To be filled |  | 938.80 | 4.24 | Repeatability check |

### 7.5 Expected Result

The z-axis drive coil should generate a magnetic field close to 25 mT at 5 A. If the target field cannot be reached, verify whether the amplifier can supply the required current to an inductive load at the selected frequency.

## 8. Experiment 4: Receive Coil and Cancellation Coil Adjustment

### 8.1 Purpose

The receive coil should detect the nanoparticle MPI signal, but direct coupling from the excitation coil can produce a large unwanted signal. The cancellation coil is adjusted to reduce this direct feedthrough before nanoparticle measurements are performed.

### 8.2 Connection Setup

Connect the excitation coil to the amplifier. Connect the receive coil output to the filter circuit and then to the oscilloscope or DAQ. Place the cancellation coil coaxially or near the receive coil according to the hardware design.

### 8.3 Step-by-Step Procedure

**Step 1. **Remove all nanoparticle samples from the FOV.

**Step 2. **Place the receive coil in its measurement position.

**Step 3. **Place the cancellation coil close to the receive coil and align it with the same axis.

**Step 4. **Connect the receive coil output to the filter circuit or directly to the oscilloscope for initial observation.

**Step 5. **Apply the excitation signal to the excitation coil using the same amplitude and frequency planned for MPI measurement.

**Step 6. **Observe the induced voltage on the receive coil with no sample present.

**Step 7. **Record the initial background/feedthrough amplitude.

**Step 8. **Adjust the position of the cancellation coil slightly along the coil axis.

**Step 9. **Observe whether the background amplitude decreases.

**Step 10. **If needed, reverse the cancellation coil polarity and observe the change in signal amplitude.

**Step 11. **Continue adjusting until the feedthrough signal reaches a minimum.

**Step 12. **Fix the cancellation coil mechanically at the optimized position.

**Step 13. **Save or record the optimized background signal.

**Step 14. **Do not change the receive or cancellation coil position after optimization unless calibration is repeated.

<p align="center">
  <img src="images/figure-08.png" alt="Figure 8" width="80%">
</p>
<p align="center"><sub>Figure 8</sub></p>

<p align="center">
  <img src="images/figure-09.png" alt="Figure 9" width="80%">
</p>
<p align="center"><sub>Figure 9</sub></p>

<p align="center">
  <img src="images/figure-10.png" alt="Figure 10" width="80%">
</p>
<p align="center"><sub>Figure 10</sub></p>

### 8.4 Data Table

| **Trial** | **Cancellation Coil Position** | **Polarity** | **Background Amplitude** | **Reduction (%)** | **Notes** |
| --- | --- | --- | --- | --- | --- |
| 1 | Initial position | Normal |  |  | Reference background |
| 2 | +1 mm shift | Normal |  |  |  |
| 3 | -1 mm shift | Normal |  |  |  |
| 4 | Initial position | Reversed |  |  | Polarity check |
| 5 | Optimized position | Best polarity | Minimum expected |  | Use this position for MPI measurement |

### 8.5 Expected Result

The cancellation coil should significantly reduce the direct excitation feedthrough measured by the receive coil. A smaller background signal improves the detectability of the nanoparticle MPI response after background subtraction.

## 9. Experiment 5: Signal Processing and MPI Reconstruction

### 9.1 Purpose

The measured receive coil voltage contains the desired nanoparticle signal and unwanted components. Signal processing is required to remove offset, reduce noise, subtract background, and extract the MPI-relevant nonlinear response.

### 9.2 Step-by-Step Signal Processing Procedure

**Step 1. **Import the raw background signal and raw sample signal into MATLAB or LabVIEW.

**Step 2. **Check whether both signals have the same sampling rate and length.

**Step 3. **If necessary, trim the signals to the same time window.

**Step 4. **Remove the DC offset from each signal by subtracting its mean value.

**Step 5. **Apply the selected filter to remove unwanted low-frequency or high-frequency noise.

**Step 6. **Perform background subtraction using the equation: x_MPI(t) = x_sample(t) - x_background(t).

**Step 7. **Plot the raw sample signal, background signal, and background-subtracted signal in the time domain.

**Step 8. **Apply FFT to inspect the frequency-domain response.

**Step 9. **Identify harmonic components related to the nonlinear nanoparticle magnetization.

**Step 10. **Extract a quantitative feature such as peak-to-peak amplitude, RMS value, or selected harmonic amplitude.

**Step 11. **Assign the extracted feature to the corresponding spatial position.

**Step 12. **Generate the MPI intensity profile or reconstructed image.

**Step 13. **Compare the reconstructed profile with the known sample position and MATLAB simulation.

<p align="center">
  <img src="images/figure-11.png" alt="Figure 11" width="80%">
</p>
<p align="center"><sub>Figure 11</sub></p>

### 9.3 Recommended Processing Equations

DC offset correction:

x_corrected(t) = x_raw(t) - mean(x_raw)

Background subtraction:

x_MPI(t) = x_sample(t) - x_background(t)

Position error:

Position error = |x_reconstructed - x_actual|

Relative amplitude error:

Amplitude error (%) = |A_measured - A_simulated| / A_simulated x 100%

### 9.4 Processing Parameter Table

| **Parameter** | **Value** |
| --- | --- |
| Sampling rate | 200Ms |
| Measurement duration | 100 |
| Excitation frequency | 20kHz |
| Drive frequency | 25Hz |
| Filter type | Low-pass |
| Filter cut-off frequency | 25kHz |
| Feature used for reconstruction | Peak-to-peak / RMS / harmonic amplitude |
| Software | MATLAB and/or LabVIEW |

## 10. Experiment 6: MPI Signal Acquisition with Nanoparticles

### 10.1 Purpose

The purpose of this experiment is to acquire the real MPI signal generated by nanoparticles under excitation and drive fields. The measurement must be performed using the same hardware settings as the background measurement so that background subtraction is valid.

### 10.2 Connection Setup

The connection is as follows: Function generator -> Power amplifier -> Excitation coil; function generator or DAQ output -> amplifier -> drive coil; receive coil -> filter circuit -> oscilloscope and/or PXI/DAQ -> computer.

### 10.3 Step-by-Step Procedure

**Step 1. **Place the nanoparticle sample at the defined position in the FOV.

**Step 2. **Confirm that the receive coil and cancellation coil remain fixed at the optimized positions.

**Step 3. **Load the same excitation and drive settings used for the background measurement.

**Step 4. **Turn on the function generator for the excitation coil.

**Step 5. **Turn on the excitation amplifier and increase the output gradually to the target current.

**Step 6. **Turn on the drive field if the experiment requires scanning.

**Step 7. **Observe the receive coil signal on the oscilloscope.

**Step 8. **Adjust the oscilloscope voltage scale to avoid clipping.

**Step 9. **Confirm that the measured signal is stable over multiple excitation cycles.

**Step 10. **Start the DAQ/PXI acquisition.

**Step 11. **Record the MPI signal for the selected duration.

**Step 12. **Save the raw sample signal using a file name that includes sample ID, position, and trial number.

**Step 13. **Repeat the measurement at least three times at the same sample position.

**Step 14. **If a spatial scan is required, move the sample or adjust the drive field to the next position.

**Step 15. **Repeat the acquisition at each scan position.

**Step 16. **Turn off the drive field after measurement.

**Step 17. **Turn off the excitation field.

**Step 18. **Record coil temperature and any abnormal observations.

<p align="center">
  <img src="images/figure-12.png" alt="Figure 12" width="80%">
</p>
<p align="center"><sub>Figure 12</sub></p>

### 10.4 MPI Signal Acquisition Record

| **Trial** | **Sample ID** | **Sample Position** | **Excitation Current** | **Drive X Current** | **Drive Z Current** | **Sampling Rate** | **File Name** |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | S1 | Center | 2A | 5A | 5A | 200Ms | S1_center_trial01 |
| 2 | S1 | Center | 3A | 7A | 7A | 200Ms | S1_center_trial02 |
| 3 | S1 | Center | 4A | 8A | 8A | 200Ms | S1_center_trial03 |
| 4 | S1 | x = +1 mm | 5A | 10A | 10A | 200Ms | S1_xplus1_trial01 |
| 5 | S1 | x = -1 mm | 5A | 10A | 10A | 200Ms | S1_xminus1_trial01 |

### 10.5 Expected Result

The signal measured with the nanoparticle sample should differ from the background signal. After background subtraction, the remaining signal should contain the nanoparticle MPI response. If the signal with sample is nearly identical to the background, check nanoparticle concentration, sample position, excitation field amplitude, receive coil sensitivity, and filter settings.

## 11. Experiment 7: Comparison between Simulation and Hardware Measurement

### 11.1 Purpose

The purpose of this comparison is to evaluate whether the hardware MPI measurement agrees with the simulated MPI response. This comparison helps validate the prototype and identify sources of mismatch such as coil misalignment, insufficient field amplitude, noise, or reconstruction error.

### 11.2 Step-by-Step Comparison Procedure

**Step 1. **Export the simulated MPI signal or reconstructed MPI image from MATLAB.

**Step 2. **Export the processed experimental MPI signal or reconstructed image from LabVIEW or MATLAB.

**Step 3. **Normalize the simulated and experimental data if their absolute amplitudes are not directly comparable.

**Step 4. **Compare the time-domain signal shape if the same excitation settings are used.

**Step 5. **Compare the frequency spectra using FFT.

**Step 6. **Compare the reconstructed peak position.

**Step 7. **Compare the peak width or full width at half maximum if available.

**Step 8. **Calculate position error between the known sample position and reconstructed position.

**Step 9. **Calculate relative amplitude error if simulation amplitude is available.

**Step 10. **Summarize whether the measured result is consistent with the simulation trend.

<p align="center">
  <img src="images/figure-13.png" alt="Figure 13" width="80%">
</p>
<p align="center"><sub>Figure 13</sub></p>

### 11.3 Comparison Table

| **Metric** | **Simulation Result** | **Experimental Result** | **Difference / Error** | **Interpretation** |
| --- | --- | --- | --- | --- |
| Peak position | center | center |  | Should match known sample position |
| Peak amplitude | 15mV | 15mV |  | May differ due to hardware gain and filter response |
| Main harmonic component | no | 3th |  | Related to nonlinear nanoparticle response |
| Noise level | No | High |  | Should be lower after filtering and cancellation |

## 12. Acceptance Criteria

The MPI hardware system can be considered ready for preliminary nanoparticle imaging experiments when the following criteria are satisfied:

- The excitation coil generates approximately 3 mT at 10 A under the tested configuration.
- The x-axis drive coil generates a magnetic field close to 25 mT at 6.5 A.
- The z-axis drive coil generates a magnetic field close to 25 mT at 5 A.
- The receive coil signal is stable and does not saturate the oscilloscope or DAQ input.
- The cancellation coil reduces the direct feedthrough signal noticeably.
- The background signal is repeatable over multiple trials.
- The nanoparticle signal is distinguishable from the background signal.
- After background subtraction, the MPI signal contains a measurable nonlinear response.
- The reconstructed MPI intensity peak appears near the known sample position.
- The coils do not overheat during the selected measurement duration.

## 13. Troubleshooting Guide

| **Problem** | **Possible Cause** | **Recommended Action** |
| --- | --- | --- |
| Target magnetic field is not reached | Actual current is lower than expected; Gauss meter probe is misaligned; amplifier current limit is active; cable contact is poor. | Measure actual current, check probe direction, inspect amplifier settings, and verify coil wiring. |
| Receive signal is very large without sample | Strong direct feedthrough from excitation coil; cancellation coil not optimized; poor grounding. | Re-adjust cancellation coil, reverse polarity if needed, improve grounding, and repeat background measurement. |
| No visible difference between sample and background | Nanoparticle concentration is too low; sample is outside FOV; excitation field is too weak; filter settings remove useful signal. | Check sample concentration and position, verify excitation field, and inspect raw spectrum before filtering. |
| Signal is noisy | Environmental electromagnetic noise; unshielded signal wires; ground loop; amplifier noise. | Use shielded cables, shorten receive wires, separate power and signal cables, and check grounding. |
| Signal is clipped | Oscilloscope or DAQ voltage range is too small; amplifier output is too high. | Increase voltage range, reduce gain, or reduce excitation amplitude. |
| Coil temperature rises quickly | High current, long measurement duration, insufficient cooling, high resistance losses. | Reduce duty cycle, shorten measurement duration, allow cooling time, or improve cooling. |
| Reconstructed peak is shifted | Sample position error; drive field calibration error; coil misalignment; reconstruction mapping error. | Re-check sample holder coordinates, recalibrate drive field, and verify position mapping in software. |

## 14. Final Experimental Checklist

| **Checklist Item** | **Status** |
| --- | --- |
| All coil connections are insulated and mechanically fixed. | Completed |
| Function generator waveform, frequency, and amplitude are recorded. | Recorded |
| Amplifier current limit is checked. | Checked |
| Gauss meter is zeroed and correctly oriented. | Completed |
| Excitation coil calibration is completed. | Completed: maximum field ≈ 3 mT at 10 A |
| Drive coil x-axis calibration is completed. | Completed: target field ≈ 25 mT at 6.5 A |
| Drive coil z-axis calibration is completed. | Completed: target field ≈ 25 mT at 5 A |
| Receive coil and cancellation coil are optimized. | Optimized: feedthrough signal minimized |
| MPI signal is acquired at least three times for repeatability. | Completed: repeated measurements acquired |
| Raw data and processed data are saved with clear file names. | Saved |
| Coil temperatures are recorded. | Recorded |
| Reconstruction result is compared with simulation. | Completed: experimental result compared with MATLAB simulation |

## 15. Conclusion

This protocol provides a detailed step-by-step procedure for validating and operating a hardware MPI prototype. The workflow begins with safety and instrument checks, continues through excitation and drive coil calibration, receive and cancellation coil optimization, background measurement, nanoparticle signal acquisition, signal processing, and preliminary image reconstruction. The expected hardware results are an excitation magnetic field of approximately 3 mT, drive fields of approximately 25 mT, detectable MPI signals from nanoparticles, and reconstructed MPI intensity profiles consistent with sample position and MATLAB simulation.

Before formal use, the missing laboratory-specific parameters should be completed, including excitation frequency, drive frequency, DAQ sampling rate, nanoparticle concentration, measurement duration, and filter settings.

