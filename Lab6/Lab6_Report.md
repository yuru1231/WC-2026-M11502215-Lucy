# Lab 6 — NTN Initial Access and RRC Connection Setup

**Environment:** Ubuntu 22.04, OpenAirInterface v2.4.0, RFsimulator, OAI 5GC, Wireshark 4.6.9  
**Experiment date:** 2 December 2026  
**Selected successful access:** TC-RNTI/C-RNTI `0xFF07` (65287)

## Experimental scope and configuration

The experiment uses a transparent LEO satellite channel to observe synchronization, system information reception, four-step contention-based random access (CBRA), and RRC connection establishment. NAS registration, PDU session establishment, and user-plane performance are outside the scope of this report.

| Parameter | Configuration |
|---|---|
| Channel model | SAT_LEO_TRANS |
| Satellite altitude | 600 km |
| NR band | n254 |
| DL / UL carrier | 2488.4 / 1614.9 MHz |
| Number of PRBs | 25 |
| Numerology | 0 (15 kHz; 1 ms slots) |
| Configured propagation delay | 20 ms |
| Initial time drift parameter | −46 |
| Initial frequency offset parameter | 57340 Hz |
| Continuous frequency compensation parameter | 2 |
| gNB N2/N3 address | 192.168.70.129 |
| AMF address | 192.168.70.132 |

The RFsimulator command-line syntax was adapted to the installed OAI version (no `[0]` in the three RFsimulator options), and the AMF IP was set to the actual local deployment address. No additional autonomous TA parameter or source-code modification was used.

**Evidence convention:** UE and gNB line numbers refer to the recovered successful run in `lab6-artifacts-backup-20261202-101359`, restored on the VM as `lab6-artifacts/`. PCAP frame numbers refer to this run's 21,017-packet capture. The earlier successful run with RNTI `0xAE36` is separated into `reference_previous_run/`; its frame numbers must not be used as current-run evidence. The complete raw logs and PCAP remain on the VM and were not uploaded to this chat.

## Task 1 — LEO channel and initial synchronization (15 points)

![Initial channel and timing log](figures/Task1_Channel_Log.png)

*Figure 1. UE log showing the configured LEO channel and initial delay/Doppler values.*

| Required field | Observed value | UE log line |
|---|---|---:|
| Satellite orbit height | 600 km | 70, 75 |
| Channel type | SAT_LEO_TRANS | 71, 76 |
| Configured propagation delay | 20.000000 ms (153600 samples) | 78 |
| First observed downlink delay | 18.885125 ms | 86 |
| First observed DL Doppler shift | 57.341459 kHz | 86 |
| PCI | 0 | 99 (initial sync), 390 (selected access) |

![Selected access synchronization and timing](figures/Task2_NTN_Compensation_Final.png)

*Figure 2. Synchronization and NTN compensation in the selected successful access, including UE line 390.*

**Q1.** `propagation delay` is the configured RFsimulator delay parameter. The first `Downlink delay` is the delay reported by the moving satellite channel model. It depends on the modeled link geometry and may differ from the configured initial delay. The observed delay also varies over time.

**Q2.** `Initial sync successful, PCI: 0` establishes that initial synchronization succeeded (UE line 99, and line 390 for the selected access).

## Task 2 — NR and NTN system information (20 points)

### Step 1 — MIB and SIB1

| Required field | Selected run |
|---|---|
| MIB PCAP frame number | Not verified |
| MIB transport channel | BCH (protocol; current-run decode pending) |
| SIB1 PCAP frame number | Not verified |
| SIB1 transport channel | DL-SCH (protocol; current-run decode pending) |
| SIB1 trackingAreaCode | 40960 configured; current-run decode pending |

Earlier-run MIB and SIB1 screenshots are provided in `reference_previous_run/`, not asserted as evidence from the selected capture.

**Q1.** MIB and SIB1 are broadcast periodically so that UEs arriving or synchronizing at different times can acquire the information without requiring a dedicated connection.

**Q2.** The UE needs MIB to obtain essential physical-layer access information and locate SIB1. SIB1 provides cell access and common radio configuration, including the resources and scheduling needed to continue initial access. NTN does not remove these requirements.

