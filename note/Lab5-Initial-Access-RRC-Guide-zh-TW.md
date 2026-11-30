# Lab 5：從 Initial Access 到 RRC Connection Setup（學生版）

## 1. 實驗目標

在 Lab 1，你已經觀察過 UE 註冊到 5GC 並建立資料服務。本實驗把觀察點往前移：UE 在尚未向 Core 註冊前，如何找到 gNB、取得 cell 的系統資訊、進行 Random Access，最後建立 RRC connection？

本實驗的核心流程是：

```text
Cell search / initial synchronization
→ MIB / SIB1
→ Msg1 PRACH
→ Msg2 RAR
→ Msg3 RRCSetupRequest
→ Msg4 RRCSetup
→ RRCSetupComplete
→ RRC_CONNECTED
```

本實驗到 `RRC_CONNECTED` 為止。NAS Registration、Authentication 與 PDU Session 屬於 Lab 1 的 Core network 範圍。

## 2. 你會使用的證據

提供同一次 OAI 執行所產生的三個檔案：

| 檔案 | 用途 |
|---|---|
| `Lab5-ue.log` | 觀察 UE 的 Cell Search、同步、PRACH、RRC state。 |
| `Lab5-gnb.log` | 必要時用來交叉確認 gNB 端行為。 |
| `Lab5.pcap` | 在 Wireshark 觀察 MIB、SIB1、RAR 與 RRC messages。 |

本實驗不要求你自行啟動 OAI。你的主要工作是根據提供的 log 與 PCAP，重建並解釋接入流程。第 7 節提供可選的自行重現步驟。

## 3. 學習目標

完成後，你應能：

1. 按正確順序說明 UE 從 Cell Search 到 `RRC_CONNECTED` 的過程。
2. 區分廣播系統資訊、Random Access 與 RRC Connection Setup 的用途。
3. 從 UE log 與 Wireshark 的 MAC-NR trace 取得互補證據。
4. 說明 `RRC_CONNECTED` 的意義，以及它與 5GC Registration 的差異。

## 4. 開啟提供的資料

所有分析都從 `openairinterface5g` 根目錄開始。請將教師提供的三個檔案放入 `lab5-artifacts/`，或是放入自己建立的位置，記得輸入指令的時候要注意檔案位置：

```text
lab5-artifacts/Lab5-ue.log
lab5-artifacts/Lab5-gnb.log
lab5-artifacts/Lab5.pcap
```



若開啟後只看到 UDP 或無法套用 `nr-rrc` filter，先完成一次以下設定：

1. 在 **Analyze → Enabled Protocols...** 搜尋並啟用 `MAC-NR-FRAMED`。
2. 在 **Preferences → Protocols → MAC-NR**，啟用 BCCH/CCCH 的 NR RRC decoding。
3. 在 **Preferences → Protocols → RLC-NR**，啟用 CCCH 的 RRC decoding 與 AM reassembly。
4. 關閉並重新開啟 PCAP。



## 5. 繳交內容與評分

每張截圖下方附上簡單解釋；不需在圖上畫框或箭頭。

### Task 1：從 Cell Search 到 Msg2 RAR — 35 分

請依序完成下列四步；每完成一步，就填入對應的數值或截圖。並說明「你觀察到什麼？」簡單說明該證據在接入流程中的用途。

#### Step 1：找 Cell Search 與 initial synchronization — 8 分

在 `Lab5-ue.log` 執行：

```bash
grep -nE 'Starting cell search|Initial sync successful' lab5-artifacts/Lab5-ue.log
```

填入 UE 是否同步成功，以及 PCI 值。並說明：完成 initial synchronization 後，UE 已具備了什麼能力？

#### Step 2：找 MIB 與 SIB1 — 8 分

在 Wireshark 輸入：

```text
nr-rrc
```

找一筆 `MIB` 與一筆 `SIB1`，記錄各自的 frame number。提供截圖

MIB/SIB1 是重複廣播資訊，UE 必須先取得共同設定，才能進行後續接入。請分別說明：MIB 與 SIB1 對 UE 接入有什麼用途？


