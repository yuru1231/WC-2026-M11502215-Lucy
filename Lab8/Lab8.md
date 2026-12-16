# Lab 8: Channel Models and KPM Observation

## 1. Experimental Setup

The objective of this experiment is to investigate how changing the downlink channel noise affects the performance of a 5G NR system using OAI rfsimulator and FlexRIC. The experiment compares downlink throughput, PRB utilization, RLC SDU delay, SS-SINR, MCS, BLER, and HARQ statistics under good and bad channel conditions.

| Parameter | Configuration |
|---|---|
| OAI version | v2.4.0 (`91e7030cf8`) |
| FlexRIC commit | `6a595d8b` |
| Radio simulator | OAI rfsimulator with channel modeling enabled |
| Channel model | AWGN |
| NR band | n78 |
| Center frequency | 3319680000 Hz |
| Channel bandwidth (configured) | 40 MHz |
| Numerology / SCS | 1 / 30 kHz |
| Number of PRBs | 106 |
| Number of UEs | 1 |
| gNB / UE Telnet port | 9090 / 9091 |
| UE IPv4 address | 10.0.0.2 |
| External DN IPv4 address | 192.168.70.135 |
| Traffic | TCP downlink (`iperf3 -R`) |

The gNB successfully established NGAP and E2 connections. After the noise parameters were reduced, the UE completed 4-Step CBRA, entered `NR_RRC_CONNECTED`, and received a PDU Session Establishment Accept. The UE tunnel `oaitun_ue1` was assigned `10.0.0.2/24`.

The final comparison uses the second good-channel run (R2) and the bad-channel run, both with UE PHY debug logging enabled.

## 2. Task 1: Confirm the Channel Models Are Active (15 points)

### 2.1 Channel model parameters

| Parameter | gNB (port 9090) | UE (port 9091) |
|---|---|---|
| Active model index | 1 | 0 |
| Model name | `rfsimu_channel_ue0` | `rfsimu_channel_enB0` |
| Model owner | `rfsimulator` | `rfsimulator` |
| Channel type | AWGN | AWGN |
| Transmission direction | Uplink | Downlink |
| Initial `noise_power_dB` | 0 | -10 |
| Current `noise_power_dB` | -60 | -60 |

The noise parameters were adjusted through the corresponding Telnet servers:

```text
# gNB Telnet (9090)
channelmod modify 1 noise_power_dB -60
channelmod show current

# UE Telnet (9091)
channelmod modify 0 noise_power_dB -60
channelmod show current
```

### 2.2 Screenshots

**Figure 1. Active uplink channel model on the gNB.**

![Task1_gNB_Channel_Model](image-1.png)

**Figure 2. Active downlink channel model on the UE.**

![Task1_UE_Channel_Model](Task1_UE_Channel_Model.png)

### 2.3 Short answer

The channel models are applied at the receiver side. The gNB uses `rfsimu_channel_ue0` to simulate uplink reception, while the UE uses `rfsimu_channel_enB0` to simulate downlink reception. Although both models are defined in each configuration, only the model marked `owner: rfsimulator` is active on that side. Therefore, the uplink and downlink channel conditions can be controlled independently through the respective Telnet servers.

## 3. Task 2: Good-Channel KPM Evidence (20 points)

### 3.1 Measurement procedure

Both uplink and downlink `noise_power_dB` were set to -60. The KPM xApp was configured to run for 40 seconds, and downlink TCP traffic was generated for 25 seconds after an approximately 8-second initial idle period.

```bash
XAPP_DURATION=40 stdbuf -oL -eL \
  ./build/examples/xApp/c/monitor/xapp_kpm_moni

iperf3 -B 10.0.0.2 -c 192.168.70.135 -R -t 25 -i 1 --forceflush
```

The first measurement provided KPM and iperf3 results, but the UE did not print SINR at its default logging level. A second measurement (R2) was performed after enabling `--log_config.phy_log_level debug` and re-establishing the UE connection. SS-SINR and MAC statistics were collected during the traffic interval. The R2 results are used for all subsequent good/bad comparisons.

