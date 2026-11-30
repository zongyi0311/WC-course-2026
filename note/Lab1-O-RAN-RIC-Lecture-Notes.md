# Lab 1 講授筆記：OAI gNB 與 Near-RT RIC 的 E2 連線

> 對象：已經學過 UE、gNB、5GC 的角色，並且已實際完成 UE 註冊與 PDU Session 的學生。  
> 本 Lab 的定位：**能力發現（discovery）與連線驗證**，不是 KPI 監控，也不是 RAN 控制。  
> 建議講授時間：50 分鐘；後續搭配學生實作約 100 分鐘。

---

## 1. 本 Lab 的一句話

**讓學生證明：OAI gNB 內的 E2 Agent 已向 Near-RT RIC 完成 E2 Setup；RIC 已辨識此 gNB 的身分與可提供的 RAN Function；Hello World xApp 能透過 RIC 看見該 E2 node。**

本 Lab 不要求學生寫 C 程式。學生的重點工作是：

1. 依既定指令啟動 Near-RT RIC、gNB 與 Hello World xApp。
2. 從設定檔與兩側 log 找到可交叉驗證的證據。
3. 解釋每個程序的參與者、方向與意義。

---

## 2. 學習目標

完成 Lab 1 後，學生應能：

1. 在既有 5G 架構上加入 O-RAN Near-RT RIC、E2 Agent 與 xApp 的角色。
2. 分辨 E2 介面與 E42 介面各自連接哪些元件。
3. 說明 E2 Setup Request 與 E2 Setup Response 的方向與目的。
4. 從 gNB config、gNB log、RIC log、xApp log 對應同一個 gNB 的身分。
5. 說明 RAN Function 與 E2 Service Model 是「能力宣告」，而不是已經啟動的監控或控制行為。
6. 說明 Hello World xApp 已做及未做的事情。

---

## 3. 本 Lab 的範圍與非範圍

### 3.1 本 Lab 要證明的事情

```text
gNB E2 Agent  ── E2 Setup ──>  Near-RT RIC  <── E42 ──  Hello World xApp
```

- gNB E2 Agent 成功連到 Near-RT RIC。
- RIC 接收 E2 Setup Request，建立一個已知 E2 node。
- RIC 接受 gNB 宣告的 RAN Function。
- Hello World xApp 成功連到 RIC，並取得 RIC 已知 E2 node 的資訊。

### 3.2 本 Lab 沒有證明的事情

| 本 Lab 尚未做 | 原因 |
|---|---|
| 訂閱 KPM KPI | Hello World xApp 沒有送 RIC Subscription Request。 |
| 接收 KPM Indication | 沒有 Subscription，就不會有週期性 KPM Indication。 |
| 控制 scheduler、PRB 或 slice | Hello World xApp 沒有送 RIC Control Request。 |
| 證明 RC / Slice 可控制 OAI RAN | RIC log 中出現某 Service Model 只表示能力被宣告。 |
| 證明 UE 數量 | `Connected E2 nodes` 計數的是 E2 node，不是 UE。 |

這個界線必須一開始就說清楚，避免學生把「看到 KPM capability」誤解成「已收到 KPI」。

---

## 4. 50 分鐘講授建議流程

| 時間 | 主題 | 學生完成後應知道什麼 |
|---:|---|---|
| 0–5 分 | 從 5G 架構銜接 O-RAN | 為何 gNB 之外需要 RIC 與 xApp。 |
| 5–13 分 | 元件與介面 | gNB、E2 Agent、RIC、xApp、E2、E42 的角色。 |
| 13–23 分 | E2 Setup 程序 | Request/Response 的方向、內容與成功條件。 |
| 23–31 分 | gNB identity 的交叉驗證 | `gNB_ID`、十六進位／十進位、PLMN、RAN type。 |
| 31–41 分 | RAN Function 與 E2 Service Model | capability、Subscription、Indication、Control 的差異。 |
| 41–47 分 | Hello World xApp | 它透過 E42 看見什麼，沒有做什麼。 |
| 47–50 分 | 整理與預告 Lab 2 | Lab 1 是 discovery；Lab 2 才是 KPM subscription。 |