#### Step 3：找 Msg1 PRACH — 8 分

在 UE log 執行：

```bash
grep -nE 'PRACH' lab5-artifacts/Lab5-ue.log
```

填入 Msg1 的 log 行號，並從實際送出 PRACH 的那一行找出：

```text
frame.slot = ______
preambleIndex = ______
```

接著回到 Wireshark，清除 display filter，按 `Cmd/Ctrl + F`，搜尋範圍選 **Packet details**，搜尋：

```text
RACH Preamble chosen
```

找到 gNB tracer 記錄的 PRACH event 後，記下：

```text
RAPID = ______
```

這筆封包顯示為 `MAC-LTE RACH Preamble chosen`，是 OAI tracer 的 MAC event 格式

附上 UE log 與 Wireshark 各一張截圖，並簡短回答：

1. 這筆 PRACH 是 Random Access 的第幾個訊息？
2. UE log 顯示 UE 在哪個 `frame.slot`、使用哪個 `preambleIndex` 發送？
3. Wireshark 的 `RAPID` 是否與 UE log 的 `preambleIndex` 相同？這代表什麼？




#### Step 4：在 Wireshark 找 Msg2 RAR — 11 分

回到 Wireshark，清除 display filter，按 `Cmd/Ctrl + F`，搜尋範圍選 **Packet details**，搜尋 `RAR` 或 `Random Access Response`。找到後記下 frame number，並從 `MAC-NR RAR` 找出：

```text
RAPID = ______
Temporary C-RNTI = ______
```




### Task 2：完成 Random Access 與 RRC Connection Setup — 40 分

請依序完成下列步驟。每找到一個訊息就截圖，並填入該 Step 指定的 frame number、欄位值與簡短解釋。


#### Step 1：找 RRCSetupRequest — 10 分

在 Wireshark 使用：

```text
nr-rrc.rrcSetupRequest_element
```

展開 `UL-CCCH-Message → rrcSetupRequest`，找出：

```text
Frame number = ______
Context RNTI = ______
```

再簡短回答：

1. `Context RNTI` 是否與 Task 1 / Step 4 RAR 的 `Temporary C-RNTI` 相同？這代表什麼？
2. 只看到 `RRCSetupRequest` 時，能否宣稱 RRC connection 已建立完成？為什麼？


#### Step 2：找 RRCSetup — 10 分

清除前一個 filter 後輸入：

```text
nr-rrc.rrcSetup_element
```

展開 `DL-CCCH-Message → rrcSetup`，找出：

```text
Frame number = ______
Context RNTI = ______
rrc-TransactionIdentifier = ______
```

並確認畫面是否同時出現 `Contention Resolution`。

在截圖下方簡短回答：

1. 這一筆是四步 Random Access 的第幾個訊息？
2. `Contention Resolution` 與 `RRCSetup` 合在同一筆下行訊息，表示 gNB 正在完成什麼？


#### Step 3：找 RRCSetupComplete — 12 分

清除前一個 filter 後輸入：

```text
nr-rrc.rrcSetupComplete_element
```

選取該封包，先確認最上方出現 `MAC-NR UL-SCH`，並展開：

```text
RLC-NR → PDCP-NR → NR Radio Resource Control (RRC) protocol
  → UL-DCCH-Message → message: c1
```

再把 `message: c1` 繼續展開，確認其中出現 `rrcSetupComplete`。填入：

```text
Frame number = ______
Context RNTI = ______
rrc-TransactionIdentifier = ______
```

在截圖下方簡短回答：

1. 此封包的 `Context RNTI` 是否仍與 RAR 的 `Temporary C-RNTI` 相同？
2. `rrc-TransactionIdentifier` 是否與 Step 2 的 `RRCSetup` 相同？這個比對的用途是什麼？


#### Step 4：確認 Random Access 與 RRC connection 的最終結果 — 8 分

在 UE log 執行：

```bash
grep -nE '4-Step RA procedure succeeded|Received NR_RRCSetup|RRCSetupComplete|State = NR_RRC_CONNECTED' \
  lab5-artifacts/Lab5-ue.log
```