### 3.2 Good-channel results (R2)

| Metric | Measured value |
|---|---:|
| DL `noise_power_dB` | -60 |
| Representative SS-SINR (mode) | 48.1 dB |
| Mean SS-SINR (arithmetic mean in dB) | 47.69 dB |
| Peak valid KPM `DRB.UEThpDl` | 32607.90 kbps |
| Corresponding `RRU.PrbTotDl` | 37% |
| Corresponding `DRB.RlcSduDelayDl` | 8806.30 μs |
| Selected KPM report index | 27 |
| iperf3 receiver throughput | 24.4 Mbps |
| iperf3 sender throughput | 24.9 Mbps |
| iperf3 received data | 72.8 MBytes |
| TCP retransmissions (sender) | 123 |

The three KPM measurements are taken from the same UE-level report. The initial R2 KPM report showing 33384433.09 kbps was excluded because it appeared before the traffic interval and was physically inconsistent with the experimental configuration. Report 27 is the highest remaining reported throughput and is consistent with the active traffic period by report sequence. However, batched KPM output prevents exact time alignment with individual SS-SINR samples.

### 3.3 Screenshots

**Figure 3. Initial good-channel KPM evidence (first run; supplementary).**

![Task2_Good_KPM_Report](image-3.png)

**Figure 4. Good-channel SS-SINR evidence after enabling PHY debug logging (supplementary).**

![Good Channel SS-SINR](image-4.png)

**Figure 5. Selected good-channel KPM report (R2).**

![Good Channel KPM Report](image-5.png)

**Figure 6. Good-channel SS-SINR measurements during traffic (R2).**

![Good Channel SINR](image-6.png)

**Figure 7. Good-channel MAC MCS observations (R2).**

![Good Channel MCS](image-7.png)

### 3.4 Short answer

The representative SS-SINR of 48.1 dB indicates favorable downlink synchronization-signal reception in the simulated AWGN environment. This is consistent with the peak KPM downlink throughput of 32607.90 kbps at 37% PRB utilization. The sampled DL MCS reaches 28 and the observed DL BLER remains zero. These observations support the interpretation of a good channel, although throughput also depends on scheduling, traffic demand and simulation overhead. The reported SINR is SS-SINR measured using the SSB, not a direct PDSCH SINR measurement.

## 4. Task 3: Bad-Channel KPM Evidence and Comparison (30 points)

### 4.1 Bad-channel configuration and procedure

Only the active downlink model on the UE was modified. The gNB uplink model remained at -60. Both experiments used PHY debug logging.

```text
# UE Telnet (9091)
channelmod modify 0 noise_power_dB -5
channelmod show current
```

**Figure 8. Bad-channel configuration on the UE.**

![Bad Channel Configuration](image-8.png)

The KPM xApp was configured to run for 30 seconds, and downlink TCP traffic was generated for 15 seconds after an approximately 6-second initial idle period.

```bash
XAPP_DURATION=30 stdbuf -oL -eL \
  ./build/examples/xApp/c/monitor/xapp_kpm_moni

iperf3 -B 10.0.0.2 -c 192.168.70.135 -R -t 15 -i 1 --forceflush
```

### 4.2 Basic comparison table (14 points)

| Metric | Good channel (R2) | Bad channel |
|---|---:|---:|
| `noise_power_dB` (DL) | -60 | -5 |
| SS-SINR (representative mode) | 48.1 dB | 9.6 dB |
| Peak `DRB.UEThpDl` (kbps) | 32607.90 | 16788.88 |
| Corresponding `RRU.PrbTotDl` (%) | 37 | 64 |
| Corresponding `DRB.RlcSduDelayDl` (μs) | 8806.30 | 404451.88 |

The bad-channel values are from KPM Report 14, which contains the highest reported bad-channel downlink throughput and falls within the sustained nonzero traffic reports.

**Additional measurements**