---

## 5. 從既有 5G 架構銜接 O-RAN

學生在前面的課程已經看過：

```text
UE  ── NR Radio ──  gNB  ── N2 / N3 ──  5GC
```

這條路徑主要處理：

- UE 註冊（Registration）。
- PDU Session 建立。
- 使用者資料在 UE、gNB、UPF、外部網路間傳遞。

O-RAN 加入的是另一條邏輯上獨立的 RAN 智慧管理／觀察路徑：

```text
                                  E42
                         xApp  <──────>  Near-RT RIC
                                             ▲
                                             │ E2 / E2AP
                                             │
                                  E2 Agent  │
                                      │      │
                                      ▼      │
                                     OAI gNB │
                                      │
                                      │ NR Radio
                                      ▼
                                      UE
```

### 講授重點

- 5GC 不會被 Near-RT RIC 取代；兩者處理不同問題。
- E2 Agent 是 gNB 中實作 E2 介面的元件。
- Near-RT RIC 不直接取代 gNB scheduler；它透過 E2 取得資訊，且只有在 gNB 明確實作某控制功能時，才可能要求 gNB 執行控制。
- xApp 不應直接連線到 gNB；xApp 的對象是 Near-RT RIC。

### 建議提問

> 若 xApp 要取得 gNB 的資訊，為什麼不直接連 gNB？

引導答案：RIC 是集中管理多個 E2 node 的平台；xApp 經由 E42 使用 RIC 提供的統一服務，而非各自處理每一台 gNB 的 E2 連線、狀態與協定細節。

---

## 6. 元件、介面與名詞

| 名詞 | 在本環境中的實體 | 角色 |
|---|---|---|
| UE | `nr-uesoftmodem` | 使用 5G 網路的終端。 |
| gNB | `nr-softmodem` | 提供 NR 無線接取與 MAC/RLC/PDCP 等 RAN 功能。 |
| E2 Agent | gNB 內建 E2 模組 | 對 RIC 註冊 gNB，並提供已實作的 RAN Function。 |
| E2 node | 具備 E2 Agent 且連到 RIC 的 RAN node | 此 Lab 中就是 OAI gNB。 |
| Near-RT RIC | FlexRIC `nearRT-RIC` | 管理 E2 node，轉送 xApp 請求與 E2 資料。 |
| xApp | FlexRIC 範例 `xapp_hw` | 在 RIC 上方執行的應用程式。 |
| E2 | gNB E2 Agent 與 RIC 的介面 | 用於 Setup、Subscription、Indication、Control 等 E2 程序。 |
| E42 | xApp 與 Near-RT RIC 的介面 | xApp 經由它向 RIC 查詢、訂閱或控制。 |
| E2AP | E2 的應用協定 | 規範 E2 Setup、RIC Subscription、RIC Control 等程序。 |
| E2 Service Model（E2SM） | KPM、RC 等服務模型 | 規範特定領域資料或控制內容的格式與語意。 |

### 常見混淆

| 容易誤解的說法 | 正確說法 |
|---|---|
| 「RIC 連到 UE」 | RIC 管理的是 E2 node；本 Lab 的 E2 node 是 gNB。 |
| 「xApp 連到 gNB」 | xApp 經 E42 連到 RIC；RIC 與 gNB 之間才是 E2。 |
| 「看到 KPM 就已監控 KPI」 | 看到 KPM 只代表 gNB 宣告支援 KPM。 |
| 「看到 RC/Slice 就能控制 scheduler」 | capability 宣告不代表 OAI 已實作對應的實際 RAN 動作。 |

---

## 7. E2 Setup：gNB 被 RIC 發現的程序

### 7.1 程序圖

```text
OAI gNB / E2 Agent                         Near-RT RIC
        │                                      │
        │──── E2 Setup Request ───────────────►│
        │     - PLMN (MCC / MNC)               │
        │     - Node ID                         │
        │     - RAN type                        │
        │     - Supported RAN Functions         │
        │                                      │
        │◄─── E2 Setup Response ───────────────│
        │                                      │
        │       E2 node is known to RIC        │
```

