# Lab7
## Environment setup
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)
![alt text](image-4.png)

## Task1
```
9:    gNB_ID = 0xe00;
18:    plmn_list = ({ mcc = 1; mnc = 1; mnc_length = 2; snssaiList = ({ sst = 1, sd = 0xffffff }) });
245:  near_ric_ip_addr = "127.0.0.1";
246:  sm_dir = "/usr/local/lib/flexric/";
```
![alt text](image-5.png)

```
(base) lucy@lucy-virtual-machine:~/openairinterface5g-v2.4.0$ printf '%d\n' 0xe00
3584
```
The hexadecimal gNB ID `0xe00` and the decimal RIC Node ID `3584` represent the same numerical value in different number systems. Therefore, both identifiers refer to the same gNB.

![alt text](image-6.png)
### Experimental Results

| Item | Result |
|---|---|
| E2 Agent initialization: RIC address and port | `127.0.0.1:36421` (line 99) |
| E2 SETUP-REQUEST tx | Line 110 |
| E2 SETUP RESPONSE rx | Line 137 |

The request and response have the same Transaction ID (0), as shown in `gnb.log:138`.

### Question: From the gNB's point of view, what do `tx` and `rx` mean here?

`tx` means that the gNB transmits an E2 Setup Request to the Near-RT RIC (line 110). `rx` means that the gNB receives an E2 Setup Response from the Near-RT RIC (line 137). The received response confirms successful completion of E2 Setup from the gNB's perspective.

![alt text](image-7.png)
### Experimental Results

| Item | Result |
|---|---|
| RIC E2 SETUP-REQUEST rx | Line 16 |
| PLMN reported by the RIC | 001/01 (printed as `1. 1`) |
| Node ID reported by the RIC | 3584 |
| RAN type reported by the RIC | `ngran_gNB` |
| One accepted RAN Function | ID 2 — ORAN-E2SM-KPM (line 17) |

### E2 Setup Evidence Table

| E2 Setup event | Which log proves it | What it establishes |
|---|---|---|
| gNB transmits E2 Setup Request | `gnb.log:110` | The gNB initiates the E2 Setup procedure. |
| RIC receives E2 Setup Request | `ric.log:16` | The RIC receives the request and identifies the gNB. |
| RIC accepts advertised RAN Function(s) | `ric.log:17–24` | The RIC accepts eight advertised RAN Functions. |
| gNB receives E2 Setup Response | `gnb.log:137` | The gNB receives the response, confirming successful E2 Setup. |

### Q1. Does the Node ID in the RIC log match the decimal value you computed in Step 1? What does that match prove?

Yes. The Node ID reported by the RIC is 3584, which matches the decimal representation of the configured gNB ID `0xe00`. Together with the matching PLMN, this confirms that the RIC has identified the configured gNB during E2 Setup.

### Q2. Why is the gNB-side `tx` line alone not sufficient to prove that E2 Setup completed?

The `tx` line only proves that the gNB transmitted an E2 Setup Request. It does not establish that the RIC received or accepted it, or that a response returned to the gNB. The RIC-side reception and acceptance logs, together with the gNB-side reception of the E2 Setup Response, provide evidence of successful completion on both sides.

## Task 2 — E42 Setup and E2 Node Discovery (15 points)

### Experimental procedure

Build and run the Hello World xApp while the Near-RT RIC and gNB are running.

```bash
cd ~/openairinterface5g-v2.4.0/openair2/E2AP/flexric
cmake --build build --target xapp_hw -j"$(nproc)"
./build/examples/xApp/c/helloworld/xapp_hw \
  2>&1 | tee ../../../lab7-artifacts/xapp-hw.log
```

### Experimental evidence

![xapp run successfully](image-8.png)

| Required evidence | Experimental result | Log reference |
|---|---|---|
| E42 Setup Request | `E42 SETUP-REQUEST tx` | `xapp-hw.log:22` |
| E42 Setup Response | `E42 SETUP-RESPONSE rx` | `xapp-hw.log:23` |
| Connected E2 nodes | 1 | `xapp-hw.log:25` |
| Node ID (`nb_id`) | 3584 | `xapp-hw.log:26` |
| PLMN | 001/01 (MNC length: 2) | `xapp-hw.log:26` |
| RAN type | `ngran_gNB` | `xapp-hw.log:26` |
| Supported RAN Function IDs | 2, 3, 142, 143, 144, 145, 146, 148 | `xapp-hw.log:27` |
| xApp ID | 7 | `xapp-hw.log:24` |
| Near-RT RIC endpoint | 127.0.0.1:36422 | xApp startup log |

**Q1. Does the xApp `nb_id` match the RIC Node ID from Task 1? Which three places does this one configured value now appear in?**

Yes. The xApp reports `nb_id = 3584`, which matches the Node ID in `ric.log:16` and the configured hexadecimal `gNB_ID = 0xe00`. These three representations identify the same gNB: the configuration file, the RIC log and the xApp log.

