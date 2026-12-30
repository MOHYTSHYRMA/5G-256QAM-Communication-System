
# 5G-Inspired 256-QAM Communication System using MATLAB and Simulink

## About the Project

This project is based on the simulation of a digital communication system using MATLAB and Simulink. It demonstrates how binary data is transmitted through a noisy communication channel and recovered at the receiver.

The system uses 256-QAM modulation along with CRC and LDPC coding to study error detection and error correction. An AWGN channel is used to introduce noise during transmission.

## Transmitter and Receiver

### Transmitter

1. Binary Data Generation
2. CRC Encoding
3. Code Block Segmentation
4. LDPC Encoding
5. Rate Matching
6. Interleaving
7. Concatenation
8. Scrambling
9. 256-QAM Modulation
10. AWGN Channel

### Receiver

1. 256-QAM Demodulation
2. Descrambling
3. Code Block Segmentation
4. Deinterleaving
5. Rate Recovery
6. LDPC Decoding
7. CRC Error Detection
8. Received Data

## Software and Tools

- MATLAB
- Simulink
- MATLAB Communication Toolbox

## Simulation Parameters

| Parameter | Value |
|---|---|
| Modulation | 256-QAM |
| Modulation Order | 256 |
| Bits per Symbol | 8 |
| Channel | AWGN |
| Channel Coding | LDPC |
| Code Rate | 1/2 |
| CRC Polynomial | z^16 + z^12 + z^5 + 1 |
| QAM Mapping | Gray Coding |
| Input Data Length | 992 bits |
| LDPC Input Length | 1024 bits |
| LDPC Output Length | 2048 bits |

## Project Files

- `QAM_5G_Communication.slx` – Main Simulink communication model.
- `LDPCGEN.m` – MATLAB script for generating the LDPC parity-check matrix.
- `LDPC_H_1024x2048.mat` – Generated LDPC matrix.
- `TXVSRX.m` – Script for simulation, TX/RX comparison and BER calculation.

## How to Run

1. Download or clone the repository.
2. Open MATLAB and navigate to the project folder.
3. Run the LDPC matrix generation script:

```matlab
LDPCGEN
```

4. Open and run the Simulink model:

```matlab
QAM_5G_Communication
```

5. Run the BER analysis script:

```matlab
TXVSRX
```

## BER Calculation

The Bit Error Rate is calculated by comparing the transmitted and received bit sequences.

\[
BER = \frac{\text{Number of Bit Errors}}{\text{Total Number of Bits}}
\]

The MATLAB script also generates a plot to compare transmitted and received bits.

## Implementation Note

This is a simplified educational model based on a 5G-inspired communication chain. The current implementation uses a custom-generated LDPC parity-check matrix. Segmentation, rate matching and concatenation blocks are implemented as pass-through functions, and the interleaver uses an identity permutation.

Therefore, this project is not a complete or standards-compliant 5G NR implementation.

## Future Scope

- Implement standard 5G NR LDPC coding.
- Improve interleaving and rate matching.
- Compare different QAM modulation schemes.
- Study BER performance at different SNR values.
- Improve error correction performance.

## Author

**Mohit Sharma**

B.Tech – Electronics and Communication Engineering  
Rajasthan Technical University, Kota
