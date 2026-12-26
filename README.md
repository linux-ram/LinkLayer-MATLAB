# LinkLayer-MATLAB

An IEEE 802.11b link layer (PHY and MAC) written in MATLAB for USRP N210 software-defined radios. The PHY uses DBPSK modulation with direct sequence spread spectrum (DSSS). The MAC uses CSMA/CA with a DIFS wait, random backoff, and DATA/ACK exchange. Each node is a state machine that switches between transmitting and receiving.

The `DTx` folder is the transmitter side and the `DRx` folder is the receiver side. The visual scripts send a small image from the transmitter to the receiver. The test scripts measure packet error rate and link latency.

![Experimental setup of the three-node demo: DTx1 sends an image of Yoda and DTx2 sends an image of Darth Vader to the DRx](demo_setup.png)

*Three-node experimental setup: two transmitters (`DTx1` sending Yoda, `DTx2` sending Darth Vader) and one receiver (`DRx`) sharing a channel over CSMA/CA with DATA/ACK exchange.*

https://github.com/user-attachments/assets/ae2288fe-7b6a-4dad-8635-855d6af0c08e

*Narrated three-node visual demo showing `DTx1` and `DTx2` concurrently transmitting Yoda and Darth Vader to `DRx` over USRP N210 radios.*

## Requirements

- MATLAB R2015b or similar, with Communications System Toolbox, DSP System Toolbox, the Communications System Toolbox Support Package for USRP Radio, and MATLAB Coder.
- USRP N210 radios with WBX daughterboards, connected over Ethernet.

## Setup

See [SETUP.md](SETUP.md) for the Ubuntu and USRP setup with MATLAB R2015b.

## Run it

1. Load the parameters and build the MEX file for each node. `XXX` is the last three digits of the node's USRP IP address, so node 192.168.10.2 uses `transceive102`.

```matlab
DTxInitParameters
codegen transceive102 -args {complex(zeros(1408,1)),true,txGain,rxGain,centerFreqTx,centerFreqRx,decFactor,intFactor,swapFreqFlag}
```

```matlab
DRxInitParameters
codegen transceive202 -args {complex(zeros(1408,1)),true,txGain,rxGain,centerFreqTx,centerFreqRx,decFactor,intFactor}
```

2. Start the receiver, then the transmitter:
   - Image demo: `drxPHYLayerVisual` on the receiver, `dtxPHYLayerVisual` on the transmitter.
   - Measurements: `drxTestsuite` on the receiver, `dtxTestsuite` on the transmitter. In `dtxTestsuite.m`, `experimentNumber` selects transmit gain sweep (1), payload size sweep (2), or fixed settings (3). The script pauses for a key press before each run.

## Files

- `DTx/dtxPHYLayer.m`, `DRx/drxPHYLayer.m`: PHY and MAC state machines for random binary data
- `DTx/dtxPHYLayerVisual.m`, `DRx/drxPHYLayerVisual.m`: same, sending and showing a small image
- `DTx/dtxMACLayer.m`: DIFS wait and random backoff
- `DTx/sms.m`, `DRx/sms.m`: scramble, modulate and spread
- `DTx/rffe.m`, `DRx/rffe.m`: receiver front end
- `DTx/preambleDet.m`, `DRx/preambleDet.m`: preamble detection
- `DTx/ddd.m`, `DRx/ddd.m`: despread, demodulate and descramble
- `DTx/transceive102.m`, `DRx/transceive202.m`: USRP transmit and receive, compiled to MEX with MATLAB Coder
- `DTx/DTxInitParameters.m`, `DRx/DRxInitParameters.m`: system parameters
- `DTx/dtxTestsuite.m`, `DRx/drxTestsuite.m`: packet error rate and link latency measurements
- `GUIMain.m` and `GUIMain.fig`: graphical interface for setting parameters and running experiments, with `HelpGUI.pdf` as its help document. `DTx/dtxMACLayerSlot.m`, `DTx/NetworkObservationScope.m` and `DTx/transceive103.m`: NAV helper scripts for slot-based backoff with virtual carrier sensing, channel energy observation, and the USRP at 192.168.10.3.

## Citation

R. Subramanian, B. Drozdenko, E. Doyle, R. Ahmed, M. Leeser and K. R. Chowdhury, "High-Level System Design of IEEE 802.11b Standard-Compliant Link Layer for MATLAB-Based SDR," in IEEE Access, vol. 4, pp. 1494-1509, 2016.
doi: 10.1109/ACCESS.2016.2553671

R. Subramanian, E. Doyle, B. Drozdenko, M. Leeser and K. R. Chowdhury, "State-Action Based Link Layer Design for IEEE 802.11b Compliant MATLAB-Based SDR," 2016 International Conference on Distributed Computing in Sensor Systems (DCOSS), Washington, DC, USA, 2016, pp. 193-198.
doi: 10.1109/DCOSS.2016.34

## Acknowledgement

This work is supported by MathWorks under the Development-Collaboration Research Grant. Thanks to Mike McLernon and Ethem Sozer for their support on this project.

## License

GNU Lesser General Public License v3.0. See [LICENSE.md](LICENSE.md).