### 7.2 E2 Setup Request 的意義

可將它比喻為 gNB 對 RIC 說：

> 「我是這個 PLMN 下、具有此 Node ID 的 NR gNB；我支援這些 RAN Function。」

RIC 收到後會：

1. 建立／更新該 E2 node 的資訊。
2. 記錄該 node 的 PLMN、Node ID、RAN type。
3. 記錄它所宣告的 RAN Function。
4. 回覆 E2 Setup Response。

### 7.3 gNB 端與 RIC 端的證據為何都需要

gNB log 可能顯示：

```text
[E2-AGENT]: E2 SETUP-REQUEST tx
[E2-AGENT]: E2 SETUP RESPONSE rx
```

RIC log 可能顯示：

```text
[E2AP]: E2 SETUP-REQUEST rx from PLMN 208.95 Node ID 3584 RAN type ngran_gNB
```

兩側證據各自回答不同問題：

| 證據來源 | 證明什麼 |
|---|---|
| gNB log 的 `REQUEST tx` | gNB E2 Agent 確實發出了 Request。 |
| RIC log 的 `REQUEST rx` | RIC 確實收到了 Request，且解析出身分資訊。 |
| gNB log 的 `RESPONSE rx` | gNB 收到 RIC 回覆，因此程序完成。 |
| RIC log 的 accepted RAN Functions | RIC 不只收到 Request，還接受並記錄 gNB 的能力。 |

**只有一側的 log 並不足以完整說明一次雙向程序已完成。**

---

## 8. gNB Identity：設定檔、RIC 與 xApp 的交叉驗證

### 8.1 本環境的 gNB 設定

設定檔：

```text
~/henry/openairinterface5g/ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf
```

學生可用：

```bash
grep -nE 'gNB_ID|mcc =|mnc =|mnc_length|near_ric_ip_addr|sm_dir' \
  ~/henry/openairinterface5g/ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf
```

需要辨識：

- `gNB_ID`
- `mcc`
- `mnc`
- `mnc_length`
- `near_ric_ip_addr`
- `sm_dir`

### 8.2 十六進位與十進位

設定檔可能寫：

```conf
gNB_ID = 0xe00;
```

其中 `0x` 表示十六進位，因此：

```text
0xe00 = 3584（十進位）
```

可驗證：

```bash
printf '%d\n' 0xe00
```

RIC 與 xApp 通常以十進位印出數值。因此，以下不是不同 gNB：

```text
config:  gNB_ID = 0xe00
RIC:     Node ID 3584
xApp:    nb_id 3584
```

它們都是同一個數值，只是表示法不同。

### 8.3 身分交叉驗證鏈

```text
gNB config
  gNB_ID = 0xe00, MCC/MNC = 208/95
       │
       ▼ E2 Setup Request
RIC log
  PLMN 208.95, Node ID 3584, RAN type ngran_gNB
       │
       ▼ RIC 的 E2 node inventory / E42
Hello World xApp
  nb_id 3584, mcc 208, mnc 95, ran_type ngran_gNB
```

學生需要理解：單看一行 Node ID 並不足以證明全部關係；應同時比對 PLMN、Node ID、RAN type 與設定檔。

---

## 9. RAN Function 與 E2 Service Model

### 9.1 兩層概念

```text
RAN Function
  └── E2 Service Model (E2SM)
        └── 定義可交換的特定領域資料或控制內容
```

在本環境的 RIC log 中可能看到：

```text
[NEAR-RIC]: Accepting RAN function ID 2 with def = ORAN-E2SM-KPM
[NEAR-RIC]: Accepting RAN function ID 3 with def = ORAN-E2SM-RC
[NEAR-RIC]: Accepting RAN function ID 142 with def = MAC_STATS_V0
...
```

這表示：gNB 在 E2 Setup Request 中宣告了這些能力，RIC 已接受並記錄它們。

