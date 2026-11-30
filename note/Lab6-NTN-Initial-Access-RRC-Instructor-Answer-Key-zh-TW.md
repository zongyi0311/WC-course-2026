# Lab 6：NTN Initial Access 與 RRC Connection Setup（教師版）

> 僅供教師使用。對應學生文件：`Lab6-NTN-Initial-Access-RRC-Guide-zh-TW.md`。

## 1. 教學定位

本實驗在 Lab 5 的 terrestrial Initial Access/RRC 基礎上加入 OAI transparent LEO satellite channel。學生不需要自行設計 NTN 參數，而是從 log 與 PCAP 判讀：傳播延遲、Doppler 與 NTN timing compensation 存在時，UE 如何完成相同的 Random Access 與 RRC Connection Setup。

分析範圍到 `RRCSetupComplete` 與 `RRC_CONNECTED` 為止，不將 5GC Registration、PDU Session 或 UE IP 列入成功條件。

## 2. 學生應產生的檔案

本實驗要求學生依學生版第 4 節自行啟動 NTN 系統、收集 log 並產生 PCAP。教師不直接提供分析檔案；若個別學生執行失敗，才使用本次已驗證的參考 artifacts 協助排錯或補做分析。

本次已驗證的原始檔案為：

```text
LabNTN-run3-gnb.log
LabNTN-run3-ue.log
LabNTN-run3.raw
LabNTN-run3-macnr.pcap
```

學生自行執行時，應依手冊產生下列檔名：

```text
Lab6-NTN-gnb.log
Lab6-NTN-ue.log
Lab6-NTN-macnr.pcap
```

學生需保留自己的 `.raw`，並親自使用 `macpdu2wireshark` 產生 PCAP。繳交時是否要求 `.raw` 可由教師依檔案大小決定。

## 3. 已驗證的執行設定

### 3.1 gNB

使用 OAI 的 LEO NTN gNB 設定：

```text
ci-scripts/conf_files/gnb.sa.band254.u0.25prb.rfsim.ntn-leo.conf
```

課程環境覆寫值：

| 參數 | 值 |
|---|---:|
| MCC / MNC | `208 / 95` |
| TAC | `40960` |
| AMF | `192.168.70.133` |
| gNB N2/N3 host address | `192.168.70.129` |
| NR band | `254` |
| Numerology | `0` |
| PRB | `25` |

### 3.2 UE 關鍵 NTN 參數

| 參數 | 值 | 用途 |
|---|---:|---|
| `prop_delay` | `20 ms` | RFsimulator 的初始通道傳播延遲。 |
| `options` | `chanmod` | 啟用設定檔中的 LEO channel model。 |
| `ntn-initial-time-drift` | `-46 µs/s` | UE 在取得 SIB19 前使用的初始時間漂移補償。 |
| `initial-fo` | `57340 Hz` | Initial synchronization 前的下行 Doppler/頻偏初值。 |
| `cont-fo-comp` | `2` | 持續進行 NTN Doppler frequency compensation。 |

## 4. 教師重現指令

學生版第 4 節包含完整三終端指令。執行順序必須是：

```text
gNB 等待 T-tracer
→ 啟動 recorder
→ gNB 等待 RFsimulator client
→ 啟動 UE
```

教師應保留同一次執行產生的 gNB log、UE log 與 T-tracer raw，停止後再用 `macpdu2wireshark` 轉成 PCAP。

## 5. 本次成功執行的參考證據

`LabNTN-run3-ue.log` 已觀察到：