**Q2. The xApp connects to the RIC, not to the gNB. Why? Name the interface at each end.**

The Near-RT RIC provides an intermediary for E2 node discovery and access to RAN functions. In FlexRIC, the xApp communicates with the Near-RT RIC through E42 (port 36422), while the Near-RT RIC communicates with the gNB E2 Agent through E2 (port 36421). The xApp therefore does not require a direct connection to the gNB.

<details>
<summary>Original Hello World build and execution log</summary>

```text
(base) lucy@lucy-virtual-machine:~$ cd ~/openairinterface5g-v2.4.0/openair2/E2AP/flexric
cmake --build build --target xapp_hw -j"$(nproc)"

./build/examples/xApp/c/helloworld/xapp_hw \
  2>&1 | tee ../../../lab7-artifacts/xapp-hw.log
Consolidate compiler generated dependencies of target e2_conv_obj
Consolidate compiler generated dependencies of target e2ap_ep_obj
Consolidate compiler generated dependencies of target 3gpp_derived_ie_obj
Consolidate compiler generated dependencies of target msg_hand_obj
Consolidate compiler generated dependencies of target e42_xapp_db_obj
Consolidate compiler generated dependencies of target e2ap_types_obj
Consolidate compiler generated dependencies of target e2ap_msg_free_obj
[  0%] Built target e2_conv_obj
[  8%] Built target e2ap_ep_obj
[  8%] Built target msg_hand_obj
[  8%] Built target 3gpp_derived_ie_obj
[  8%] Built target e42_xapp_db_obj
Consolidate compiler generated dependencies of target sm_common_ie_obj
[  8%] Built target e2ap_msg_free_obj
Consolidate compiler generated dependencies of target kpm_ric_info_common_obj
Consolidate compiler generated dependencies of target e2ap_ds_obj
[ 16%] Built target e2ap_types_obj
[ 16%] Built target sm_common_ie_obj
Consolidate compiler generated dependencies of target kpm_ric_info_obj
Consolidate compiler generated dependencies of target e2_conf_obj
Consolidate compiler generated dependencies of target e2sm_rc_ir_obj
[ 25%] Built target kpm_ric_info_common_obj
[ 25%] Built target e2ap_ds_obj
Consolidate compiler generated dependencies of target e2ap_asn1_obj
[ 25%] Built target e2_conf_obj
[ 25%] Built target kpm_ric_info_obj
Consolidate compiler generated dependencies of target e2ap_alg_obj
[ 41%] Built target e2sm_rc_ir_obj
[ 41%] Built target e2ap_alg_obj
[100%] Built target e2ap_asn1_obj
Consolidate compiler generated dependencies of target e2ap_msg_dec_obj
Consolidate compiler generated dependencies of target e2ap_msg_enc_obj
[100%] Built target e2ap_msg_enc_obj
[100%] Built target e2ap_msg_dec_obj
Consolidate compiler generated dependencies of target e2ap_ap_obj
[100%] Built target e2ap_ap_obj
Consolidate compiler generated dependencies of target pending_events_obj
[100%] Built target pending_events_obj
Consolidate compiler generated dependencies of target e42_xapp
[100%] Built target e42_xapp
Consolidate compiler generated dependencies of target xapp_hw
[100%] Built target xapp_hw
[UTIL]: Setting the config -c file to /usr/local/etc/flexric/flexric.conf
[UTIL]: Setting path -p for the shared libraries to /usr/local/lib/flexric/
[xAapp]: Initializing ... 
[xApp]: nearRT-RIC IP Address = 127.0.0.1, PORT = 36422
[E2 AGENT]: Opening plugin from path = /usr/local/lib/flexric/librc_sm.so 
[E2 AGENT]: Opening plugin from path = /usr/local/lib/flexric/libmac_sm.so 
[E2 AGENT]: Opening plugin from path = /usr/local/lib/flexric/libtc_sm.so 
[E2 AGENT]: Opening plugin from path = /usr/local/lib/flexric/libgtp_sm.so 
[E2 AGENT]: Opening plugin from path = /usr/local/lib/flexric/libslice_sm.so 
[E2 AGENT]: Opening plugin from path = /usr/local/lib/flexric/libpdcp_sm.so 
[E2 AGENT]: Opening plugin from path = /usr/local/lib/flexric/libkpm_sm.so 
[E2 AGENT]: Opening plugin from path = /usr/local/lib/flexric/librlc_sm.so 
[NEAR-RIC]: Loading SM ID = 3 with def = ORAN-E2SM-RC 
[NEAR-RIC]: Loading SM ID = 142 with def = MAC_STATS_V0 
[NEAR-RIC]: Loading SM ID = 146 with def = TC_STATS_V0 
[NEAR-RIC]: Loading SM ID = 148 with def = GTP_STATS_V0 
[NEAR-RIC]: Loading SM ID = 145 with def = SLICE_STATS_V0 
[NEAR-RIC]: Loading SM ID = 144 with def = PDCP_STATS_V0 
[NEAR-RIC]: Loading SM ID = 2 with def = ORAN-E2SM-KPM 
[NEAR-RIC]: Loading SM ID = 143 with def = RLC_STATS_V0 
[xApp]: DB filename = /tmp/xapp_db_1796779078376287 
 [xApp]: E42 SETUP-REQUEST tx
[xApp]: E42 SETUP-RESPONSE rx 
[xApp]: xApp ID = 7 
Connected E2 nodes = 1
E2 node 0 info: nb_id 3584, mcc 1, mnc 1, mnc_digit_len 2, ran_type ngran_gNB
E2 node 0 supported RAN function's IDs:, 2, 3, 142, 143, 144, 145, 146, 148
Hello World
[xApp]: Successfully stopped 
Test xApp run SUCCESSFULLY
```

