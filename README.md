# AI-Assisted Low-Overhead 5G Receiver for High-Mobility Communication

**Release: v1.0.0**

## Overview

This project proposes an AI-assisted 5G NR receiver designed to reduce Channel State Information (CSI) acquisition overhead in high-mobility environments while improving received-data recovery.

The system integrates two model-driven components:

1. A CNN-LSTM-based CSI predictor that reconstructs channel estimates for OFDM symbols where direct reference-signal measurements are unavailable.
2. A learned Normalized Min-Sum (NMS) LDPC decoder that uses an optimized scaling factor instead of a fixed normalization value.

Implemented and evaluated in MATLAB, the system compares conventional linear CSI interpolation and LDPC decoding against AI-assisted alternatives.

Performance is evaluated using CSI-NMSE, Bit Error Rate (BER), and Block Error Rate (BLER).

## Key Techniques

- **CNN-LSTM CSI Prediction:** CNN extracts local channel characteristics, while LSTM captures temporal dependencies in previous CSI observations.
- **Sparse CSI Estimation:** Least-squares channel estimates are obtained from selected reference signals to reduce pilot overhead.
- **Linear Interpolation Baseline:** Conventional CSI reconstruction is compared against the proposed neural prediction model.
- **Learned NMS LDPC Decoding:** A scaling factor is optimized offline and incorporated into the normalized min-sum decoding process.
- **OFDM Processing:** Predicted CSI supports channel equalization and log-likelihood ratio (LLR) generation.
- **High-Mobility Channel Modelling:** Doppler, multipath propagation, and AWGN are incorporated into the simulated communication channel.
- **Performance Evaluation:** CSI-NMSE, BER, and BLER are used to evaluate receiver performance.

## Technologies Used

| Technology | Purpose |
|---|---|
| MATLAB | Communication-system simulation |
| MATLAB 5G Toolbox | 5G NR and OFDM channel modelling |
| CNN-LSTM | CSI prediction |
| LDPC | Error correction and decoding |
| Normalized Min-Sum | Model-driven neural decoding |
| AWGN | Channel noise modelling |

### References

- [MATLAB Documentation](https://www.mathworks.com/help/matlab/)
- [MATLAB 5G Toolbox](https://www.mathworks.com/help/5g/)
- [LSTM Networks](https://www.mathworks.com/help/deeplearning/ug/long-short-term-memory-networks.html)
- [LDPC Encoding and Decoding](https://www.mathworks.com/help/comm/ldpc-encoding-and-decoding.html)

## Simulation Configuration

The simulation uses:

- 10 resource blocks
- 30 kHz subcarrier spacing
- 14 OFDM symbols per slot
- 5G NR TDL-D channel
- 3.5 GHz carrier frequency
- 120 km/h mobility
- Doppler and AWGN channel impairments

## System Workflow

1. Generate information bits.
2. Encode information using an LDPC encoder.
3. Modulate and transmit the encoded data through an OFDM-based 5G NR channel.
4. Introduce multipath propagation, Doppler effects, and AWGN.
5. Obtain initial CSI estimates using reference signals and least-squares estimation.
6. Reconstruct unobserved CSI using linear interpolation or CNN-LSTM prediction.
7. Perform channel equalization and generate LLR values.
8. Decode the received data using the selected LDPC decoder.
9. Evaluate CSI-NMSE, BER, and BLER.

## Results

- The CNN-LSTM model was trained for 20 epochs.
- The reported validation RMSE converged to approximately 2.0993.
- AI-assisted configurations demonstrated improved BER and BLER performance at low SNR in the reported simulations.
- CNN-LSTM achieved better CSI-NMSE at lower SNR values.
- Linear interpolation performed better at higher SNR values in the reported comparison.

## Limitations

- The project is simulation-based.
- Performance under real-world 5G deployment conditions has not been validated.
- CNN-LSTM does not outperform linear interpolation across every SNR condition.