根據輸出的 UE log，填入：

```text
4-Step RA procedure succeeded：line ______
Received NR_RRCSetup：line ______
State = NR_RRC_CONNECTED：line ______
Generating RRCSetupComplete：line ______
```

附上這段 log 的截圖，並簡短回答：

1. 依照 log 的順序，UE 從 Random Access 成功到產生 `RRCSetupComplete` 之間發生了哪三件事？
2. `4-Step RA procedure succeeded` 與 `State = NR_RRC_CONNECTED` 分別證明了什麼？


### Task 3：畫出 Initial Access 的 MSC 圖 — 25 分

請根據 Task 1 與 Task 2 找到的 log／Wireshark 證據，自行畫一張 Message Sequence Chart（MSC／序列圖）。圖中至少包含 `UE` 與 `gNB` 兩條垂直 lifeline，以及 MIB/SIB1、Msg1、Msg2、Msg3、Msg4、`RRCSetupComplete` 六個訊息。請自行判斷並畫出它們的正確順序與方向，並在每支箭頭旁以一句簡短文字標註用途。


配分如下：

| 項目 | 分數 |
|---|---:|
| UE 與 gNB 兩條 lifeline，並標出兩個 UE 狀態 | 5 |
| 訊息順序完整：MIB/SIB1、Msg1、Msg2、Msg3、Msg4、RRCSetupComplete | 12 |
| 每支訊息箭頭方向正確 | 5 |
| 每個主要階段附上合理的簡短用途說明 | 3 |
| **Task 3 小計** | **25** |

| 項目 | 分數 |
|---|---:|
| Task 1：Initial Access 證據時間線 | 35 |
| Task 2：關鍵訊息分析 | 40 |
| Task 3：Initial Access MSC 圖 | 25 |
| **總分** | **100** |


## 7. 可選：自行重現並建立 log/PCAP

本節不是作業必要條件。若你想用自己的 OAI 執行結果產生相同類型的資料，可依此步驟操作。請在先前課程已建立且正常運作的 OAI/5GC 環境中進行。

以下假設你目前位於 `openairinterface5g` 根目錄。請使用三個 terminal，並先建立保存檔案的資料夾：

```bash
mkdir -p lab5-artifacts
```

### Terminal A：啟動 gNB，等待 tracer

```bash
cd cmake_targets/ran_build/build

sudo -E env RFSIMULATOR=server ./nr-softmodem \
  -O ../../../ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf \
  --rfsim --T_stdout 2 \
  2>&1 | tee ../../../lab5-artifacts/Lab5-gnb.log
```

### Terminal B：記錄 gNB 的 MAC/RRC trace

```bash
cd cmake_targets/ran_build/build

./common/utils/T/tracer/record \
  -d ../../../common/utils/T/T_messages.txt \
  -o ../../../lab5-artifacts/Lab5-gnb-wireshark.raw \
  -on WIRESHARK
```

Terminal A 的 gNB 在 tracer 連線後才會繼續執行。

### Terminal C：啟動 UE 並保存 UE log

```bash
cd cmake_targets/ran_build/build

sudo -E RFSIMULATOR=127.0.0.1 ./nr-uesoftmodem \
  -O ../../../targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf \
  --rfsim -r 106 --numerology 1 --band 78 -C 3619200000 \
  2>&1 | tee ../../../lab5-artifacts/Lab5-ue.log
```

看到 `State = NR_RRC_CONNECTED` 後等待數秒，依序停止：Terminal B 的 recorder、Terminal C 的 UE、Terminal A 的 gNB。

### 轉成 Wireshark PCAP

```bash
cd cmake_targets/ran_build/build

./common/utils/T/tracer/macpdu2wireshark \
  -d ../../../common/utils/T/T_messages.txt \
  -i ../../../lab5-artifacts/Lab5-gnb-wireshark.raw \
  -to-file ../../../lab5-artifacts/Lab5.pcap
```

你會得到：

```text
lab5-artifacts/Lab5-ue.log
lab5-artifacts/Lab5-gnb.log
lab5-artifacts/Lab5.pcap
```