| Metric | Good channel (R2) | Bad channel |
|---|---:|---:|
| UL `noise_power_dB` | -60 | -60 |
| Mean SS-SINR (dB) | 47.69 | 10.26 |
| Minimum SS-SINR (dB) | 43.3 | 7.1 |
| Maximum SS-SINR (dB) | 51.1 | 14.4 |
| SS-SINR samples | 871 | 495 |
| iperf3 receiver throughput (Mbps) | 24.4 | 14.0 |
| iperf3 sender throughput (Mbps) | 24.9 | 15.6 |
| TCP retransmissions (sender) | 123 | 2 |
| Maximum sampled DL BLER (%) | 0 | 22.547 |
| Selected KPM report index | 27 | 14 |

**Figure 9. Selected bad-channel KPM report.**

![Bad Channel KPM Report](image-10.png)

**Figure 10. Bad-channel SS-SINR measurements.**

![Bad Channel SINR](image-11.png)

Increasing the DL noise parameter from -60 to -5 reduced the representative SS-SINR by 38.5 dB. Peak KPM throughput decreased by 48.51%, and iperf3 receiver throughput decreased by 42.62%. PRB utilization increased by 27 percentage points, while the corresponding RLC SDU delay increased from 8.80630 ms to 404.45188 ms (approximately 45.93 times). Unlike the example described in the lab guide, the measured PRB utilizations are not close: the degraded channel uses considerably more resources while achieving lower throughput.

### 4.3 Shift in the MCS distribution (16 points)

#### Native KPM histogram availability

The required `CARR.PDSCHMCSDist[BinX=..][BinY=..][BinZ=..]` measurements were absent from the installed OAI v2.4.0 KPM output. A local source search did not find `PDSCHMCSDist` in the gNB RAN function, and the installed monitoring xApp contains a Style 4 subscription implementation. Therefore, the native cumulative KPM histogram cannot be reported from this experiment.

| Required KPM histogram field | Result |
|---|---|
| Good channel: largest BinZ and count | N/A — native histogram unavailable |
| Bad channel: largest BinZ and count | N/A — native histogram unavailable |
| Bins with at least ten times the good-channel count | N/A — native histogram unavailable |

#### Alternative evidence: periodic MAC MCS sampling

To observe link adaptation, `nrMAC_stats.log` was sampled approximately once per second during each traffic run. The DL MCS index was extracted from the `dlsch_rounds` lines. Since the good and bad runs contain different numbers of observations, relative frequencies are reported in addition to counts.

| MCS index | Good count | Good (%) | Bad count | Bad (%) |
|---:|---:|---:|---:|---:|
| 0 | 1 | 4.00 | 1 | 6.67 |
| 2 | 1 | 4.00 | 0 | 0.00 |
| 6 | 0 | 0.00 | 1 | 6.67 |
| 7 | 1 | 4.00 | 0 | 0.00 |
| 11 | 0 | 0.00 | 4 | 26.67 |
| 12 | 1 | 4.00 | 4 | 26.67 |
| 14 | 0 | 0.00 | 2 | 13.33 |
| 15 | 0 | 0.00 | 1 | 6.67 |
| 16 | 0 | 0.00 | 2 | 13.33 |
| 17 | 1 | 4.00 | 0 | 0.00 |
| 22 | 1 | 4.00 | 0 | 0.00 |
| 28 | 19 | 76.00 | 0 | 0.00 |
| **Total** | **25** | **100.00** | **15** | **100.00** |

Percentages are rounded independently. MCS indices not listed were not observed in either set of samples.

**Figure 11. Good/bad MAC MCS sampling comparison (alternative evidence).**

![Good / Bad MCS Comparison](image-12.png)

The dominant sampled good-channel MCS is 28 (19 of 25 samples). Under bad-channel conditions, the dominant sampled indices are 11 and 12 (4 of 15 samples each). MCS 28 was not observed in the bad-channel samples.

These observations are snapshots of the scheduler's reported MCS state, not a count of every PDSCH transmission. Therefore, the sample counts must not be interpreted as cumulative KPM histogram bin counts or used to claim a tenfold increase in a native histogram bin.

#### Additional HARQ and BLER evidence

