# Lab 5：從 Initial Access 到 RRC Connection Setup（教師版）

> 僅供教師使用。對應學生文件：`Lab5-Initial-Access-RRC-Guide-zh-TW.md`。

## 1. 教學定位

本實驗的範圍是 UE 從搜尋 cell 到進入 `RRC_CONNECTED`。它不是 Lab 1 的 5GC Registration 或 PDU Session 實驗。

```text
Lab 5：RAN access / RRC connection
Lab 1：NAS registration / authentication / PDU session
```

學生應學會以 UE log 與 OAI tracer 產生的 MAC-NR PCAP 建立下列證據鏈：

```text
Cell search / synchronization
→ MIB / SIB1
→ PRACH / RAR / contention resolution
→ RRCSetupRequest / RRCSetup / RRCSetupComplete
→ RRC_CONNECTED
```
![alt text](image-4.png)
## 2. 教師提供檔案

發給學生同一次成功執行所產生的：

```text
Lab5-ue.log
Lab5-gnb.log
Lab5-macnr.pcap
```

`Lab5-macnr.pcap` 是透過 OAI T tracer 與 `macpdu2wireshark -to-file` 產生的 MAC-NR-FRAMED trace，不是一般 N2/IP PCAP。

## 3. 工具可觀察範圍

| 程序 | 建議主要證據 | 教師說明 |
|---|---|---|
| Cell Search、initial synchronization | UE log | 這是 PHY/RRC 軟體狀態；不是可展開的 RRC PDU。 |
| MIB、SIB1 | Wireshark | MAC-NR trace 可解碼 BCCH/RRC。 |
| Msg1 PRACH | UE log | gNB-only trace 不應要求學生必然找到 Msg1。 |
| Msg2 RAR | Wireshark | Frame 490 的 `MAC-NR RAR`；`RAPID = 16` 對應 Msg1 的 `preambleIndex = 16`。 |
| Msg3 RRCSetupRequest | Wireshark | UE → gNB，UL-CCCH。 |
| RRCSetup | Wireshark | gNB → UE，DL-CCCH。 |
| RRCSetupComplete | Wireshark 或 UE log | UE → gNB；RLC reassembly/版本可能影響 Wireshark 顯示。 |
| RRC_CONNECTED | UE log | UE 狀態機的最終證據。 |

不要將 `RRC_CONNECTED` 說成 5GC 已完成 Registration 或 UE 已取得 IP。

## 4. 教師參考執行資料（逐步填寫）

> 本節保留給本課程實際環境的參考答案。完成一次成功執行後，依序貼入 log 摘錄、Wireshark frame number 與截圖檔名。不要把 frame number 當成所有學生都應得到的固定答案。

| 階段 | 參考檔案與證據 | 行號 / frame | 截圖檔名 | 教師核對重點 |
|---|---|---:|---|---|
| Cell Search | `Lab5-ue.log`：`Starting cell search with center freq: 3619200000, bandwidth: 106` | 56 | 圖 1 | UE 開始搜尋可用的 NR cell。 |
| Initial sync | `Lab5-ue.log`：`Initial sync successful, PCI: 0` | 63 | 圖 1 | UE 已與 PCI 0 的 cell 完成 initial synchronization。 |
| MIB | `Lab5-macnr.pcap` Frame 2：`BCCH-BCH-Message → mib` | Frame 2 | 圖 3 | gNB trace 有廣播 MIB。`pdcch-ConfigSIB1` 提供 UE 尋找 SIB1 的控制配置索引；不可宣稱 UE 收到的必為 Frame 2。 |
| SIB1 | `Lab5-macnr.pcap` Frame 1 顯示下行 SIB1；`Lab5-ue.log`：`SIB1 decoded` | Frame 1 / line 71 | 圖 2 | gNB trace 有送出 SIB1，且 UE 成功解碼 SIB1；不可宣稱 UE 收到的必為 Frame 1。 |
| Msg1 PRACH | `Lab5-ue.log`：選定 PRACH occasion、RO frame/slot，並送出 preamble；`Lab5-macnr.pcap`：`MAC-LTE RACH Preamble chosen` | lines 79–81 / Frame 489 | 圖 4 + Wireshark PRACH event | UE 在 frame 553、slot 19 發送 Msg1 PRACH；UE log 的 `preambleIndex = 16` 與 gNB tracer 的 `RAPID = 16` 相符。 |
| Msg2 RAR | `Lab5-macnr.pcap`：`MAC-NR RAR (RA-RNTI=271) (RAPID=16 TA=0 Temp C-RNTI=61982)` | Frame 490 | 圖 5 | `RAPID = 16` 與 Msg1 的 `preambleIndex = 16` 相符，表示 gNB 正在回應此接入請求。 |
| Msg3 RRCSetupRequest | `Lab5-macnr.pcap`：`UL-SCH → UL-CCCH-Message → rrcSetupRequest` | Frame 491 | 圖 6 | `Context RNTI = 61982` 與 RAR 的 `Temporary C-RNTI = 61982` 相同；UE → gNB。 |
| RRCSetup | `Lab5-macnr.pcap`：`DL-SCH (Contention Resolution) → DL-CCCH-Message → rrcSetup` | Frame 492 | 圖 7 | `Context RNTI = 61982`；gNB 以 RRCSetup 接受 UE 的請求，並配置 SRB1 等 dedicated RRC resources。 |
| RRCSetupComplete | `Lab5-macnr.pcap`：`UL-SCH → UL-DCCH-Message → rrcSetupComplete` | Frame 498 | 圖 8 | UE 使用相同 RNTI 與 transaction ID 回覆 gNB，確認已完成 RRC setup。 |
| RRC_CONNECTED | `Lab5-ue.log`：`4-Step RA procedure succeeded`、`Received NR_RRCSetup`、`State = NR_RRC_CONNECTED`、`Generating RRCSetupComplete` | lines 87–93 | 圖 9 | UE log 從 RA 成功一路記錄到 RRC state transition。 |