</details>

## Measurement Preparation — Section 8 (not graded)

### Build the KPM xApp

```bash
cd ~/openairinterface5g-v2.4.0/openair2/E2AP/flexric
cmake --build build --target xapp_kpm_moni -j2
```

![Built target xapp_kpm_moni](image-9.png)

### Prepare the traffic generator

![iperf3](image-10.png)

| Parameter | Value |
|---|---|
| External DN IP | `192.168.70.135` |
| UE IP | `10.0.0.2` |
| UE interface | `oaitun_ue1` |
| iperf3 server port | 5201 (LISTEN) |

### Verify user-plane connectivity

```text
(base) lucy@lucy-virtual-machine:~/openairinterface5g-v2.4.0/openair2/E2AP/flexric$ ping -I oaitun_ue1 -c 5 "$EXT_DN_IP"
PING 192.168.70.135 (192.168.70.135) from 10.0.0.2 oaitun_ue1: 56(84) bytes of data.
64 bytes from 192.168.70.135: icmp_seq=1 ttl=63 time=12.5 ms
64 bytes from 192.168.70.135: icmp_seq=2 ttl=63 time=11.7 ms
64 bytes from 192.168.70.135: icmp_seq=3 ttl=63 time=9.04 ms
64 bytes from 192.168.70.135: icmp_seq=4 ttl=63 time=9.98 ms
64 bytes from 192.168.70.135: icmp_seq=5 ttl=63 time=8.70 ms

--- 192.168.70.135 ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 4004ms
rtt min/avg/max/mdev = 8.701/10.394/12.535/1.497 ms
```

![alt text](image-11.png)

All five ICMP packets were received, with 0% packet loss. The minimum, average and maximum RTTs were 8.701, 10.394 and 12.535 ms, respectively. This confirms IP connectivity between the UE and external DN.

### Measurement session

The KPM xApp was configured to run for 100 seconds. The planned traffic sequence was:

| Approximate time | Condition | Traffic generation |
|---|---|---|
| 0–15 s | Idle | No iperf3 traffic |
| 15–45 s | DL | `iperf3 -B 10.0.0.2 -c 192.168.70.135 -R -t 30` |
| 45–55 s | Interval | No iperf3 traffic |
| 55–85 s | UL | `iperf3 -B 10.0.0.2 -c 192.168.70.135 -t 30` |
| 85–100 s | Idle | No iperf3 traffic |

The first measurement attempt produced no sustained traffic because the host lacked the iperf3 client. After installing iperf3, the complete measurement session was repeated. Tasks 3–5 below use the successful repeat run for KPM evidence; the earlier capture is preserved and explicitly identified as preliminary evidence.

## Task 3 — KPM Subscription and Indication (20 points)

### Step 1 — Subscription evidence (10 points)

The original screenshot below is retained from the preliminary measurement. The successful repeat run also shows the same subscription request and response line numbers (see the final subscription evidence in Task 5).

![SUBSCRIPTION RESPONSE rx](image-12.png)

**Successful repeat run — `xapp-kpm.log`:**

```text
26:[xApp]: E42 RIC SUBSCRIPTION REQUEST tx RAN_FUNC_ID 2 RIC_REQ_ID 1
27:[xApp]: SUBSCRIPTION RESPONSE rx
```

| Required information | Result |
|---|---|
| RAN_FUNC_ID | 2 |
| Service Model | ORAN-E2SM-KPM |
| E42 RIC request ID | 1 |
| Subscription request | `xapp-kpm.log:26` |
| Subscription response | `xapp-kpm.log:27` |

**Question: What does the subscription here add that E2 Setup did not already prove?**

E2 Setup establishes that the gNB advertises the KPM RAN Function and that the RIC accepts it. The Subscription Response confirms that the xApp's request for periodic KPM measurements has been accepted. Actual measurement delivery is verified separately by KPM Indications.

### Step 2 — KPM Indication evidence (10 points)

The following UE-level report is taken from the successful repeat run, which is also used for Task 4.