### Step 2 — SIB19

![NTN compensation](figures/Task2_NTN_Compensation_Final.png)

*Figure 3. UE receives SIB19 at line 401 and calculates the NTN timing parameters at line 404.*

| Required Wireshark field | Selected run |
|---|---|
| SIB19 frame number | Not verified |
| Transport channel | DL-SCH (protocol; current-run decode pending) |
| ntn-UlSyncValidityDuration-r17 | Not verified in selected capture |
| cellSpecificKoffset-r17 | Not decoded here; corresponding UE `k_offset` = 40 slots |
| ta-Common-r17 | Not verified |
| ta-CommonDrift-r17 | Not verified |
| ephemerisInfo-r17 type | Not verified |

For reference only, the earlier capture showed SIB19 in frame 104745, UL-sync validity duration s5, cellSpecificKoffset 40, ta-Common 1113679, ta-CommonDrift 113253, and positionVelocity ephemeris. These raw ASN.1 values must not be substituted for the selected run's unverified fields.

| UE compensation parameter (selected access) | Value | Line |
|---|---:|---:|
| Downlink delay | 18.193302 ms | 395 |
| Doppler shift | 57.333587 kHz | 395 |
| SIB19 received | Yes | 401 |
| Koffset | 40 ms / 40 slots | 404 |
| Total TA | 36.355838 ms | 404 |
| Total TA drift | −92.158285 µs/s | 404 |
| Total TA drift variant | 0.044331 µs/s² | 404 |
| Time since epoch | 45 ms | 404 |
| Computed timing advance | 279180 samples | 404 |
| Later downlink delay | 18.147179 ms | 423 |
| Later downlink delay | 18.101060 ms | 428 |

**Q1.** SIB19 supplies NTN assistance information, including timing and scheduling offsets and satellite ephemeris, beyond the normal system information.

**Q2.** Satellite motion changes the path delay and Doppler shift. Timing/drift and position/velocity information allow the UE to estimate and update its uplink timing compensation for the moving link.

**Q3.** The selected UE reports `k_offset = 40 ms (40 slots)`. At numerology 0, one slot lasts 1 ms. A decoded `cellSpecificKoffset-r17 = 40` in this same capture would cross-check that the broadcast scheduling offset was applied by the UE. That same-run Wireshark cross-check remains unverified.

## Task 3 — Random access (20 points)

### Step 1 — Msg1 PRACH

![Selected successful PRACH and RAR](figures/Task3_Successful_RA_UE_Log.png)

*Figure 4. Selected access: preamble 51, matching RAR, Msg3 transmission, and successful contention resolution.*

| Required field | Observed result |
|---|---|
| Actual PRACH transmissions through UE line 419 | 38 (across all access periods) |
| Total transmissions in the complete UE log | Not independently counted after line 419 |
| Msg1 transmissions in selected successful procedure | 1 |
| Msg1 retransmissions in selected procedure | 0 |
| Successful PRACH frame.slot | 406.4 |
| Preamble index | 51 |
| RO symbol / frequency index | 8 / 0 |
| UE log line | 407 |
| PRACH tracer PCAP frame number | Not verified |
| Tracer RAPID / attempt number | Not directly verified |
| gNB RAPID | 51 (gNB line 882) |

**PRACH transmissions through line 419.** The first access contains one transmission (22.4, preamble 14); the intervening unsuccessful period contains 36; the final selected access contains one (406.4, preamble 51). The middle period contains multiple attempts and should not be treated as one procedure's retransmissions.

| UE log lines (in order) | Frame.slot and preamble index |
|---|---|
| 115 | 22.4:14 |
| 204, 211, 218, 223, 226, 233, 236, 239 | 710.4:36; 720.4:4; 730.4:51; 740.4:23; 750.4:37; 760.4:40; 770.4:10; 780.4:6 |
| 253, 260, 267, 270, 273, 276, 279, 282, 287, 290, 293 | 813.4:49; 823.4:18; 833.4:49; 843.4:45; 853.4:30; 863.4:40; 873.4:34; 883.4:19; 893.4:19; 903.4:24; 913.4:24 |
| 296, 299, 302, 305, 308, 311, 314, 318, 323, 326 | 923.4:63; 933.4:41; 943.4:14; 953.4:59; 963.4:8; 973.4:55; 983.4:24; 985.4:39; 995.4:45; 1005.4:20 |
| 344, 348, 355, 358, 361, 368, 375 | 293.4:16; 303.4:55; 313.4:39; 323.4:11; 333.4:11; 343.4:11; 353.4:57 |
| 407 | 406.4:51 |