**圖 1：Cell Search 與 initial synchronization 的 UE log 證據。**

![圖 1：UE 開始搜尋 cell，並與 PCI 0 完成 initial synchronization](image.png)

**Task 1 / Step 1 教師參考填答：**

1. UE log 顯示 UE 開始搜尋可用 cell，接著完成 initial synchronization。
2. 同步成功的 cell `PCI = 0`。
3. 此結果表示 UE 已找到目標 cell 並完成初始同步，因而可以接收該 cell 後續廣播的系統資訊。

**圖 2：gNB tracer 記錄的下行 SIB1。Wireshark 的 MAC-NR 與 NR RRC dissector 將此 trace 顯示為 `BCCH-DL-SCH-Message → systemInformationBlockType1`。**

![圖 2：Wireshark 顯示 gNB 下行 SIB1 的 RRC 結構](image-2.png)

**圖 3：gNB tracer 記錄的 MIB。Wireshark 的 dissector 顯示 `BCCH-BCH-Message → mib`；其中 `pdcch-ConfigSIB1` 協助 UE 尋找 SIB1。**

![圖 3：Wireshark 顯示 gNB 廣播的 MIB](image-3.png)

**Task 1 / Step 2 教師參考填答：**

1. MIB 證據為 Wireshark Frame 2：`BCCH-BCH-Message → mib`；SIB1 證據為 Frame 1：`BCCH-DL-SCH-Message → systemInformationBlockType1`。UE log 第 71 行的 `SIB1 decoded` 證明 UE 成功解碼某一筆 gNB 廣播的 SIB1。
2. MIB 提供 UE 接收系統資訊所需的基本設定；本例的 `pdcch-ConfigSIB1` 指向 UE 尋找 SIB1 scheduling/control information 所需的預定義配置。
3. SIB1 提供 cell selection、cell access 與 serving-cell common configuration 等共同接入資訊，讓 UE 知道如何依此 cell 的規則繼續接入。

**圖 4：UE log 的 Msg1 PRACH 證據。UE 選定 PRACH occasion 後，在 frame 553、slot 19 發送 preamble。**

![圖 4：UE 選定並發送 PRACH preamble](image-4.png)

**Task 1 / Step 3 教師參考填答：**

1. PRACH 是四步 Random Access 的 **Msg1**。
2. UE 在 `frame.slot = 553.19` 發送，使用 `preambleIndex = 16`。
3. Wireshark Frame **489** 顯示 `MAC-LTE RACH Preamble chosen for UE 0`，其 `RAPID = 16`、`RACH Attempt Number = 0`。這個 RAPID 與 UE log 的 `preambleIndex = 16` 相同，將 UE-side 與 gNB-side 的 Msg1 證據串起來。
4. 此時尚未能只靠 Msg1 證明 gNB 已成功回應；下一步仍需以 RAR（Msg2）確認。

**圖 5：gNB 的 Msg2 Random Access Response。**

