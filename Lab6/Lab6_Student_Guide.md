och = 46 ms, computed timing_advance = 286073 samples
335:[NR_RRC] Found SIB19
338:[PHY]    k_offset = 40 ms (40 slots), total_ta_ms = 36.973152 ms, total_ta_drift = -92.167377 µs/s, total_ta_drift_variant = 0.044320 µs/s², ms_since_epoch = 45 ms, computed timing_advance = 283921 samples
391:[NR_RRC] SIB1 decoded
395:[NR_RRC] Found SIB19
398:[PHY]    k_offset = 40 ms (40 slots), total_ta_ms = 36.869932 ms, total_ta_drift = -92.166361 µs/s, total_ta_drift_variant = 0.044322 µs/s², ms_since_epoch = 44 ms, computed timing_advance = 283129 samples
535:[NR_RRC] Found SIB19
538:[PHY]    k_offset = 40 ms (40 slots), total_ta_ms = 36.589747 ms, total_ta_drift = -92.162177 µs/s, total_ta_drift_variant = 0.044326 µs/s², ms_since_epoch = 45 ms, computed timing_advance = 280977 samples
547:[NR_RRC] Found SIB19
552:[PHY]    k_offset = 40 ms (40 slots), total_ta_ms = 36.309579 ms, total_ta_drift = -92.157553 µs/s, total_ta_drift_variant = 0.044333 µs/s², ms_since_epoch = 45 ms, computed timing_advance = 278825 samples
609:[NR_RRC] SIB1 decoded
613:[NR_RRC] Found SIB19
616:[PHY]    k_offset = 40 ms (40 slots), total_ta_ms = 36.221102 ms, total_ta_drift = -92.155647 µs/s, total_ta_drift_variant = 0.044335 µs/s², ms_since_epoch = 44 ms, computed timing_advance = 278146 samples
749:[NR_RRC] Found SIB19
752:[PHY]    k_offset = 40 ms (40 slots), total_ta_ms = 35.940961 ms, total_ta_drift = -92.149331 µs/s, total_ta_drift_variant = 0.044363 µs/s², ms_since_epoch = 45 ms, computed timing_advance = 275994 samples
762:[NR_RRC] Found SIB19
765:[PHY]    k_offset = 40 ms (40 slots), total_ta_ms = 35.660839 ms, total_ta_drift = -92.141543 µs/s, total_ta_drift_variant = 0.044372 µs/s², ms_since_epoch = 45 ms, computed timing_advance = 273843 samples
815:[NR_RRC] SIB1 decoded
819:[NR_RRC] Found SIB19
822:[PHY]    k_offset = 40 ms (40 slots), total_ta_ms = 35.572386 ms, total_ta_drift = -92.138974 µs/s, total_ta_drift_variant = 0.044375 µs/s², ms_since_epoch = 45 ms, computed timing_advance = 273164 samples
955:[NR_RRC] Found SIB19
958:[PHY]    k_offset = 40 ms (40 slots), total_ta_ms = 35.292299 ms, total_ta_drift = -92.129858 µs/s, total_ta_drift_variant = 0.044406 µs/s², ms_since_epoch = 45 ms, computed timing_advance = 271013 samples
967:[NR_RRC] Found SIB19
(base) lucy@lucy-virtual-machine:~/openairinterface5g-v2.4.0$ grep -nEi \
'PRACH|preamble|RA-RNTI|RAR|random access|4-Step RA' \
lab6-artifacts/Lab6-NTN-ue.log | head -n 60
114:[NR_MAC] PRACH scheduler: Selected RO Frame 785, Slot 4, Symbol 6, Fdm 0
115:[PHY]    PRACH [UE 0] in frame.slot 785.4, placing PRACH in position 728, Msg1/MsgA-Preamble frequency start 0 (k1 0), preamble_offset 10, first_nonzero_root_idx 0, preambleIndex = 42
116:[MAC]    [UE 0] RAR reception failed
117:[NR_MAC] PRACH scheduler: Selected RO Frame 799, Slot 4, Symbol 0, Fdm 0
118:[PHY]    PRACH [UE 0] in frame.slot 799.4, placing PRACH in position 728, Msg1/MsgA-Preamble frequency start 0 (k1 0), preamble_offset 1, first_nonzero_root_idx 0, preambleIndex = 6
119:[PHY]    [UE 0] RAR-Msg2 decoded
120:[NR_MAC] [UE 0][RAPROC][RA-RNTI 0039] Got BI RAR subPDU 5 ms
121:[NR_MAC] [UE 0][RAPROC][RA-RNTI 0039] Got RAPID RAR subPDU
122:[NR_MAC] [UE 0][RAPROC][800.1] Received RAR preamble (7) doesn't match the intended RAPID (6)
123:[MAC]    [UE 0] RAR reception failed
124:[NR_MAC] PRACH scheduler: Selected RO Frame 809, Slot 4, Symbol 4, Fdm 0
125:[PHY]    PRACH [UE 0] in frame.slot 809.4, placing PRACH in position 728, Msg1/MsgA-Preamble frequency start 0 (k1 0), preamble_offset 15, first_nonzero_root_idx 0, preambleIndex = 63
126:[PHY]    [UE 0] RAR-Msg2 decoded
127:[NR_MAC] [UE 0][RAPROC][RA-RNTI 003d] Got BI RAR subPDU 5 ms
128:[NR_MAC] [UE 0][RAPROC][RA-RNTI 003d] Got RAPID RAR subPDU
129:[NR_MAC] [UE 0][RAPROC][810.1] Received RAR preamble (61) doesn't match the intended RAPID (63)
130:[MAC]    [UE 0] RAR reception failed
131:[NR_MAC] PRACH scheduler: Selected RO Frame 819, Slot 4, Symbol 10, Fdm 0
132:[PHY]    PRACH [UE 0] in frame.slot 819.4, placing PRACH in position 728, Msg1/MsgA-Preamble frequency start 0 (k1 0), preamble_offset 3, first_nonzero_root_idx 0, preambleIndex = 14
133:[MAC]    [UE 0] RAR reception failed
134:[NR_MAC] PRACH scheduler: Selected RO Frame 829, Slot 4, Symbol 2, Fdm 0
135:[PHY]    PRACH [UE 0] in frame.slot 829.4, placing PRACH in position 728, Msg1/MsgA-Preamble frequency start 0 (k1 0), preamble_offset 5, first_nonzero_root_idx 0, preambleIndex = 23
136:[MAC]    [UE 0] RAR reception failed
137:[NR_MAC] PRACH scheduler: Selected RO Frame 839, Slot 4, Symbol 6, Fdm 0
138:[PHY]    PRACH [UE 0] in frame.slot 839.4, placing PRACH in position 728, Msg1/MsgA-Preamble frequency start 0 (k1 0), preamble_offset 11, first_nonzero_root_idx 0, preambleIndex = 45
139:[PHY]    [UE 0] RAR-Msg2 decoded
140:[NR_MAC] [UE 0][RAPROC][RA-RNTI 003f] Got BI RAR subPDU 5 ms
141:[NR_MAC] [UE 0][RAPROC][RA-RNTI 003f] Got RAPID RAR subPDU
142:[NR_MAC] [UE 0][RAPROC][840.3] Received RAR preamble (44) doesn't match the intended RAPID (45)
143:[MAC]    [UE 0] RAR reception failed
144:[NR_MAC] PRACH scheduler: Selected RO Frame 849, Slot 4, Symbol 2, Fdm 0
145:[PHY]    PRACH [UE 0] in frame.slot 849.4, placing PRACH in position 728, Msg1/MsgA-Preamble frequency start 0 (k1 0), preamble_offset 11, first_nonzero_root_idx 0, preambleIndex = 47
148:[MAC]    [UE 0] RAR reception failed
149:[NR_MAC] PRACH scheduler: Selected RO Frame 859, Slot 4, Symbol 6, Fdm 0
150:[PHY]    PRACH [UE 0] in frame.slot 859.4, placing PRACH in position 728, Msg1/MsgA-Preamble frequency start 0 (k1 0), preamble_offset 5, first_nonzero_root_idx 0, preambleIndex = 20
151:[MAC]    [UE 0] RAR reception failed
152:[NR_MAC] PRACH scheduler: Selected RO Frame 869, Slot 4, Symbol 0, Fdm 0
153:[PHY]    PRACH [UE 0] in frame.slot 869.4, placing PRACH in position 728, Msg1/MsgA-Preamble frequency start 0 (k1 0), preamble_offset 1, first_nonzero_root_idx 0, preambleIndex = 4
154:[PHY]    [UE 0] RAR-Msg2 decoded
155:[NR_MAC] [UE 0][RAPROC][RA-RNTI 0039] Got BI RAR subPDU 5 ms
156:[NR_MAC] [UE 0][RAPROC][RA-RNTI 0039] Got RAPID RAR subPDU
157:[NR_MAC] [UE 0][RAPROC][870.1] Received RAR preamble (5) doesn't match the intended RAPID (4)
158:[MAC]    [UE 0] RAR reception failed
159:[NR_MAC] PRACH scheduler: Selected RO Frame 879, Slot 4, Symbol 10, Fdm 0
160:[PHY]    PRACH [UE 0] in frame.slot 879.4, placing PRACH in position 728, Msg1/MsgA-Preamble frequency start 0 (k1 0), preamble_offset 9, first_nonzero_root_idx 0, preambleIndex = 37
161:[PHY]    [UE 0] RAR-Msg2 decoded
162:[NR_MAC] [UE 0][RAPROC][RA-RNTI 0043] Got BI RAR subPDU 5 ms
163:[NR_MAC] [UE 0][RAPROC][RA-RNTI 0043] Got RAPID RAR subPDU
164:[NR_MAC] [UE 0][RAPROC][880.1] Received RAR preamble (38) doesn't match the intended RAPID (37)
165:[MAC]    [UE 0] RAR reception failed
193:[NR_MAC] PRACH scheduler: Selected RO Frame 917, Slot 4, Symbol 0, Fdm 0
194:[PHY]    PRACH [UE 0] in frame.slot 917.4, placing PRACH in position 728, Msg1/MsgA-Preamble frequency start 0 (k1 0), preamble_offset 9, first_nonzero_root_idx 0, preambleIndex = 38
195:[PHY]    [UE 0] RAR-Msg2 decoded
196:[NR_MAC] [UE 0][RAPROC][RA-RNTI 0039] Got BI RAR subPDU 5 ms
197:[NR_MAC] [UE 0][RAPROC][RA-RNTI 0039] Got RAPID RAR subPDU
198:[NR_MAC] [UE 0][RAPROC][918.1] Received RAR preamble (37) doesn't match the intended RAPID (38)
199:[MAC]    [UE 0] RAR reception failed
200:[NR_MAC] PRACH scheduler: Selected RO Frame 927, Slot 4, Symbol 6, Fdm 0
201:[PHY]    PRACH [UE 0] in frame.slot 927.4, placing PRACH in position 728, Msg1/MsgA-Preamble frequency start 0 (k1 0), preamble_offset 3, first_nonzero_root_idx 0, preambleIndex = 15
202:[PHY]    [UE 0] RAR-Msg2 decoded
(base) lucy@lucy-virtual-machine:~/openairinterface5g-v2.4.0$ grep -nEi \
'PRACH|preamble|RA-RNTI|RAR|Msg2|Msg3|random access' \
lab6-artifacts/Lab6-NTN-gnb.log | tail -n 60
3636:[PHY]    prach_I0 = 0.0 dB
3637:[PHY]    prach_I0 = 0.0 dB
3638:[PHY]    prach_I0 = 0.0 dB
3639:[PHY]    prach_I0 = 0.0 dB
3640:[PHY]    prach_I0 = 0.0 dB
3641:[PHY]    prach_I0 = 0.0 dB
3658:[PHY]    prach_I0 = 0.0 dB
3659:[PHY]    prach_I0 = 0.0 dB
3660:[PHY]    prach_I0 = 0.0 dB
3661:[PHY]    prach_I0 = 0.0 dB
3662:[PHY]    prach_I0 = 0.0 dB
3663:[PHY]    prach_I0 = 0.0 dB
3680:[PHY]    prach_I0 = 0.0 dB
3681:[PHY]    prach_I0 = 0.0 dB
3682:[PHY]    prach_I0 = 0.0 dB
3683:[PHY]    prach_I0 = 0.0 dB
3684:[PHY]    prach_I0 = 0.0 dB
3685:[PHY]    prach_I0 = 0.0 dB
3702:[PHY]    prach_I0 = 0.0 dB
3703:[PHY]    prach_I0 = 0.0 dB
3704:[PHY]    prach_I0 = 0.0 dB
3705:[PHY]    prach_I0 = 0.0 dB
3706:[PHY]    prach_I0 = 0.0 dB
3707:[PHY]    prach_I0 = 0.0 dB
3724:[PHY]    prach_I0 = 0.0 dB
3725:[PHY]    prach_I0 = 0.0 dB
3726:[PHY]    prach_I0 = 0.0 dB
3727:[PHY]    prach_I0 = 0.0 dB
3728:[PHY]    prach_I0 = 0.0 dB
3729:[PHY]    prach_I0 = 0.0 dB
3746:[PHY]    prach_I0 = 0.0 dB
3747:[PHY]    prach_I0 = 0.0 dB
3748:[PHY]    prach_I0 = 0.0 dB
3749:[PHY]    prach_I0 = 0.0 dB
3750:[PHY]    prach_I0 = 0.0 dB
3751:[PHY]    prach_I0 = 0.0 dB
3768:[PHY]    prach_I0 = 0.0 dB
3769:[PHY]    prach_I0 = 0.0 dB
3770:[PHY]    prach_I0 = 0.0 dB
3771:[PHY]    prach_I0 = 0.0 dB
3772:[PHY]    prach_I0 = 0.0 dB
3773:[PHY]    prach_I0 = 0.0 dB
3790:[PHY]    prach_I0 = 0.0 dB
3791:[PHY]    prach_I0 = 0.0 dB
3792:[PHY]    prach_I0 = 0.0 dB
3793:[PHY]    prach_I0 = 0.0 dB
3794:[PHY]    prach_I0 = 0.0 dB
3795:[PHY]    prach_I0 = 0.0 dB
3812:[PHY]    prach_I0 = 0.0 dB
3813:[PHY]    prach_I0 = 0.0 dB
3814:[PHY]    prach_I0 = 0.0 dB
3815:[PHY]    prach_I0 = 0.0 dB
3816:[PHY]    prach_I0 = 0.0 dB
3817:[PHY]    prach_I0 = 0.0 dB
3834:[PHY]    prach_I0 = 0.0 dB
3835:[PHY]    prach_I0 = 0.0 dB
3836:[PHY]    prach_I0 = 0.0 dB
3837:[PHY]    prach_I0 = 0.0 dB
3838:[PHY]    prach_I0 = 0.0 dB
3839:[PHY]    prach_I0 = 0.0 dB
(base) lucy@lucy-virtual-machine:~/openairinterface5g-v2.4.0$ grep -nE \
'4-Step RA procedure succeeded|Received NR_RRCSetup|State = NR_RRC_CONNECTED|Generating RRCSetupComplete' \
lab6-artifacts/Lab6-NTN-ue.log