| 行號 | 實際證據 | 教師判讀 |
|---:|---|---|
| 52–58 | `SAT_LEO_TRANS: satellite orbit height 600.000000 km` | UE 已載入 LEO channel model。 |
| 59 | `propagation delay 20.000000 ms` | UE RFsimulator 啟用 20 ms 初始 delay。 |
| 72 | `Downlink delay 18.880148 ms, Doppler shift SAT->UE 57.341458 kHz` | LEO 模型正在動態計算下行 delay 與 Doppler。 |
| 83 | `Initial sync successful, PCI: 0` | UE 已完成 initial synchronization。 |
| 90 | `SIB1 decoded` | UE 已解碼 terrestrial/NR 共通接入資訊。 |
| 100 | `Found SIB19` | UE 已取得 NTN-specific system information。 |
| 106 | `k_offset: 40ms ... timing_advance_ntn ... DL Doppler ... UL Doppler` | UE 已依 NTN 資訊計算 timing 與 frequency compensation。 |
| 120 | `4-Step RA procedure succeeded` | contention-based Random Access 成功。 |
| 121 | `Received NR_RRCSetup` | UE 收到 gNB 的 RRC setup message。 |
| 123 | `State = NR_RRC_CONNECTED` | UE 的 RRC state 已轉為 Connected。 |
| 126 | `Generating RRCSetupComplete` | UE 產生 RRC Setup 完成回覆。 |

本次成功證據鏈為：

```text
LEO model loaded
→ dynamic delay and Doppler present
→ Initial sync successful
→ SIB1 decoded
→ SIB19 found and NTN compensation calculated
→ 4-Step RA succeeded
→ RRCSetup received
→ RRC_CONNECTED
→ RRCSetupComplete generated
```

以上只能證明 NTN RAN access 與 RRC setup 成功；不可直接推論 5GC Registration、PDU Session 或 IP connectivity 已成功。

### 5.1 Task 1：LEO Channel 與 Initial Synchronization 參考答案

**圖 1：UE 載入 LEO channel model、產生動態 delay/Doppler，並完成 initial synchronization。**

![圖 1：LEO channel model 與 initial synchronization 的 UE log 證據](image-12.png)

參考數值：

```text
Satellite orbit height = 600 km
Configured propagation delay = 20 ms
Observed downlink delay = 18.880148 ms
Observed DL Doppler shift = 57.341458 kHz
PCI = 0
```

參考回答：

1. Line 52–58 的 `SAT_LEO_TRANS` 與 `Model ... type SAT_LEO_TRANS allocated from config file` 證明 UE 已載入 LEO satellite channel model。畫面同時顯示衛星軌道高度為 600 km。
2. Line 59 的 `propagation delay 20.000000 ms` 是 RFsimulator 設定的初始通道延遲；line 72 的 `Downlink delay 18.880148 ms` 則是 LEO 模型根據當下衛星與 UE 幾何位置計算出的動態下行延遲。同一行的 `Doppler shift SAT->UE 57.341458 kHz` 是該時刻的動態下行 Doppler，因此這些即時值會隨模擬時間變化，不必與初始設定完全相同。
3. Line 83 的 `Initial sync successful, PCI: 0` 證明 UE 已找到目標 cell 並完成 initial synchronization；本次同步到的 cell PCI 為 0。這不等於 RRC connection 已完成，後面仍需取得系統資訊、執行 Random Access 並完成 RRC Setup。

評分參考：完整 log 截圖 3 分；五個數值正確 5 分；兩題解釋合理 7 分，共 15 分。

### 5.2 Task 2 / Step 1：MIB 與 SIB1 參考答案

**圖 2：Wireshark Frame 1 的 MIB。**

![圖 2：MAC-NR BCH transport 上的 MIB](image-13.png)

**圖 3：Wireshark Frame 2 的 SIB1。**

![圖 3：MAC-NR DL-SCH transport 上的 SIB1](image-14.png)

參考欄位：

```text
MIB frame number = 1
MIB transport channel = BCH
SIB1 frame number = 2
SIB1 transport channel = DL-SCH
SIB1 trackingAreaCode = 40960
```

參考回答：

1. MIB 與 SIB1 是 gNB 週期性廣播的 system information。UE 可能在任意時間開始搜尋 cell，因此 gNB 必須重複傳送，而不能假設 UE 已收到先前的一次廣播。本次只需從重複封包中各選一筆完整解碼的 MIB 與 SIB1。
2. NTN 改變的是傳播環境以及額外的 timing、Doppler 與衛星相關資訊，並沒有取代一般 NR cell access。UE 仍需先由 MIB 取得接收後續 system information 所需的基本實體層與控制資源資訊，再由 SIB1 取得 cell selection、PLMN、TAC、serving-cell common configuration 與其他共同接入資訊，之後才能依 cell 規則繼續 Random Access。NTN-specific 資訊則在下一步的 SIB19 中提供。