### 9.2 KPM、RC 與自訂 SM

| 類別 | 例子 | 在本課程中的意義 |
|---|---|---|
| 標準 E2SM | `ORAN-E2SM-KPM` | Lab 2 使用它訂閱與接收 KPI。 |
| 標準 E2SM | `ORAN-E2SM-RC` | 表示 RC 能力被宣告；不應直接推論目前 OAI scheduler 可被控制。 |
| FlexRIC/OAI 自訂 SM | `MAC_STATS_V0`、`RLC_STATS_V0`、`PDCP_STATS_V0`、`GTP_STATS_V0` | 可提供特定實作的統計資料，但不是標準 KPM。 |
| 其他自訂／實驗性 SM | `SLICE_STATS_V0`、`TC_STATS_V0` | 出現在 capability 清單不等於具備可驗證的實際資源控制能力。 |

### 9.3 Capability 不等於 Action

這是本 Lab 最重要的概念之一：

```text
E2 Setup 中宣告 KPM
        ≠
xApp 已訂閱 KPM
        ≠
xApp 已收到 KPM Indication
```

同樣地：

```text
E2 Setup 中宣告 RC 或 Slice
        ≠
xApp 已成功改變 gNB scheduler
```

### 9.4 以四種 E2 程序整理

| 程序 | 問題 | Lab 1 是否做了？ | 後續 Lab |
|---|---|---:|---|
| E2 Setup | 「你是誰？你支援什麼？」 | 是 | Lab 1 |
| RIC Subscription | 「請週期性把指定資料傳給我。」 | 否 | Lab 2 |
| RIC Indication | 「這是你訂閱的量測資料。」 | 否 | Lab 2 |
| RIC Control | 「請改變某項 RAN 行為。」 | 否 | 僅作概念討論；目前 stock OAI 不作為可用控制實驗 |

---

## 10. Hello World xApp：它實際做了什麼

執行檔：

```text
~/henry/openairinterface5g/openair2/E2AP/flexric/build/examples/xApp/c/helloworld/xapp_hw
```

常見輸出：

```text
[xApp]: E42 SETUP-REQUEST tx
[xApp]: E42 SETUP-RESPONSE rx
Connected E2 nodes = 1
E2 node 0 info: nb_id 3584, mcc 208, mnc 95, mnc_digit_len 2, ran_type ngran_gNB
E2 node 0 supported RAN function's IDs:, 2, 3, 142, 143, 144, 145, 146, 148
Hello World
```

### 10.1 xApp 的程序圖

```text
Hello World xApp                         Near-RT RIC
       │                                      │
       │──── E42 Setup Request ──────────────►│
       │◄─── E42 Setup Response ──────────────│
       │                                      │
       │──── Query connected E2 nodes ───────►│
       │◄─── E2 node identity + functions ───│
       │                                      │
       │             exits                    │
```

### 10.2 `Connected E2 nodes = 1` 的意思

它表示：

> RIC 目前管理一個已連線的 E2 node，也就是這個 OAI gNB。

它**不表示**：

- 有一台 UE。
- 有一個 PDU session。
- 已訂閱一組 KPI。
- 有一個 slice。

### 10.3 Hello World xApp 已做／未做事項

| 行為 | 是否做了 | 可從何處看出 |
|---|---:|---|
| 與 RIC 完成 E42 Setup | 是 | `E42 SETUP-REQUEST tx`、`E42 SETUP-RESPONSE rx`。 |
| 取得 E2 node inventory | 是 | `Connected E2 nodes`、`E2 node 0 info`。 |
| 取得 gNB 支援的 Function IDs | 是 | `supported RAN function's IDs`。 |
| 訂閱 KPM | 否 | 沒有 `RIC SUBSCRIPTION REQUEST tx`。 |
| 收到 KPM Indication | 否 | 沒有 KPM Indication／KPI 值。 |
| 控制 gNB | 否 | 沒有 `CONTROL-REQUEST tx`。 |

---