**Q1.** Preamble 51 in UE line 407 matches the RAPID recorded by the UE and gNB (lines 411 and 882). This establishes the matching successful response. The corresponding PRACH tracer screenshot is still missing.

**Q2.** No. UE transmission and gNB detection/tracer recording are separate observations. A failed detection or missing tracer event does not prove that the UE never transmitted.

### Step 2 — Msg2 RAR

| Required field | Observed result |
|---|---|
| RAR PCAP frame number | Not verified |
| RAR frame.slot | 407.1 |
| RA-RNTI | 0x0041 (65) |
| RAPID | 51 |
| RAR TA command | 31 (UE log, immediately after line 411) |
| Temporary C-RNTI | 0xFF07 (65287; gNB line 880) |
| gNB timing_offset | 0 (line 882; distinct logged quantity, not substituted for TA command) |

**Q1.** Yes. The UE accepted RAPID 51, matching the preamble used in the selected successful procedure.

**Q2.** The Temporary C-RNTI identifies the temporary UE context during random access and allows the gNB to associate scheduled UL resources with that access attempt. It is observed again in the MAC context of Msg3 (PCAP frame 5202) and Msg4 (frame 5203), and becomes the C-RNTI after successful contention resolution.

The earlier-run PRACH tracer and RAR screenshots are kept separately. They are not the current-run packet evidence.

## Task 4 — RRC connection setup (20 points)

### Step 1 — Msg3 RRCSetupRequest

![Msg3](figures/Task4_RRCSetupRequest.png)

*Figure 5. PCAP frame 5202: UL-SCH, UL-CCCH RRCSetupRequest, RNTI 65287.*

| Required field | Observed value |
|---|---|
| RRCSetupRequest PCAP frame | 5202 |
| Radio frame.slot | 411.9 (UE/gNB logs) |
| Context RNTI | 65287 (0xFF07) |
| UE identity type | randomValue (1) |
| Random value | 325903106885 |
| establishmentCause | mo-Signalling (3) |
| CCCH payload | 6 bytes |

**Q1.** Yes. The MAC context RNTI matches the Temporary C-RNTI assigned in the RAR, as recorded in gNB line 880. This associates the request with the selected random access attempt.

**Q2.** No. RRCSetupRequest initiates the connection establishment request. The UE still needs to receive RRCSetup, configure the radio bearer and return RRCSetupComplete.

### Step 2 — Msg4 RRCSetup

![Msg4](figures/Task4_RRCSetup.png)

*Figure 6. PCAP frame 5203: DL-SCH, contention resolution, transaction identifier 2, SRB1 and masterCellGroup.*

| Required field | Observed value |
|---|---|
| RRCSetup PCAP frame | 5203 |
| UE reception frame.slot | 412.8 |
| Context RNTI | 65287 (0xFF07) |
| rrc-TransactionIdentifier | 2 |
| Contention Resolution | Yes |
| SRB identity | 1 |
| masterCellGroup | Present |
| RLC mode for configured SRB1 | AM |

**Q1.** This downlink message is sent from the gNB to the UE. It resolves contention and carries the RRC connection configuration.

**Q2.** The MAC contention resolution identifies the successful access attempt. RRCSetup establishes SRB1 and provides the master cell group configuration required for subsequent dedicated signaling. RRCSetup itself is carried on DL-CCCH/SRB0.

### Step 3 — RRCSetupComplete (log evidence substituted)

![UE generation](figures/Task4_UE_RRCSetupComplete.png)

*Figure 7. UE line 419: generation of the 32-byte RRCSetupComplete message on UL-DCCH/SRB1, following the second RA success.*

![gNB reception](figures/Task4_gNB_RRCSetupComplete.png)

*Figure 8. gNB line 979: successful reception of RRCSetupComplete for RNTI 0xFF07; line 980: selected MCC/MNC.*