評分參考：兩張展開正確的截圖 4 分；五個欄位正確 3 分；兩題解釋合理 3 分，共 10 分。

### 5.3 Task 2 / Step 2：SIB19 參考答案

**圖 4：Wireshark Frame 18 的 SIB19 與 NTN configuration。**

![圖 4：SIB19 的 NTN timing 與 satellite ephemeris 資訊](image-15.png)

參考欄位：

```text
SIB19 frame number = 18
Transport channel = DL-SCH
ntn-UlSyncValidityDuration-r17 = s5
cellSpecificKoffset-r17 = 40
ta-Common-r17 = 4627000
ta-CommonDrift-r17 = -230000
ephemerisInfo-r17 type = positionVelocity-r17
```

畫面中的參考 ephemeris 值為：

```text
positionX-r17 = 0
positionY-r17 = -2166908
positionZ-r17 = 4910784
velocityVX-r17 = 0
velocityVY-r17 = 115246
velocityVZ-r17 = 50853
```

教師不需要求學生解釋每個 position/velocity 數值的編碼單位；本步重點是辨識 SIB19 提供 NTN-specific timing 與 satellite ephemeris assistance information。

**圖 5：UE 找到 SIB19，並依 NTN configuration 計算 timing 與 Doppler compensation。**

![圖 5：UE log 的 SIB19、K-offset、Timing Advance 與 Doppler 證據](image-16.png)

UE log 的對應證據為 line 100 的 `Found SIB19`，以及 line 106：

```text
k_offset: 40ms, N_Common_Ta: 18.824844ms,
drift: -46.086200µs/s, timing_advance_ntn: 289118 samples,
DL Doppler shift: 57.341174kHz, UL Doppler shift: 37.211914kHz
```

參考回答：

1. MIB 與 SIB1 提供一般 NR cell discovery、cell access 與 serving-cell common configuration；SIB19 額外提供 NTN-specific 的 uplink synchronization validity、K-offset、common TA、TA drift 與 satellite ephemeris 資訊。
2. LEO 衛星移動會使傳播距離持續改變，因而產生較長且動態變化的 delay 與 Doppler。UE 可利用 timing/drift 與衛星位置、速度資訊計算 NTN Timing Advance、排程時間補償及上下行 Doppler compensation。
3. Wireshark Frame 18 顯示 `cellSpecificKoffset-r17 = 40`，UE log line 106 顯示 `k_offset: 40ms`。本次 numerology 0 下，這兩項結果互相對應，能交叉證明 gNB 已透過 SIB19 廣播 K-offset，且 UE 已解析並採用該 NTN timing information。僅有 Wireshark SIB19 只能證明 gNB 廣播內容，不能單獨證明 UE 已套用。

評分參考：SIB19 Wireshark 截圖 3 分；UE log 截圖 2 分；七個欄位正確 5 分；三題解釋合理 5 分，共 15 分。

### 5.4 Task 3 / Step 1：Msg1 PRACH 參考答案

**圖 6：UE 第二次實際送出的 PRACH。**

![圖 6：UE 在 frame.slot 511.4 送出 preambleIndex 51](image-17.png)

完整 UE log 顯示兩次 PRACH transmission：

```text
第一次：frame.slot = 497.4，preambleIndex = 6
第二次：frame.slot = 511.4，preambleIndex = 51
```

**圖 7：gNB tracer 的 PRACH event。**

![圖 7：Wireshark Frame 1709 的 RAPID 51 PRACH event](image-18.png)

參考欄位：

```text
Number of PRACH transmissions in UE log = 2
Successful-chain PRACH frame.slot = 511.4
Successful-chain preambleIndex = 51
PRACH tracer frame number = 1709
RAPID = 51
RACH Attempt Number = 0
```

參考回答：