```text
327       28 KPM ind_msg latency = 1796778108451864 [μs]
328  UE ID type = gNB, amf_ue_ngap_id = 2
329  ran_ue_id = 2
330  DRB.PdcpSduVolumeDL = 60 [Mb]
331  DRB.PdcpSduVolumeUL = 0 [Mb]
332  DRB.RlcSduDelayDl = 2701.30 [μs]
333  DRB.UEThpDl = 61190.30 [kbps]
334  DRB.UEThpUl = 423.29 [kbps]
335  RRU.PrbTotDl = 27 [%]
336  RRU.PrbTotUl = 5 [%]
```

The corresponding DL report is included in the original screenshot group under Task 4. To display the final-run evidence directly:

```bash
nl -ba "$HOME/openairinterface5g-v2.4.0/lab7-artifacts/xapp-kpm.log" | sed -n '327,336p'
```

**Q1. What does the arrival of a KPM Indication prove that a Subscription Response alone does not?**

A Subscription Response confirms acceptance of a measurement subscription. The KPM Indication demonstrates that UE-level measurement data is actually generated and delivered to the xApp through the RIC.

**Q2. Which two KPI values did you pick, and what does each measure?**

| KPI | Report 28 value | Meaning |
|---|---:|---|
| `DRB.UEThpDl` | 61,190.30 kbps | UE downlink throughput at the Data Radio Bearer level. |
| `DRB.UEThpUl` | 423.29 kbps | UE uplink throughput at the Data Radio Bearer level. |

The printed `KPM ind_msg latency` is anomalously large and is not interpreted as a valid transmission delay in this report.

<details>
<summary>Original preliminary KPM log (first attempt; retained for troubleshooting only)</summary>

```text
(base) lucy@lucy-virtual-machine:~$ grep -na -B 3 -A 15 'UE ID type' \
"$HOME/openairinterface5g-v2.4.0/lab7-artifacts/xapp-kpm.log" \
| head -n 60
28-[xApp]: Successfully subscribed to RAN_FUNC_ID 2 
29-
30-      1 KPM ind_msg latency = 1796777737206435 [μs]
31:UE ID type = gNB, amf_ue_ngap_id = 2
32-ran_ue_id = 2
33-DRB.PdcpSduVolumeDL = 0 [Mb]
34-DRB.PdcpSduVolumeUL = 0 [Mb]
35-DRB.RlcSduDelayDl = 0.00 [μs]
36-DRB.UEThpDl = 3.91 [kbps]
37-DRB.UEThpUl = 7.46 [kbps]
38-RRU.PrbTotDl = 0 [%]
39-RRU.PrbTotUl = 0 [%]
40-
41-      2 KPM ind_msg latency = 1796777738206273 [μs]
42:UE ID type = gNB, amf_ue_ngap_id = 2
43-ran_ue_id = 2
44-DRB.PdcpSduVolumeDL = 0 [Mb]
45-DRB.PdcpSduVolumeUL = 0 [Mb]
46-DRB.RlcSduDelayDl = 0.00 [μs]
47-DRB.UEThpDl = 0.00 [kbps]
48-DRB.UEThpUl = 0.00 [kbps]
49-RRU.PrbTotDl = 0 [%]
50-RRU.PrbTotUl = 0 [%]
51-
52-      3 KPM ind_msg latency = 1796777739205631 [μs]
53:UE ID type = gNB, amf_ue_ngap_id = 2
54-ran_ue_id = 2
55-DRB.PdcpSduVolumeDL = 0 [Mb]
56-DRB.PdcpSduVolumeUL = 0 [Mb]
57-DRB.RlcSduDelayDl = 0.00 [μs]
58-DRB.UEThpDl = 0.00 [kbps]
59-DRB.UEThpUl = 0.00 [kbps]
60-RRU.PrbTotDl = 0 [%]
61-RRU.PrbTotUl = 0 [%]
62-
63-      4 KPM ind_msg latency = 1796777740205594 [μs]
64:UE ID type = gNB, amf_ue_ngap_id = 2
65-ran_ue_id = 2
66-DRB.PdcpSduVolumeDL = 0 [Mb]
67-DRB.PdcpSduVolumeUL = 0 [Mb]
68-DRB.RlcSduDelayDl = 0.00 [μs]
69-DRB.UEThpDl = 0.00 [kbps]
70-DRB.UEThpUl = 0.00 [kbps]
71-RRU.PrbTotDl = 0 [%]
72-RRU.PrbTotUl = 0 [%]
73-
74-      5 KPM ind_msg latency = 1796777741205789 [μs]
75:UE ID type = gNB, amf_ue_ngap_id = 2
76-ran_ue_id = 2
77-DRB.PdcpSduVolumeDL = 0 [Mb]
78-DRB.PdcpSduVolumeUL = 0 [Mb]
79-DRB.RlcSduDelayDl = 0.00 [μs]
80-DRB.UEThpDl = 0.00 [kbps]
81-DRB.UEThpUl = 0.00 [kbps]
82-RRU.PrbTotDl = 0 [%]
83-RRU.PrbTotUl = 0 [%]
84-
85-      6 KPM ind_msg latency = 1796777742206703 [μs]
86:UE ID type = gNB, amf_ue_ngap_id = 2
87-ran_ue_id = 2
```