![圖 5：Wireshark 顯示 MAC-NR RAR](image-5.png)

**Task 1 / Step 4 教師參考填答：**

1. RAR 位於 Wireshark Frame 490，是 gNB → UE 的 Msg2。
2. `RAPID = 16`，`Temporary C-RNTI = 61982`。
3. `RAPID = 16` 與 Step 3 的 `preambleIndex = 16` 相同，表示此 RAR 回應的是 UE 以 preamble 16 發出的 Msg1。`TA = 0` 是此 RFSIM 執行的 timing advance 值；學生不需進一步分析其數值。

**圖 6：UE 送出的 Msg3 RRCSetupRequest。**

![圖 6：Wireshark 顯示 UL-CCCH 的 RRCSetupRequest](image-6.png)

**Task 2 / Step 1 教師參考填答：**

1. Frame number 為 **491**；`Context RNTI = 61982`；`ue-Identity type = randomValue`；`establishmentCause = mo-Signalling`。
2. `Context RNTI = 61982` 與 Frame 490 RAR 的 `Temporary C-RNTI = 61982` 相同，表示 UE 正使用 gNB 在 Msg2 指派的暫時識別值傳送 Msg3。
3. `UL-SCH` 與 `UL-CCCH-Message` 都表示上行共同控制訊息，因此方向是 UE → gNB。
4. 不可宣稱 RRC connection 已建立完成。這只證明 UE 提出 RRC setup 請求；仍須看到 gNB 的 RRCSetup 與 UE 的 RRCSetupComplete。

**圖 7：gNB 回覆的 Msg4 RRCSetup。**

![圖 7：Wireshark 顯示 DL-CCCH 的 RRCSetup](image-7.png)

**Task 2 / Step 2 教師參考填答：**

1. Frame number 為 **492**；`Context RNTI = 61982`；`rrc-TransactionIdentifier = 1`。
2. `Context RNTI = 61982` 與 Frame 490 RAR 的 `Temporary C-RNTI = 61982` 相同，串起同一次接入程序。
3. 畫面的 `Contention Resolution` 顯示 gNB 正在完成 contention resolution；`rrcSetup`、`srb-ToAddModList: 1 item` 與 `masterCellGroup` 顯示 gNB 接受 UE 的請求並下發 RRC/signalling bearer 與 cell-group 相關設定，而非要求 UE 重新開始接入。

**圖 8：UE 以 SRB1 回覆的 RRCSetupComplete。**

![圖 8：Wireshark 顯示 UL-DCCH 的 RRCSetupComplete](image-9.png)

**Task 2 / Step 3 教師參考填答：**

1. Frame number 為 **498**；`Context RNTI = 61982`；`rrc-TransactionIdentifier = 1`。
2. `Context RNTI = 61982` 仍與 Frame 490 RAR 指派的 `Temporary C-RNTI = 61982` 相同；transaction ID `1` 也與 Frame 492 的 RRCSetup 相同。因此這是同一次 RRCSetup 的完成回覆。
3. `dedicatedNAS-Message` 內可見 NAS PDU，表示 UE 已能藉由建立完成的 RRC signalling 送出後續 NAS 訊息；但它**不**代表 5GC registration 或 PDU session 已成功。

**Task 2 / Step 4 教師參考填答：**

**圖 9：UE log 的 Random Access 成功與 RRC state transition 證據。**

![圖 9：UE 記錄四步 Random Access 成功並進入 NR_RRC_CONNECTED](image-11.png)

1. `4-Step RA procedure succeeded` 位於 line **87**；`State = NR_RRC_CONNECTED` 位於 line **90**。
2. line 87 表示 contention resolution 已成功；line 88 表示 UE 收到 gNB 的 `NR_RRCSetup`；line 90 表示 UE 狀態機已進入 `NR_RRC_CONNECTED`；line 93 則顯示 UE 產生 `RRCSetupComplete`。
3. 只收到 RAR 只能證明 gNB 對某個 PRACH preamble 做出 Msg2 回應。此時尚未證明 contention resolution 成功、gNB 已下發 RRCSetup，或 UE 已回覆 RRCSetupComplete，因此不能證明接入完成。

## 5. Task 1：從 Cell Search 到 Msg2 RAR — 35 分

滿分答案應建立下列前半段順序：

```text
Cell search / initial synchronization
→ MIB / SIB1
→ Msg1 PRACH
→ Msg2 RAR
```
不要求每個學生都從 PCAP 找到同一個 RAR frame；但必須從自己的 UE log 或 PCAP 提出合理證據。學生應比較 Msg1 的 preamble index 與 RAR 的 RAPID；本參考執行中兩者皆為 16。