| Metric | Good channel | Bad channel |
|---|---:|---:|
| First retransmission counter increment | 0 | 611 |
| Second retransmission counter increment | 0 | 12 |
| Third retransmission counter increment | 0 | 0 |
| DLSCH error counter increment | 0 | 0 |
| Maximum sampled DL BLER | 0% | 22.547% |

The bad-channel sampled counters changed from `12866/0/0/0` to `21813/611/12/0`, while the DLSCH error counter remained zero. The increments describe the interval between the first and last MAC snapshots, not necessarily every transmission during the entire iperf3 run.

**Figure 12. Good/bad HARQ and BLER comparison.**

![HARQ / BLER Comparison](image-13.png)

#### Short answer

The dominant sampled DL MCS changed from 28 in the good channel to 11 and 12 in the bad channel. This is consistent with link adaptation to degraded channel conditions. The lower SS-SINR, reduced throughput, increased sampled BLER and HARQ retransmissions provide further evidence of degradation. In a native cumulative histogram, a high-MCS bin could remain dominant because of earlier good-channel traffic; the increments of individual low-MCS bins would be more informative than the cumulative maximum alone. However, that native histogram behavior cannot be directly verified using the installed software version.

## 5. Task 4: Why PRB Utilization Alone Cannot Explain the Throughput Drop (20 points)

### 5.1 Calculation

The normalized throughput per percentage point of DL PRB utilization is defined as

$$
\eta = \frac{\mathrm{DRB.UEThpDl}}{\mathrm{RRU.PrbTotDl}}.
$$

**Good channel:**

$$
\eta_{\mathrm{good}}=\frac{32607.90}{37}=881.29\;\text{kbps per 1\% PRB utilization}.
$$

**Bad channel:**

$$
\eta_{\mathrm{bad}}=\frac{16788.88}{64}=262.33\;\text{kbps per 1\% PRB utilization}.
$$

**Good/bad ratio:**

$$
\frac{\eta_{\mathrm{good}}}{\eta_{\mathrm{bad}}}\approx 3.36.
$$

| Calculation | Result |
|---|---:|
| Good channel | 881.29 kbps per 1% PRB utilization |
| Bad channel | 262.33 kbps per 1% PRB utilization |
| Good / bad ratio | 3.36 times |
| Relative reduction | 70.23% |

This is the lab's normalized throughput indicator, not a direct measurement of PHY spectral efficiency in bits/s/Hz.

### 5.2 Short answers

**Q1. What incorrect conclusion might someone draw by looking only at `RRU.PrbTotDl`?**

Someone might incorrectly conclude that similar PRB utilization implies similar throughput, or that higher PRB utilization necessarily indicates higher throughput or better channel quality. In this experiment, the measured utilizations were not close as assumed in the guide: the bad channel used 64% of the PRBs while achieving only 16788.88 kbps, whereas the good channel achieved 32607.90 kbps with 37% utilization. Therefore, a larger amount of allocated radio resources does not guarantee a higher data rate.

**Q2. Which fields contain evidence that distinguishes the two channel conditions?**

The UE SS-SINR and KPM `DRB.UEThpDl` directly show lower signal quality and throughput under the degraded condition. The corresponding `DRB.RlcSduDelayDl`, sampled MCS indices, BLER, and HARQ retransmission counters provide complementary evidence. PRB utilization must be interpreted together with these measurements rather than in isolation.

**Q3. Which conclusion from Lab 7 is being demonstrated again?**

The conclusion is that a single resource utilization indicator cannot establish actual throughput or explain overall network performance. Multiple measurements and the context of the traffic and channel conditions must be considered together. In this experiment, the lower MCS and retransmission activity help explain why the bad channel carries less useful traffic per percentage point of PRB utilization.

## 6. Task 5: What This Experiment Demonstrates, and What It Does Not (15 points)

### 6.1 Evidence table