</details>

## Task 4 — Idle, DL and UL Comparison (25 points)

All three samples below are from the same successful 100-second KPM measurement session. Reports 10, 28 and 68 were selected to avoid traffic transition intervals.

### Step 1 — Three-condition table (10 points)

| Condition | DRB.UEThpDl (kbps) | DRB.UEThpUl (kbps) | RRU.PrbTotDl (%) | RRU.PrbTotUl (%) | Report number |
|---|---:|---:|---:|---:|---:|
| Idle | 0.00 | 0.00 | 0 | 0 | 10 |
| DL (`-R`) | 61,190.30 | 423.29 | 27 | 5 | 28 |
| UL (no `-R`) | 610.58 | 66,506.98 | 1 | 99 | 68 |

The idle sample is taken from `xapp-kpm.log:129–138`.

![idle](image-13.png)

### Step 2 — Downlink evidence (6 points)

KPM Report 28 (`xapp-kpm.log:327–336`) and the matching 30-second downlink iperf3 summary:

![DL](image-14.png)

```text
[  5]   0.00-30.05  sec   231 MBytes  64.6 Mbits/sec  305             sender
[  5]   0.00-30.00  sec   229 MBytes  64.1 Mbits/sec                  receiver
```

The DL throughput was 61,190.30 kbps and the UL throughput was 423.29 kbps. DL and UL PRB utilization were 27% and 5%, respectively. Both measurements show that downlink was the dominant traffic direction. The iperf3 receiver throughput was 64.1 Mbps. The remaining uplink traffic is consistent with TCP acknowledgements and other reverse-direction traffic.

### Step 3 — Uplink evidence (6 points)

KPM Report 68 (`xapp-kpm.log:767–776`) and the matching 30-second uplink iperf3 summary:

![UL](image-15.png)

```text
[  5]   0.00-30.00  sec   227 MBytes  63.5 Mbits/sec  486             sender
[  5]   0.00-30.29  sec   226 MBytes  62.7 Mbits/sec                  receiver
```

The UL throughput was 66,506.98 kbps and the DL throughput was 610.58 kbps. UL PRB utilization reached 99%, while DL PRB utilization was 1%. These values show that uplink was the dominant traffic direction and that the measured UL PRB usage was nearly saturated during this reporting interval. The iperf3 receiver throughput was 62.7 Mbps. The remaining downlink traffic is consistent with TCP acknowledgements and other reverse-direction traffic.

### Step 4 — Comparison (3 points)

During the selected idle interval, all four KPIs were zero. During the DL test, `DRB.UEThpDl` and `RRU.PrbTotDl` increased to 61,190.30 kbps and 27%. During the UL test, `DRB.UEThpUl` and `RRU.PrbTotUl` increased to 66,506.98 kbps and 99%. These KPIs reflect the direction of the generated traffic.

| iperf3 result | DL | UL |
|---|---:|---:|
| Sender transfer | 231 MBytes | 227 MBytes |
| Receiver transfer | 229 MBytes | 226 MBytes |
| Sender bitrate | 64.6 Mbps | 63.5 Mbps |
| Receiver bitrate | 64.1 Mbps | 62.7 Mbps |
| TCP retransmissions | 305 | 486 |

The average iperf3 receiver bitrate was slightly higher in DL than in UL, by 1.4 Mbps. The selected KPM reports are individual measurement windows, whereas iperf3 reports application-layer throughput averaged over the test duration. Their values need not be identical. The much higher UL PRB utilization is consistent with fewer available UL resources in the TDD configuration, although the selected report alone cannot establish the system's maximum capacity or isolate the effect of TDD from scheduling and MCS.

The initial report in the repeat run contained an unusually high DL throughput (452,313.00 kbps). It is preserved in the raw log but was not selected as the idle representative because it may include earlier traffic or an initialization effect; the exact cause was not verified.

<details>
<summary>Original iperf3 summaries and non-zero KPM throughput log (successful repeat run)</summary>