1. UE 第二次 PRACH 的 `preambleIndex = 51` 與 gNB tracer Frame 1709 的 `RAPID = 51` 相同。再結合下一個 Frame 1710 的 RAR RAPID 51，可將 UE-side Msg1、gNB tracer event 與 Msg2 串成同一次成功的 Random Access 證據鏈。
2. 不能宣稱第一次 PRACH 沒有送出，因為 UE log 已明確記錄在 `497.4` 送出 `preambleIndex = 6`。目前只能說本次 gNB trace 中沒有找到 RAPID 6，也沒有看到對應的 RAR；無法只靠缺少 tracer event 判定它在何處失敗。Frame 1709 的 `attempt=0` 是該 tracer event 顯示的欄位，不應直接解讀成整份 UE log 只送過一次 PRACH。

評分參考：兩張截圖 4 分；六個欄位正確 3 分；兩題解釋合理 3 分，共 10 分。

### 5.5 Task 3 / Step 2：Msg2 RAR 參考答案

**圖 8：gNB 對 RAPID 51 回覆的 Random Access Response。**

![圖 8：Wireshark Frame 1710 的 MAC-NR RAR](image-19.png)

參考欄位：

```text
RAR frame number = 1710
RA-RNTI = 61
RAPID = 51
Timing Advance = 0
Temporary C-RNTI = 21927（0x55a7）
```

參考回答：

1. RAR 的 `RAPID = 51` 與 UE 第二次 PRACH 的 `preambleIndex = 51`、Frame 1709 tracer event 的 `RAPID = 51` 相同，表示此 Msg2 是 gNB 對該 Msg1 preamble 的回應。
2. gNB 透過 RAR 指派 `Temporary C-RNTI = 21927 (0x55a7)`，讓 UE 在後續 contention-based Random Access/RRC procedure 中以此暫時識別值傳送訊息。下一步應在 Msg3 `RRCSetupRequest` 的 MAC context 中再次看到相同 RNTI。

評分參考：RAR 截圖 3 分；五個欄位正確 4 分；兩題解釋合理 3 分，共 10 分。

### 5.6 Task 4 / Step 1：Msg3 RRCSetupRequest 參考答案

**圖 9：UE 使用 RAR 分配的 Temporary C-RNTI 傳送 RRCSetupRequest。**

![圖 9：Wireshark Frame 1717 的 UL-CCCH RRCSetupRequest](image-20.png)

參考欄位：

```text
RRCSetupRequest frame number = 1717
Context RNTI = 21927
ue-Identity type = randomValue
establishmentCause = mo-Signalling
```

參考判讀：

- `MAC-NR UL-SCH` 與 `UL-CCCH-Message` 證明方向是 UE → gNB。
- `randomValue` 是此次 initial access 使用的暫時 UE identity，不是 IMSI。
- `mo-Signalling` 表示 UE 為 UE-originated signalling 發起 RRC connection establishment。

參考回答：

1. Frame 1717 的 `Context RNTI = 21927` 與 Frame 1710 RAR 的 `Temporary C-RNTI = 21927 (0x55a7)` 相同，表示 UE 使用 gNB 在 Msg2 分配的暫時識別值傳送 Msg3，兩個封包屬於同一次 Random Access/RRC procedure。
2. 不能。`RRCSetupRequest` 只證明 UE 已向 gNB 提出建立 RRC connection 的請求；仍需看到 gNB 的 `RRCSetup`、UE 的 `RRCSetupComplete`，並以 UE log 的 `RRC_CONNECTED` 狀態交叉確認。

評分參考：截圖 2 分；四個欄位正確 2 分；兩題解釋合理 2 分，共 6 分。

### 5.7 Task 4 / Step 2：Msg4 RRCSetup 參考答案

**圖 10：gNB 以 RRCSetup 回應 UE，並在同一筆下行訊息執行 contention resolution。**

![圖 10：Wireshark Frame 1718 的 DL-CCCH RRCSetup](image-21.png)

參考欄位：

```text
RRCSetup frame number = 1718
Context RNTI = 21927
rrc-TransactionIdentifier = 1
Contention Resolution present = Yes
SRB identity = 1
```

參考判讀：