| Statement | Supported? | Concrete experimental evidence |
|---|---|---|
| Increasing `noise_power_dB` degrades the quality of the downlink signal received by the UE. | Yes | DL noise changed from -60 to -5, and representative SS-SINR decreased from 48.1 to 9.6 dB. |
| This experiment proves that a weaker signal in the real world will always cause exactly the same proportional drop in throughput. | No | The measured 48.51% peak KPM throughput reduction was obtained under one AWGN configuration with one UE, 106 PRBs, a particular scheduler and TCP traffic. No real-world measurements were performed. |
| `RRU.PrbTotDl` alone can determine whether channel quality is good or bad. | No | PRB utilization increased from 37% to 64%, even though peak throughput decreased from 32607.90 to 16788.88 kbps and SS-SINR decreased from 48.1 to 9.6 dB. |
| This AWGN channel model simulates real-world multipath fading. | No | The Telnet output reports `type AWGN`, `taps: 1`, `Max path delay: 0.000000`, and `max Doppler: 0.000000`. The configured model does not represent multipath fading. |

### 6.2 Channel modification help text

**Figure 13. Available parameters of the `channelmod modify` command.**

![Help Text](image-2.png)

### 6.3 Short answer

Besides `noise_power_dB`, the available parameter names are `riceanf`, `aoa`, `randaoa`, `ploss`, `offset`, and `forgetf`. These parameters control other channel characteristics, including the Ricean factor, angle of arrival, randomized angle of arrival, path loss, channel offset and channel forget factor. They were not modified because the purpose of the experiment was to isolate the effect of the downlink noise parameter while keeping the other channel settings fixed.

## 7. Implementation Issues and Experimental Limitations

| Issue | Resolution / limitation |
|---|---|
| Configuration include could not be opened | The original channel model configuration was merged into the two Lab 8 configuration copies. |
| Unknown `--rfsimulator.[0].options` parameter | The installed v2.4.0 accepted `--rfsimulator.options chanmod` instead. |
| Initial RAR reception failures | The active uplink and downlink noise parameters were reduced to -60 through Telnet, after which the UE completed initial access. |
| Missing SS-SINR in the original UE log | UE PHY debug logging was enabled at startup. SS-SINR is reported instead of direct PDSCH SINR. |
| Telnet log-command failure | `softmodem log show` caused an undefined `log_maskmap_ptr` symbol error and UE termination. The UE was restarted, and subsequent channel adjustments used only the working `channelmod` commands. |
| Different logging conditions in first and second good-channel runs | The first iperf3 run achieved 43.2 Mbps and R2 achieved 24.4 Mbps. Debug logging overhead may contribute, but the UE restart and runtime variability prevent isolating its effect. Only R2 is used for the final good/bad comparison. |
| Missing native KPM MCS histogram | Periodic MAC MCS sampling was used as alternative evidence; native histogram fields remain N/A. |
| Abnormal initial R2 KPM throughput | The first value (33384433.09 kbps) was excluded; the exact counter or measurement cause was not established. |
| Batched KPM log output | Exact report-to-SINR alignment could not be established. KPM report sequence and the sustained traffic interval were used to select the reports. |
| Different traffic durations | The guide specifies 25 seconds for good and 15 seconds for bad. MCS counts are normalized to sample percentages. Sampling and transient behavior can still differ between runs. |
| Generalization | Results are from a single simulated AWGN configuration, not a real-world fading channel or a statistically repeated experiment. |

## 8. Conclusion

The experiment demonstrates that downlink channel noise can be controlled independently through the UE-side rfsimulator model. Increasing the downlink `noise_power_dB` from -60 to -5 reduced the representative SS-SINR from 48.1 dB to 9.6 dB and lowered peak KPM throughput from 32607.90 kbps to 16788.88 kbps. Despite allocating more PRBs, the degraded channel showed lower sampled MCS indices, additional HARQ retransmissions and a substantially longer RLC SDU delay.

The normalized throughput per percentage point of PRB utilization was approximately 3.36 times higher under good-channel conditions. Therefore, PRB utilization alone is insufficient to determine throughput or channel quality. Joint interpretation of PHY, MAC, KPM and application-layer measurements is necessary. The lack of a native KPM MCS histogram limits the conclusions to the observed MAC MCS samples rather than cumulative PDSCH MCS bin statistics.