```text
(base) lucy@lucy-virtual-machine:~$ ROOT="$HOME/openairinterface5g-v2.4.0"

echo "===== Downlink ====="
tail -n 8 "$ROOT/lab7-artifacts/iperf3-dl.log"

echo "===== Uplink ====="
tail -n 8 "$ROOT/lab7-artifacts/iperf3-ul.log"

echo "===== Non-zero KPM Throughput ====="
grep -nE 'DRB.UEThp(Dl|Ul)' \
"$ROOT/lab7-artifacts/xapp-kpm.log" \
| grep -v '= 0.00 '
===== Downlink =====
[  5]  28.01-29.01  sec  7.75 MBytes  64.7 Mbits/sec                  
[  5]  29.01-30.00  sec  8.50 MBytes  72.0 Mbits/sec                  
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate         Retr
[  5]   0.00-30.05  sec   231 MBytes  64.6 Mbits/sec  305             sender
[  5]   0.00-30.00  sec   229 MBytes  64.1 Mbits/sec                  receiver

iperf Done.
===== Uplink =====
[  5]  28.00-29.00  sec  8.75 MBytes  73.4 Mbits/sec    0   2.23 MBytes       
[  5]  29.00-30.00  sec  7.50 MBytes  62.9 Mbits/sec    0   2.23 MBytes       
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate         Retr
[  5]   0.00-30.00  sec   227 MBytes  63.5 Mbits/sec  486             sender
[  5]   0.00-30.29  sec   226 MBytes  62.7 Mbits/sec                  receiver

iperf Done.
===== Non-zero KPM Throughput =====
36:DRB.UEThpDl = 452313.00 [kbps]
37:DRB.UEThpUl = 4073.86 [kbps]
169:DRB.UEThpUl = 0.10 [kbps]
179:DRB.UEThpDl = 26281.68 [kbps]
180:DRB.UEThpUl = 559.30 [kbps]
190:DRB.UEThpDl = 71713.09 [kbps]
191:DRB.UEThpUl = 921.68 [kbps]
201:DRB.UEThpDl = 72316.94 [kbps]
202:DRB.UEThpUl = 522.46 [kbps]
212:DRB.UEThpDl = 65909.72 [kbps]
213:DRB.UEThpUl = 489.98 [kbps]
223:DRB.UEThpDl = 69988.02 [kbps]
224:DRB.UEThpUl = 529.02 [kbps]
234:DRB.UEThpDl = 59548.85 [kbps]
235:DRB.UEThpUl = 460.21 [kbps]
245:DRB.UEThpDl = 51747.28 [kbps]
246:DRB.UEThpUl = 386.76 [kbps]
256:DRB.UEThpDl = 57946.94 [kbps]
257:DRB.UEThpUl = 435.31 [kbps]
267:DRB.UEThpDl = 62031.78 [kbps]
268:DRB.UEThpUl = 466.66 [kbps]
278:DRB.UEThpDl = 64720.16 [kbps]
279:DRB.UEThpUl = 484.82 [kbps]
289:DRB.UEThpDl = 66552.88 [kbps]
290:DRB.UEThpUl = 477.78 [kbps]
300:DRB.UEThpDl = 68086.50 [kbps]
301:DRB.UEThpUl = 476.16 [kbps]
311:DRB.UEThpDl = 70634.42 [kbps]
312:DRB.UEThpUl = 488.34 [kbps]
322:DRB.UEThpDl = 80810.26 [kbps]
323:DRB.UEThpUl = 536.92 [kbps]
333:DRB.UEThpDl = 61190.30 [kbps]
334:DRB.UEThpUl = 423.29 [kbps]
344:DRB.UEThpDl = 70331.68 [kbps]
345:DRB.UEThpUl = 510.70 [kbps]
355:DRB.UEThpDl = 69218.83 [kbps]
356:DRB.UEThpUl = 489.86 [kbps]
366:DRB.UEThpDl = 66964.56 [kbps]
367:DRB.UEThpUl = 475.88 [kbps]
377:DRB.UEThpDl = 71602.49 [kbps]
378:DRB.UEThpUl = 488.74 [kbps]
388:DRB.UEThpDl = 76100.16 [kbps]
389:DRB.UEThpUl = 534.72 [kbps]
399:DRB.UEThpDl = 66005.91 [kbps]
400:DRB.UEThpUl = 468.80 [kbps]
410:DRB.UEThpDl = 70859.84 [kbps]
411:DRB.UEThpUl = 503.38 [kbps]
421:DRB.UEThpDl = 76687.50 [kbps]
422:DRB.UEThpUl = 543.34 [kbps]
432:DRB.UEThpDl = 68183.10 [kbps]
433:DRB.UEThpUl = 474.22 [kbps]
443:DRB.UEThpDl = 70527.82 [kbps]
444:DRB.UEThpUl = 480.36 [kbps]
454:DRB.UEThpDl = 62548.62 [kbps]
455:DRB.UEThpUl = 431.14 [kbps]
465:DRB.UEThpDl = 63337.21 [kbps]
466:DRB.UEThpUl = 445.38 [kbps]
476:DRB.UEThpDl = 68045.02 [kbps]
477:DRB.UEThpUl = 474.10 [kbps]
487:DRB.UEThpDl = 66525.62 [kbps]
488:DRB.UEThpUl = 460.52 [kbps]
498:DRB.UEThpDl = 72729.20 [kbps]
499:DRB.UEThpUl = 511.12 [kbps]
509:DRB.UEThpDl = 18280.22 [kbps]
510:DRB.UEThpUl = 116.68 [kbps]
619:DRB.UEThpDl = 203.66 [kbps]
620:DRB.UEThpUl = 8754.30 [kbps]
630:DRB.UEThpDl = 665.66 [kbps]
631:DRB.UEThpUl = 48192.71 [kbps]
641:DRB.UEThpDl = 759.88 [kbps]
642:DRB.UEThpUl = 60079.30 [kbps]
652:DRB.UEThpDl = 789.84 [kbps]
653:DRB.UEThpUl = 66316.11 [kbps]
663:DRB.UEThpDl = 791.68 [kbps]
664:DRB.UEThpUl = 66497.27 [kbps]
674:DRB.UEThpDl = 671.13 [kbps]
675:DRB.UEThpUl = 58077.35 [kbps]
685:DRB.UEThpDl = 676.19 [kbps]
686:DRB.UEThpUl = 58806.29 [kbps]
696:DRB.UEThpDl = 747.90 [kbps]
697:DRB.UEThpUl = 65783.80 [kbps]
707:DRB.UEThpDl = 691.80 [kbps]
708:DRB.UEThpUl = 66829.94 [kbps]
718:DRB.UEThpDl = 693.14 [kbps]
719:DRB.UEThpUl = 66245.38 [kbps]
729:DRB.UEThpDl = 659.01 [kbps]
730:DRB.UEThpUl = 59539.43 [kbps]
740:DRB.UEThpDl = 592.66 [kbps]
741:DRB.UEThpUl = 62921.33 [kbps]
751:DRB.UEThpDl = 675.62 [kbps]
752:DRB.UEThpUl = 67209.95 [kbps]
762:DRB.UEThpDl = 688.26 [kbps]
763:DRB.UEThpUl = 70856.71 [kbps]
773:DRB.UEThpDl = 610.58 [kbps]
774:DRB.UEThpUl = 66506.98 [kbps]
784:DRB.UEThpDl = 559.34 [kbps]
785:DRB.UEThpUl = 61668.98 [kbps]
795:DRB.UEThpDl = 607.30 [kbps]
796:DRB.UEThpUl = 65577.25 [kbps]
806:DRB.UEThpDl = 707.33 [kbps]
807:DRB.UEThpUl = 72084.66 [kbps]
817:DRB.UEThpDl = 570.21 [kbps]
818:DRB.UEThpUl = 66298.30 [kbps]
828:DRB.UEThpDl = 656.58 [kbps]
829:DRB.UEThpUl = 67969.20 [kbps]
839:DRB.UEThpDl = 612.91 [kbps]
840:DRB.UEThpUl = 71679.18 [kbps]
850:DRB.UEThpDl = 727.07 [kbps]
851:DRB.UEThpUl = 67309.91 [kbps]
861:DRB.UEThpDl = 643.10 [kbps]
862:DRB.UEThpUl = 67464.94 [kbps]
872:DRB.UEThpDl = 638.93 [kbps]
873:DRB.UEThpUl = 67138.51 [kbps]
883:DRB.UEThpDl = 611.85 [kbps]
884:DRB.UEThpUl = 63385.64 [kbps]
894:DRB.UEThpDl = 668.94 [kbps]
895:DRB.UEThpUl = 74613.53 [kbps]
905:DRB.UEThpDl = 668.79 [kbps]
906:DRB.UEThpUl = 71750.95 [kbps]
916:DRB.UEThpDl = 711.48 [kbps]
917:DRB.UEThpUl = 71452.84 [kbps]
927:DRB.UEThpDl = 716.22 [kbps]
928:DRB.UEThpUl = 73492.88 [kbps]
938:DRB.UEThpDl = 698.63 [kbps]
939:DRB.UEThpUl = 75010.76 [kbps]
949:DRB.UEThpDl = 617.56 [kbps]
950:DRB.UEThpUl = 53122.10 [kbps]
```