## 11. 可直接放入投影片的關鍵問題

### 問題 1

> E2 Setup Request 的發送端與接收端分別是誰？

答案方向：OAI gNB 內的 E2 Agent 發送；Near-RT RIC 接收。

### 問題 2

> 為什麼 RIC log 中的 Node ID 是 3584，但設定檔可寫成 `0xe00`？

答案方向：同一數值的十六進位與十進位表示法。

### 問題 3

> RIC 接受 `ORAN-E2SM-KPM` 是否已證明 xApp 收到 KPI？

答案方向：否。這僅代表 KPM capability 已被宣告；仍需要 xApp 的 Subscription 與後續 Indication。

### 問題 4

> Hello World xApp 顯示 `Connected E2 nodes = 1`，其中的 1 是什麼？

答案方向：RIC 已知的一個 gNB-side E2 node，而不是 UE 數量。

### 問題 5

> 為什麼要同時看 gNB log、RIC log 與 xApp log？

答案方向：三者各自觀察不同介面與不同位置；交叉驗證可建立完整的 config → E2 Setup → RIC inventory → xApp discovery 證據鏈。

---

## 12. 常見錯誤觀念與教師回應

| 學生說法 | 建議回應 |
|---|---|
| 「KPM 出現在 RIC log，所以現在已經在監控。」 | 請找 Subscription Request 與 Indication。沒有它們只能證明 capability。 |
| 「xApp 連到了 gNB。」 | 請指出 xApp log 的 E42 Setup；它連到的是 RIC。gNB 與 RIC 才透過 E2 連接。 |
| 「Connected E2 nodes 就是 UE 數量。」 | E2 node 是具備 E2 Agent 的 RAN node；此處是 gNB。 |
| 「RC 出現在 RAN Function 清單，所以可以控制 PRB。」 | capability 並不保證 OAI 的 scheduler 已支援對應控制動作。 |
| 「只要 RIC 收到 Request 就代表 Setup 完成。」 | 還要確認 gNB 收到 E2 Setup Response。 |
| 「Node ID 不同，所以 config 跟 RIC 接到不同 gNB。」 | 先檢查是否只是十六進位與十進位的表示法差異。 |

---

## 13. 與學生實作的對應關係

| 講授概念 | 學生要找的證據 |
|---|---|
| gNB 的設定身分 | config 中的 `gNB_ID`、MCC、MNC、E2 Agent 位址。 |
| E2 Setup 的發送與回覆 | gNB log 的 `E2 SETUP-REQUEST tx`、`E2 SETUP RESPONSE rx`。 |
| RIC 收到與解析 | RIC log 的 `E2 SETUP-REQUEST rx from PLMN ... Node ID ...`。 |
| RAN Function capability | RIC log 的 `Accepting RAN function ID ...`。 |
| xApp 經 E42 使用 RIC | xApp log 的 E42 Setup request／response。 |
| RIC inventory | xApp log 的 `Connected E2 nodes`、`E2 node 0 info`。 |

---

## 14. 收束與 Lab 2 預告

Lab 1 完成的是：

```text
gNB capability discovery
```

Lab 2 會在相同架構上新增：

```text
xApp → RIC Subscription → gNB E2 Agent
gNB E2 Agent → RIC Indication → xApp
```

可用以下對照收尾：

| Lab | 學生問的問題 | 預期證據 |
|---|---|---|
| Lab 1 | 「RIC 看得到哪一台 gNB？它宣告什麼能力？」 | E2 Setup、Node identity、RAN Functions。 |
| Lab 2 | 「我訂閱後，gNB 回傳了什麼 KPM 資料？」 | Subscription response、KPM Indication、KPI 值。 |
| 後續資料分析 Lab | 「流量或 RAN 設定改變時，KPI 如何改變？」 | iperf 結果與 KPM 趨勢比較。 |

最後可留給學生一句話：

> Lab 1 不是讓 xApp 控制 RAN，而是先讓 xApp 確定「RIC 管理哪些 E2 node，以及每個 node 聲稱自己能做什麼」。
