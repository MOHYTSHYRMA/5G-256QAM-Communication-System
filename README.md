# 5G-Inspired 256-QAM Communication System Using MATLAB & Simulink

## About the Project

This project implements a simplified digital communication system using MATLAB and Simulink. It demonstrates the transmission and reception of binary data through a noisy communication channel.

The system includes CRC, LDPC coding, interleaving, scrambling, 256-QAM modulation, AWGN channel, demodulation and BER analysis.

## Software Requirements

- MATLAB
- Simulink
- Communications Toolbox
- MinGW-w64 Compiler (if required for compilation)

## Transmitter Architecture

The transmitter consists of the following stages:

1. **Bernoulli Binary Generator:** Generates 992 random binary bits (0s and 1s).
2. **First CRC Encoder:** Adds 16 CRC bits for error detection. Output: 1008 bits.
3. **Segmentation:** Represents code block segmentation. The current implementation uses a pass-through function.
4. **Second CRC Encoder:** Adds another 16 CRC bits. Output: 1024 bits.
5. **LDPC Encoder:** Encodes 1024 bits into 2048 bits using a custom parity-check matrix.
6. **Rate Matching:** Represents rate matching. Currently implemented as a pass-through function.
7. **Interleaver:** Rearranges the encoded bits. The current configuration uses an identity permutation.
8. **Concatenation:** Represents code block concatenation. Currently implemented as a pass-through function.
9. **Scrambler:** Modifies the bit sequence using a pseudo-random sequence.
10. **256-QAM Modulator:** Converts groups of 8 bits into one modulation symbol.
11. **AWGN Channel:** Adds Gaussian noise to the transmitted signal.

## Receiver Architecture

The receiver performs the following operations:

1. **256-QAM Demodulator:** Converts received symbols back into binary bits.
2. **Descrambler:** Reverses the scrambling operation.
3. **Code Block Segmentation:** Represents the receiver-side code block processing stage.
4. **Deinterleaver:** Restores the original bit ordering.
5. **Rate Recovery:** Converts binary values into bipolar values for the LDPC decoder.
6. **LDPC Decoder:** Uses parity-check information to recover the transmitted data and correct errors.
7. **CRC Error Detection:** Checks the received data for transmission errors.

## Simulation Parameters

| Parameter | Value |
|---|---|
| Modulation Scheme | 256-QAM |
| Modulation Order | 256 |
| Bits per Symbol | 8 |
| Channel Model | AWGN |
| Channel Coding | LDPC |
| Code Rate | 1/2 |
| Input Data Length | 992 bits |
| First CRC Length | 16 bits |
| Second CRC Length | 16 bits |
| LDPC Input Length | 1024 bits |
| LDPC Output Length | 2048 bits |
| CRC Polynomial | z^16 + z^12 + z^5 + 1 |
| QAM Mapping | Gray Coding |
| Minimum Symbol Distance | 2 |

## Bit Length Calculation

The data length changes at different stages of the transmitter:

| Stage | Bit Length |
|---|---:|
| Binary Input | 992 |
| After First CRC | 1008 |
| After Segmentation | 1008 |
| After Second CRC | 1024 |
| After LDPC Encoding | 2048 |
| After Rate Matching | 2048 |
| After Interleaving | 2048 |
| After Concatenation | 2048 |
| After Scrambling | 2048 |
| After 256-QAM Modulation | 256 symbols |

For 256-QAM, each symbol represents 8 bits.

Number of symbols = 2048 / 8 = 256.

## Block Functionality

### CRC (Cyclic Redundancy Check)

CRC is an error detection technique. It adds redundant bits to the data using a generator polynomial. At the receiver, the CRC check helps identify whether the received data contains errors.

### LDPC (Low-Density Parity-Check)

LDPC is a forward error correction technique. It adds parity bits to the original data. The decoder uses these parity relationships to estimate and correct corrupted bits.

### Interleaver and Deinterleaver

The interleaver changes the order of bits to distribute burst errors. The deinterleaver restores their original order at the receiver.

### Scrambler and Descrambler

Scrambling changes the bit pattern using a pseudo-random sequence. Descrambling reverses this operation at the receiver.

### 256-QAM Modulation

QAM uses two carrier components called In-phase (I) and Quadrature (Q). These components are 90 degrees apart.

A 256-QAM constellation contains 256 possible symbols, with each symbol representing 8 bits.

### AWGN Channel

AWGN stands for Additive White Gaussian Noise. It models random noise affecting the transmitted signal.

Received Signal = Transmitted Signal + Noise.

## BER Analysis

BER stands for Bit Error Rate. It measures the proportion of incorrectly received bits.

BER = Number of Bit Errors / Total Number of Compared Bits.

The MATLAB script TXVSRX.m runs the simulation, extracts transmitted and received data, compares both sequences and calculates BER. It also plots the transmitted and received bit sequences.

## Project Files

- QAM_5G_Communication.slx – Main Simulink communication model.
- LDPCGEN.m – MATLAB script for generating the LDPC parity-check matrix.
- LDPC_H_1024x2048.mat – Generated parity-check matrix.
- TXVSRX.m – Simulation and BER analysis script.

## How to Run

1. Clone or download the repository.
2. Open MATLAB and set the project directory as the Current Folder.
3. Generate the LDPC matrix by running `LDPCGEN`.
4. Open the model using `open_system('QAM_5G_Communication')`.
5. Run the Simulink simulation.
6. Execute `TXVSRX` to compare transmitted and received bits and calculate BER.

## Limitations

- The LDPC parity-check matrix is custom-generated and is not a standard 5G NR matrix.
- Segmentation, rate matching and concatenation currently use pass-through implementations.
- The interleaver uses an identity permutation, so actual bit reordering is not performed.
- The project is a simplified educational model and is not a fully 3GPP-compliant 5G NR implementation.

## Future Scope

- Implementation of standard 5G NR LDPC coding.
- Actual code block segmentation and rate matching.
- Non-identity interleaving.
- Comparison of QPSK, 16-QAM, 64-QAM and 256-QAM.
- BER performance analysis at different Eb/No values.
- Improvement of receiver and decoding performance.

## Author

**Mohit Sharma**

B.Tech – Electronics and Communication Engineering

Rajasthan Technical University, Kota