</details>

## Task 5 — Assemble the Procedure and Find Its Boundary (15 points)

### Step 1 — Full Message Sequence Chart (7 points)

The MSC uses the KPM xApp rather than the earlier Hello World xApp for E42 Setup. The E2 subscription in the successful repeat run is associated with request ID 1022 based on the sequence of the two recorded subscription/delete pairs; the E42 request ID is 1.

```mermaid
sequenceDiagram
    participant X as KPM xApp
    participant R as Near-RT RIC
    participant G as gNB (E2 Agent)
    Note over R,G: E2 interface
    G->>R: E2 Setup Request (gnb.log:110; ric.log:16)
    Note over R: Accept RAN Functions (ric.log:17-24)
    R->>G: E2 Setup Response (gnb.log:137)
    Note over X,R: E42 interface
    X->>R: E42 Setup Request (xapp-kpm.log:22)
    R->>X: E42 Setup Response (xapp-kpm.log:23)
    X->>R: RIC Subscription Request, Function 2 (xapp-kpm.log:26)
    R->>G: RIC Subscription Request, Function 2 (ric.log:38; gnb.log:36405-36406)
    G-->>R: RIC Subscription Response (inferred E2 leg; xapp-kpm.log:27)
    R->>X: RIC Subscription Response (xapp-kpm.log:27)
    loop Periodic KPM measurement reports
        G-->>R: RIC Indication (inferred E2 leg; xapp-kpm.log:327-336)
        R->>X: KPM Indication (xapp-kpm.log:327-336; 767-776)
    end
    opt Hypothetical control procedure - NOT observed
        X-->>R: RIC Control Request (absent)
        R-->>G: RIC Control Request (absent)
    end
```