| Required field | Observed value |
|---|---|
| RRCSetupComplete PCAP frame | Not verified |
| RNTI from gNB log | 65287 (0xFF07) |
| rrc-TransactionIdentifier | Not decoded; expected to correspond to RRCSetup ID 2 |
| selectedPLMN-Identity index | Not decoded |
| Selected PLMN (gNB log) | MCC 208, MNC 95 |
| Logical channel / bearer (UE log) | UL-DCCH / SRB1 |
| RRC message size | 32 bytes |
| Reception | Successful (gNB line 979) |

**Q1.** The gNB log RNTI matches the earlier RAR assignment and the MAC context of Msg3 and Msg4. This supports association with the same connection. The RRCSetupComplete transaction identifier cannot be independently confirmed because the message was not decoded by Wireshark; the expected transaction identifier is 2. The MCC/MNC is not the ASN.1 selectedPLMN-Identity index.

**Q2.** RRCSetupComplete confirms completion of RRC connection establishment. It may carry an initial NAS message, but does not prove successful 5GC registration or PDU session establishment.

**Experimental limitation.** The original PCAP was retained without modification. Wireshark 4.6.9 showed uplink SRB1 RLC AM segments, but no successfully reassembled RRCSetupComplete decode. The selected UE had three UL RLC packets, including frame 5914 with SN 0 and SO 20/26. The UE and gNB logs are used as alternative evidence. The required decoded packet screenshot and certain ASN.1 fields are not available.

![No RLC reassembly results](figures/Task4_RLC_No_Reassembly.png)

![Selected RNTI RLC packets](figures/Task4_RLC_SRB1_Filter.png)

![RLC segments](figures/Task4_RLC_Frame5914.png)

### Step 4 — RRC state

Use Figure 7, selecting the second access sequence.

| Required event | UE log line |
|---|---:|
| 4-Step RA procedure succeeded | 414 |
| Received NR_RRCSetup | 415 |
| State = NR_RRC_CONNECTED | 417 |
| Generating RRCSetupComplete | 419 |

**Q1.** Random access establishes initial uplink access and resolves contention, but does not alone prove that the RRC configuration has been applied or that the completion message was received.

**Q2.** RRC_CONNECTED is the established radio-control connection state. The gNB receipt at line 979 independently confirms completion of the selected setup exchange. Neither event proves successful NAS registration or PDU session establishment.

## Task 5 — Complete procedure and terrestrial comparison (25 points)

### Step 1 — Message sequence chart

![Side-by-side MSC](figures/Task5_MSC_Comparison.png)

*Figure 9. Lab 5 and Lab 6 two-lifeline message sequence charts. Every verified event has its source labeled. MIB/SIB1 for the selected capture remain protocol context pending packet references. The UE log places the local RRC_CONNECTED transition before generation of RRCSetupComplete; reception at the gNB confirms completion. The arrows are schematic rather than a physical propagation-delay timeline.*

| Selected NTN event | Evidence |
|---|---|
| LEO channel and initial configured delay | UE 70–78 |
| Observed selected-access delay/Doppler | UE 395 |
| Cell search and synchronization | UE 390 |
| MIB / SIB1 | Procedure context; selected-run PCAP references pending |
| SIB19 and NTN compensation | UE 401, 404 |
| Msg1 at 406.4 | UE 407; gNB 880 |
| Msg2 at 407.1 | UE 411; gNB 882 |
| Msg3 at 411.9 | PCAP 5202; gNB 881, 883 |
| Msg4 at 412.8 (UE reception) | PCAP 5203; UE 414–415 |
| UE RRC_CONNECTED | UE 417 |
| RRCSetupComplete | UE 419; gNB 979 |

### Step 2 — Comparison against terrestrial NR

![Lab 5 UE access log](figures/Task5_Lab5_UE_Log.png)

*Figure 10. Lab 5 UE synchronization, PRACH, RAR, Msg3, contention resolution, and RRC state.*

![Lab 5 numerology](figures/Task5_Lab5_Numerology.png)

*Figure 11. Lab 5 numerology 1, band 78, and 106 PRBs.*