- `MAC-NR DL-SCH` 與 `DL-CCCH-Message` 證明方向是 gNB → UE。
- `Context RNTI = 21927` 與 RAR、RRCSetupRequest 相同，表示仍屬於同一次接入程序。
- `srb-ToAddModList: 1 item`、`srb-Identity: 1` 表示 gNB 正在配置 SRB1。
- `masterCellGroup` 內含 UE 後續使用的 RLC、MAC、physical cell group 與 serving-cell dedicated configuration。

參考回答：

1. 此訊息是 gNB → UE 的 Msg4。gNB 以 `RRCSetup` 接受 UE 的 RRC connection request，並將建立 signalling connection 所需的設定下發給 UE。
2. `Contention Resolution` 表示 gNB 正在完成 contention-based Random Access 的競爭解決；同一筆訊息中的 `RRCSetup`、SRB1 與 `masterCellGroup` 則表示 gNB 同時下發 RRC signalling bearer 與 dedicated cell-group configuration。UE 收到並套用後，仍需回覆 `RRCSetupComplete`，程序才有完整的完成證據。

評分參考：截圖 2 分；五個欄位正確 2 分；兩題解釋合理 3 分，共 7 分。

### 5.8 Task 4 / Step 3：RRCSetupComplete 參考答案

**圖 11：UE 以 SRB1/UL-DCCH 回覆 RRCSetupComplete。**

![圖 11：Wireshark Frame 1738 的 RRCSetupComplete](image-22.png)

參考欄位：

```text
RRCSetupComplete frame number = 1738
Context RNTI = 21927
rrc-TransactionIdentifier = 1
selectedPLMN-Identity = 1
```

參考判讀：

- `MAC-NR UL-SCH`、RLC-NR `[UL]`、PDCP-NR `direction=Uplink` 與 `UL-DCCH-Message` 共同證明方向是 UE → gNB。
- 此訊息使用 SRB1；Wireshark 顯示它由 RLC fragments Frame 1731 與 Frame 1738 重組，因此最終完整解碼顯示在 Frame 1738。
- `dedicatedNAS-Message` 表示 UE 已能透過建立完成的 RRC signalling connection 承載後續 NAS message。

參考回答：

1. Frame 1738 的 `Context RNTI = 21927` 與 RAR 分配的 Temporary C-RNTI 相同；`rrc-TransactionIdentifier = 1` 也與 Frame 1718 RRCSetup 相同。兩項比對共同證明這是同一個 UE 對同一次 RRCSetup transaction 的完成回覆。
2. `RRCSetupComplete` 表示 RAN 端的 RRC Connection Setup 已完成。即使封包內含 `dedicatedNAS-Message`，也只能表示後續 NAS signalling 已被承載，不能直接證明 AMF 已完成 Registration、Authentication 或 PDU Session establishment。

評分參考：截圖 2 分；四個欄位正確 2 分；兩題解釋合理 3 分，共 7 分。

### 5.9 Task 4 / Step 4：RRC state 參考答案

**圖 12：UE log 的 Random Access 與 RRC Connection Setup 完成證據。**

![圖 12：UE 進入 NR_RRC_CONNECTED 並產生 RRCSetupComplete](image-23.png)

參考行號：

```text
4-Step RA procedure succeeded = line 120
Received NR_RRCSetup = line 121
State = NR_RRC_CONNECTED = line 123
Generating RRCSetupComplete = line 126
```

參考判讀：

- Line 120 只證明 contention-based Random Access 已完成。
- Line 121 證明 UE 已收到 gNB 的 `RRCSetup`。
- Line 123 證明 UE 的 RRC state 已轉為 `NR_RRC_CONNECTED`。
- Line 126 證明 UE 接著透過 SRB1/UL-DCCH 產生 `RRCSetupComplete`；此事件也可與 Wireshark Frame 1738 交叉驗證。

參考回答：

1. Random Access 成功只代表 UE 已取得接入所需的時序、上行資源與暫時識別值。此時 gNB 與 UE 之間的 RRC Setup request/response/complete 交換尚未全部獲得證明，因此不能只用 RAR 或 RA success 宣稱 RRC Connection Setup 完成。
2. `NR_RRC_CONNECTED` 證明 UE 已完成 RAN 端的 RRC connection establishment。它不等同於 AMF 已完成 Registration，也不證明 SMF/UPF 已建立 PDU Session 或 UE 已取得 IP；那些屬於後續 NAS/Core 程序。