Solid arrows indicate directly supported events. Dashed E2 response and indication arrows show the expected relay procedure inferred from the received xApp messages; separate E2-side log lines were not supplied. The dashed control arrows represent a hypothetical procedure, not an event observed in this run.

| Message | Direction | Experimental evidence |
|---|---|---|
| E2 Setup Request | gNB → RIC | `gnb.log:110`; `ric.log:16` |
| E2 Setup Response | RIC → gNB | `gnb.log:137` |
| E42 Setup Request | KPM xApp → RIC | `xapp-kpm.log:22` |
| E42 Setup Response | RIC → KPM xApp | `xapp-kpm.log:23` |
| RIC Subscription Request | KPM xApp → RIC → gNB | `xapp-kpm.log:26`; `ric.log:38`; `gnb.log:36405–36406` |
| RIC Subscription Response | gNB → RIC → KPM xApp | `xapp-kpm.log:27` (xApp reception observed; E2 leg inferred) |
| Periodic RIC Indication | gNB → RIC → KPM xApp | `xapp-kpm.log:327–336`, `767–776` (xApp reception observed; E2 leg inferred) |
| RIC Control Request | KPM xApp → RIC → gNB | Not observed |

### Original Task 5 screenshots

![alt text](image-17.png)

![alt text](image-18.png)

![alt text](image-16.png)

The screenshots above are retained in their original order and with their original file references.

### Step 2 — Separate capability, data and control (5 points)

| Claim | True in this lab? | Evidence |
|---|---|---|
| The gNB supports the KPM Service Model | Yes | `ric.log:17` — accepting RAN Function ID 2 (`ORAN-E2SM-KPM`). |
| The RIC knows this gNB exists | Yes | `ric.log:16` — E2 Setup Request received from Node ID 3584. |
| An xApp receives KPM measurements from this gNB | Yes | `xapp-kpm.log:327–336` — UE-level KPM Report 28; the connected node is identified in `xapp-hw.log:25–26`. |
| An xApp changed the gNB scheduler | No evidence of such an action | `xapp-kpm.log:1129–1130` — subscription deletion, not a control action; the control-message search across the four logs returned no matches. |

### Step 3 — The message that never appeared (3 points)

The hypothetical control procedure is marked in the MSC after the KPM monitoring exchange. A control-capable xApp could issue a RIC Control Request through the Near-RT RIC toward the gNB E2 Agent, but that action was not observed in this monitoring experiment.

**Question: Which log line proves that KPM data reached the xApp, and which absent event proves that no RAN control took place? Explain why the absence of that event is legitimate evidence in this lab.**

`xapp-kpm.log:327` shows the reception of KPM Indication 28, and lines 333–336 contain the reported throughput and PRB utilization. No RIC Control Request or corresponding control acknowledgement was observed in the collected logs. The Hello World and KPM monitoring xApps were used for node discovery and measurement subscriptions, not scheduler control. Therefore, the absence of control messages, together with the known monitoring-only procedure, supports the conclusion that no xApp-driven RAN control was observed in this experiment. The acceptance of RAN Function ID 3 (`ORAN-E2SM-RC`) in `ric.log:18` demonstrates an advertised control capability, not its execution.

```bash
ROOT="$HOME/openairinterface5g-v2.4.0"
grep -naEi 'RIC[ _-]+CONTROL|CONTROL[ _-]+REQUEST|CONTROL[ _-]+ACKNOWLEDGE' \
  "$ROOT"/lab7-artifacts/{gnb,ric,xapp-hw,xapp-kpm}.log \
  || echo "No RIC Control message found."
```

Observed output:

```text
No RIC Control message found.
```

The negative search result is supporting evidence rather than absolute proof of absence: it depends on the completeness of the logs and the search patterns used.

## Conclusion

The experiment verified E2 Setup, E42 Setup, E2 node discovery, KPM Subscription and periodic KPM Indications. The same gNB identity (`0xe00` = 3584) was observed in the configuration, RIC and xApp logs. The successful measurement session demonstrated that UE throughput and PRB utilization follow the direction of generated traffic. The observed procedure was limited to monitoring; no xApp-driven scheduler control was observed.