## 6. Task 2：完成 Random Access 與 RRC Connection Setup — 40 分

| 訊息 | 正確方向 | 正確解釋 |
|---|---|---|
| `RRCSetupRequest` | UE → gNB | UE 使用 UL-CCCH 請求建立 RRC connection；對應 Msg3。 |
| `RRCSetup` | gNB → UE | gNB 在 DL-CCCH 提供建立 connection 所需設定；是 Msg4 的主要 RRC 內容。 |
| `RRCSetupComplete` | UE → gNB | UE 確認已完成 RRC setup，可開始承載後續 NAS signalling。 |

問題 1 的答案要點：只看到 Request 只證明 UE 提出請求；尚未證明 gNB 接受，也未證明 UE 收到設定並回覆完成。

問題 2 的答案要點：SetupComplete 表示 UE 已處理 gNB 的 RRCSetup 並回覆完成；再以 UE log 的 `RRC_CONNECTED` 確認狀態轉換。

### Task 2 / Step 3 參考判讀

學生應在同一筆封包中找到 `MAC-NR UL-SCH`、`RLC-NR` 的 `[UL]`、`PDCP-NR` 的 `direction=Uplink` 與 `UL-DCCH-Message`；這些共同證明方向為 UE → gNB。接著在 `message: c1` 下確認 `rrcSetupComplete`，並記錄 `Context RNTI` 與 `rrc-TransactionIdentifier`。

本次 trace 的實際證據是 Frame **498**、`Context RNTI = 61982`、`rrc-TransactionIdentifier = 1`。本步的核心比對是：它使用與前一步 RRCSetup 相同的 transaction ID，表示這是對該 RRCSetup 的完成回覆；不能只因為封包出現在 UL-SCH 就宣稱 setup 已完成。

學生還應以 UE log 的 `4-Step RA procedure succeeded` 說明 contention resolution 成功。只收到 RAR 只代表 gNB 回覆一個 preamble；尚未排除不同 UE 使用相同 preamble 的 contention，也未完成 RRC connection。

## 7. Task 3：完整流程參考答案 — 25 分

### MSC 圖參考答案

學生可用手繪或任何繪圖工具；不要求版面與下列參考圖完全相同，但 UE/gNB lifeline、箭頭順序、訊息方向與簡短用途說明必須正確。

```mermaid
sequenceDiagram
    participant UE
    participant gNB
    Note over UE: Cell Search / initial synchronization
    gNB-->>UE: MIB / SIB1 broadcast - system information and common access configuration
    UE->>gNB: Msg1 PRACH - request initial uplink access
    gNB-->>UE: Msg2 RAR - temporary C-RNTI and timing advance
    UE->>gNB: Msg3 RRCSetupRequest - request RRC connection
    gNB-->>UE: Msg4 RRCSetup + contention resolution - accept access and send RRC configuration
    UE->>gNB: RRCSetupComplete - UE confirms RRC setup
    Note over UE: State = RRC_CONNECTED
```

`RRC_CONNECTED` 僅表示 RAN 端 RRC control connection 已建立；不等於 UE 已完成 5GC registration 或取得 IP。

## 8. 評分規準

| 項目 | 分數 | 滿分條件 |
|---|---:|---|
| Task 1：Initial Access 證據時間線 | 35 | 順序正確、每個關鍵階段有合理的 log/frame 證據。 |
| Task 2：關鍵訊息分析 | 40 | 正確辨識三個 RRC messages 的方向、位置與作用；兩題解釋合理。 |
| Task 3：Initial Access MSC 圖 | 25 | UE/gNB lifeline、箭頭順序、訊息方向與用途說明正確。 |
| **總分** | **100** | |

## 9. 可選：教師自行產生提供檔案

在已正常運作的 OAI/5GC 環境中，使用學生版第 7 節的三 terminal 步驟：

1. gNB 加上 `--T_stdout 2` 等待 tracer。
2. `record -on WIRESHARK` 儲存 raw trace。
3. 啟動 UE 並以 `tee` 保存 UE log。
4. UE 到達 `RRC_CONNECTED` 後停止 recorder、UE、gNB。
5. 以 `macpdu2wireshark -to-file` 轉成 `Lab5-macnr.pcap`。

對每一期課程只需教師成功執行一次，再將同一組資料發給學生分析即可。