評分參考：截圖 1 分；四個行號正確 2 分；兩題解釋合理 2 分，共 5 分。

### 5.10 Task 5：完整流程 MSC 參考答案

以下為可接受的參考流程。學生圖不必使用相同工具，但訊息順序、方向與證據必須一致。

```mermaid
sequenceDiagram
    participant UE
    participant gNB

    Note over UE,gNB: SAT_LEO_TRANS, 600 km, propagation delay 20 ms, Doppler shift
    Note over UE: Cell Search / Initial Synchronization (UE log line 83)
    gNB-->>UE: MIB (PCAP Frame 1)
    gNB-->>UE: SIB1 (PCAP Frame 2)
    gNB-->>UE: SIB19 / NTN configuration (PCAP Frame 18)
    Note over UE: Apply Koffset, Common TA and Doppler compensation
    UE->>gNB: Msg1 PRACH, RAPID 51 (PCAP Frame 1709)
    gNB->>UE: Msg2 RAR, Temp C-RNTI 0x55a7 (PCAP Frame 1710)
    UE->>gNB: Msg3 RRCSetupRequest (PCAP Frame 1717)
    gNB->>UE: Msg4 RRCSetup + Contention Resolution (PCAP Frame 1718)
    UE->>gNB: RRCSetupComplete (PCAP Frame 1738)
    Note over UE: State = NR_RRC_CONNECTED (UE log line 123)
```

參考說明：UE 先在含衛星傳播延遲與都卜勒位移的通道中完成小區搜尋及同步，再讀取 MIB、SIB1 與含 NTN timing/ephemeris 資訊的 SIB19。UE 套用 NTN timing compensation 後執行四步 Random Access，取得 Temporary C-RNTI，接著交換 RRCSetupRequest、RRCSetup 與 RRCSetupComplete，最後進入 `NR_RRC_CONNECTED`。此流程只證明 RAN 端 RRC 連線完成，不等於 Core registration 或 PDU session 已完成。

評分參考：流程順序 5 分；方向與角色 4 分；證據標示 4 分；說明 2 分，共 15 分。

## 6. 已確認的常見錯誤

### UE 持續顯示 `pbch not decoded`

本次第一次執行曾出現：

```text
Initial sync: pbch not decoded
synch Failed
```

當時 UE 雖已連到 RFsimulator server，但 UE command line 缺少：

```bash
--rfsimulator.[0].prop_delay 20
--rfsimulator.[0].options chanmod
```

其結果是 gNB 端已套用 LEO 模型，但 UE 下行端沒有載入相同的 delay/Doppler channel model；UE 使用 `initial-fo` 補償後仍無法正確解碼 PBCH。

修正後，UE log 應在 initial synchronization 前出現：

```text
SAT_LEO_TRANS
propagation delay 20.000000 ms
Downlink delay ... Doppler shift SAT->UE ...
```

因此教師檢查失敗案例時，應先確認 channel model 是否真的載入，不應先將問題歸因於 Core。

## 7. PCAP 參考索引

本次 PCAP 已完成驗證，可使用下表快速定位各階段：

| 階段 | 主要證據 | Frame number |
|---|---|---:|
| MIB | Wireshark MAC-NR / NR-RRC | Frame 1 |
| SIB1 | Wireshark MAC-NR / NR-RRC | Frame 2 |
| SIB19 | Wireshark MAC-NR / NR-RRC | Frame 18 |
| Msg1 PRACH | UE log 與 tracer event | Frame 1709（成功鏈） |
| Msg2 RAR | Wireshark MAC-NR | Frame 1710 |
| Msg3 RRCSetupRequest | Wireshark NR-RRC | Frame 1717 |
| Msg4 RRCSetup | Wireshark NR-RRC | Frame 1718 |
| RRCSetupComplete | Wireshark NR-RRC | Frame 1738 |