| Item | Lab 5 (terrestrial) | Lab 6 (NTN LEO) | Same/different | Lab 6 evidence |
|---|---|---|---|---|
| Message sequence and names | Msg1, Msg2, Msg3, Msg4, RRCSetupComplete | Same sequence | Same | UE 407–419; gNB 979; PCAP 5202–5203 |
| System information | MIB, SIB1 | MIB, SIB1, SIB19 | Different | SIB19: UE 401; timing: UE 404 |
| Msg2-to-Msg3 timing | 4.5 ms | 48 ms | Different | UE 411 and Msg3 at 411.9; gNB 881–883 |
| Msg1 transmissions | 1 in selected procedure | 1 in selected procedure | Same | UE 390–414 |
| Timing advance source | RAR TA command (procedure) | NTN SIB19 assistance + RAR TA command | Different | UE 404; TA command 31 after UE 411 |
| Final RRC state | RRC_CONNECTED (UE line 90) | RRC_CONNECTED | Same | UE 417; gNB 979 |

**Timing calculation.** A radio frame is 10 ms in both experiments; slot duration is 1/2^μ ms.

| Event | Lab 5 (μ=1) | Relative time | Lab 6 (μ=0) | Relative time |
|---|---|---:|---|---:|
| Msg1 | 553.19 | 0 ms | 406.4 | 0 ms |
| Msg2 | 554.10 | 5.5 ms | 407.1 | 7 ms |
| Msg3 | 554.19 | 10 ms | 411.9 | 55 ms |
| Msg4 / UE RA success | 555.10 | 15.5 ms | 412.8 | 64 ms |
| Msg4 ACK at gNB | Not recorded here | — | 417.4 | 110 ms |

- Lab 5 Msg2 → Msg3: (19 − 10) × 0.5 = **4.5 ms**.
- Lab 6 Msg2 → Msg3: (411 − 407) × 10 + (9 − 1) × 1 = **48 ms**.
- Difference: **43.5 ms**; ratio: **10.67×**.

![Timing comparison](figures/Task5_Timing_Comparison.png)

*Figure 12. Radio-slot timing intervals computed from recorded frame.slot labels.*

Lab 6 has a 40 ms NTN scheduling offset, consistent with its longer scheduling interval. Because numerology, band, PRB count and configuration also differ, the entire observed difference cannot be attributed solely to satellite propagation. These are radio-slot intervals, not directly measured physical end-to-end propagation latencies.

### Step 3 — Protocol versus parameter differences

**Q1.**

- Message sequence: unchanged four-step CBRA and RRC setup procedure.
- System information: NTN adds SIB19 acquisition and assistance processing; this changes the system-information requirements, not the four-step handshake message names.
- Msg2-to-Msg3 timing: a scheduling/timing difference, influenced by the NTN offset and the respective radio configurations.
- Msg1 count: identical for the selected successful procedures. Other attempts in the NTN run failed; a single selected success is not an estimate of overall RA reliability.
- Timing advance source: NTN requires additional satellite timing/drift assistance, alongside the conventional RAR TA command. This changes the timing-compensation inputs, not the basic handshake.
- Final RRC state: unchanged state semantics.

**Q2.** RRC_CONNECTED has the same radio-control connection meaning in both environments. It establishes the RRC state, but does not by itself establish successful NAS registration, PDU session establishment, or reliable subsequent user-plane transfer. In Lab 6, the gNB also received RRCSetupComplete; the supplied Lab 5 excerpt confirms UE state and message generation.

## Conclusion and evidence limitations

The selected LEO NTN access completed successfully with preamble 51 and RNTI 0xFF07. The UE and gNB logs confirm RRCSetupComplete generation and reception. The same four-step protocol is retained, while NTN adds satellite assistance and longer scheduling intervals.

The report deliberately leaves the current-run MIB/SIB1/SIB19 packet fields, PRACH tracer fields, RAR PCAP frame and decoded RRCSetupComplete fields unverified. Earlier-run captures are archived separately. The full raw experiment files were not uploaded; the package contains the available screenshots, supplied text excerpts and analysis only. The missing required Wireshark evidence may affect grading. No attempt was made to fabricate screenshots, change the PCAP, or modify experimental conditions to fill those gaps.
