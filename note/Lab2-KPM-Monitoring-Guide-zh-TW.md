# Lab 2：使用 KPM xApp 監控 UE 流量（學生版）

## 1. 本實驗要做什麼

在 Lab 1 中，gNB 已經告訴 Near-RT RIC：它支援 KPM Service Model。
本實驗會實際執行 KPM xApp，讓 xApp 訂閱 KPM 資料，並顯示 gNB 回傳的
量測報告。

你將比較三種狀態：

```text
Idle：沒有刻意產生應用層資料流量
DL：  external DN 對 UE 傳送資料
UL：  UE 對 external DN 傳送資料
```

目標是確認 KPM 數值是否會隨資料流量方向改變。本實驗不需要修改 C 程式碼
或 gNB 設定檔。

## 2. 要繳交什麼

請繳交以下五項內容。

| 項目 | 繳交內容 |
|---|---|
| 1A | 一張 KPM 訂閱 request 與 response 的截圖，加上簡單解釋。 |
| 1B | 一張 KPM Indication 與兩個 KPI 數值的截圖，加上簡單解釋。 |
| 2A | 一份填寫完成的 Idle／DL／UL KPI 比較表。 |
| 2B | DL 與 UL 的證據：各自的 KPM 輸出與對應 iperf3 結果，加上簡單解釋。 |
| 3 | 三題簡答題。 |

截圖不需要畫箭頭、框線或加圖片標註。請在每張截圖下方附上簡短說明。

---

## 3. 啟動 xApp 前的準備

請使用與 Lab 1 相同的指令啟動 Core、Near-RT RIC、gNB 與 UE。本文件假設
OAI 位於：

```text
~/openairinterface5g
```

請開啟五個 terminal：

| Terminal | 用途 |
|---|---|
| A | Near-RT RIC |
| B | OAI gNB |
| C | OAI UE |
| D | KPM xApp |
| E | iperf3 與查看 log |

繼續前，先確認 UE 已建立 PDU Session 並取得 IP：

```bash
ip -br addr show oaitun_ue1
```

請記下顯示的 UE IP。在提供的環境中，通常是：

```text
12.1.1.130
```

---

## 4. 執行 KPM xApp

在 Terminal D 建置 KPM monitoring xApp：

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
cmake --build build --target xapp_kpm_moni -j"$(nproc)"
```

執行 55 秒並儲存輸出：

```bash
XAPP_DURATION=55 stdbuf -oL -eL \
  ./build/examples/xApp/c/monitor/xapp_kpm_moni \
  2>&1 | tee /tmp/xapp-kpm.log
```

xApp 的輸出會儲存在：

```text
/tmp/xapp-kpm.log
```

xApp 結束後，可用以下指令查看 log：

```bash
less /tmp/xapp-kpm.log
```

在 `less` 中：

| 輸入 | 功能 |
|---|---|
| `/SUBSCRIPTION` 再按 `Enter` | 尋找 subscription 訊息。 |
| `/KPM ind_msg` 再按 `Enter` | 尋找 KPM report。 |
| `/UE ID type` 再按 `Enter` | 尋找本實驗要使用的 UE-level report。 |
| `n` | 前往下一筆搜尋結果。 |
| `q` | 離開 `less`。 |

也可以只印出 UE-level report：

```bash
grep -n -A 10 'UE ID type' /tmp/xapp-kpm.log | less
```

### 要使用哪一種 KPM report？

請使用包含下列欄位的 report：

```text
UE ID type = ...
DRB.UEThpDl = ...
DRB.UEThpUl = ...
RRU.PrbTotDl = ...
RRU.PrbTotUl = ...
```

xApp 也會印出開頭為以下內容的長報表：

```text
CARR.PDSCHMCSDist[...]
```

本實驗先忽略這些報表。它們是 MCS distribution report，不是用來比較
Idle／DL／UL 流量的 UE traffic report。

---

## 5. Task 1：證明 xApp 收到 KPM 資料 — 30 分

### Item 1A：Subscription 證據 — 15 分

從 `/tmp/xapp-kpm.log` 找到等同於下列內容的行：

```text
[xApp]: E42 RIC SUBSCRIPTION REQUEST tx RAN_FUNC_ID 2 ...
[xApp]: SUBSCRIPTION RESPONSE rx
```

繳交一張同時包含這兩行的截圖。請在截圖下方簡單解釋：

- xApp 傳送了什麼；
- response 代表什麼；
- 從 xApp 的角度，`tx` 與 `rx` 分別表示什麼。

看到不只一組 request／response 是正常的。範例 xApp 可能會訂閱多種 KPM
report style。

### Item 1B：KPM Indication 證據 — 15 分

從同一份 log 找到一筆包含下列欄位的 UE-level report：

```text
KPM ind_msg ...
UE ID type = ...
DRB.UEThpDl = ...
DRB.UEThpUl = ...
```

繳交一張包含 `KPM ind_msg` 與至少兩個 KPI 數值的截圖。請在截圖下方簡單
解釋：

- `KPM ind_msg` 證明什麼；
- 你選擇的兩個 KPI 分別量測什麼；
- 這筆 report 看起來是 Idle、DL traffic 還是 UL traffic。

---

## 6. Task 2：比較 Idle、DL 與 UL 流量 — 45 分

### 6.1 啟動 iperf3 server

在 Terminal E 啟動 external DN 中的 iperf3 server：

```bash
docker exec -d oai-ext-dn iperf3 -s
docker exec oai-ext-dn ss -lntp | grep 5201
```

在 port `5201` 看到 `LISTEN` 表示 server 已準備好。若它已經在監聽，
不需要再次啟動。

查詢目前 external DN 的 IP：

```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' \
  oai-ext-dn
```

在提供的環境中，通常是 `192.168.70.134`。下方指令使用這個 IP；若你查到
不同 IP，請自行將 `192.168.70.134` 替換成你的實際 IP。

### 6.2 第一輪：Idle 與 DL traffic

執行第 4 節的 KPM xApp。開始後的前 10–15 秒，先不要執行 iperf3。這段是
**Idle before DL** 的樣本。

接著，在 xApp 還在執行時，於 Terminal E 執行：

```bash
iperf3 -B 12.1.1.130 -c 192.168.70.134 -R -t 30
```

`-R` 代表 reverse mode：external DN server 對 UE 傳送資料。因此這是
**downlink（DL）** 流量。

這輪 xApp 結束後，保留 log 供報告使用：

```bash
cp /tmp/xapp-kpm.log /tmp/xapp-kpm-idle-dl.log
```

### 6.3 第二輪：Idle 與 UL traffic

重新執行 KPM xApp：

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric

XAPP_DURATION=60 stdbuf -oL -eL \
  ./build/examples/xApp/c/monitor/xapp_kpm_moni \
  2>&1 | tee /tmp/xapp-kpm-ul.log
```

開始後的前 10 秒，先不要執行 iperf3。這段是 **Idle before UL** 的樣本。

接著，在 Terminal E 執行：

```bash
iperf3 -B 12.1.1.130 -c 192.168.70.134 -t 30
```

這個指令沒有 `-R`。資料由 UE 傳往 external DN，因此是 **uplink（UL）**
流量。

### 6.4 要記錄什麼

每種狀態各選一筆具有代表性的 UE-level KPM report。請按照 xApp 顯示的
數值與單位填表。

| 狀態 | `DRB.UEThpDl` | `DRB.UEThpUl` | `RRU.PrbTotDl` | `RRU.PrbTotUl` | KPM report 編號 |
|---|---:|---:|---:|---:|---:|
| Idle before DL | | | | | |
| DL iperf3（`-R`） | | | | | |
| Idle before UL | | | | | |
| UL iperf3（無 `-R`） | | | | | |

### 6.5 繳交流量證據

繳交上方完成的表格，並繳交：

1. **DL 證據：** DL iperf3 執行期間的一張 UE-level KPM report 截圖，加上
   iperf3 結果截圖。簡單解釋哪些數值顯示這是 DL 流量。
2. **UL 證據：** UL iperf3 執行期間的一張 UE-level KPM report 截圖，加上
   iperf3 結果截圖。簡單解釋哪些數值顯示這是 UL 流量。
3. **比較：** 簡單比較表格中的 Idle、DL、UL 三種狀態。指出每個方向中最
   明顯改變的 KPI。

不需要期待 DL 與 UL 的 throughput 相同。此 gNB 使用 TDD 設定，DL 的無線
資源比 UL 多。

---

## 7. Task 3：簡答題 — 25 分

請根據自己的截圖與表格回答：

1. **Lab 1 與 Lab 2 — 8 分**  
   在 Lab 1 中，gNB 宣告支援 KPM。Lab 2 中新增了哪些證據，可證明 KPM xApp
   實際收到量測資料？

2. **流量方向 — 8 分**  
   為什麼 iperf3 指令加上 `-R`，在本實驗架構中會產生 DL traffic？請從你
   的表格各引用一個 DL KPI 與 UL KPI 支持你的回答。

3. **監控與控制 — 9 分**  
   本實驗中的 KPM xApp 做了什麼？它有沒有改變 gNB scheduler 或資源分配？
   請利用 xApp log 中存在的事件，以及一個未出現的事件說明。

---

## 8. 配分與最後檢查

| 繳交內容 | 分數 |
|---|---:|
| Task 1A：Subscription 截圖與解釋 | 15 |
| Task 1B：KPM Indication 截圖與解釋 | 15 |
| Task 2：KPI 表格 | 15 |
| Task 2：DL 與 UL 證據及解釋 | 20 |
| Task 2：Idle／DL／UL 比較 | 10 |
| Task 3：簡答題 | 25 |
| **總分** | **100** |

繳交前，請確認報告包含：

```text
Subscription request 與 response
具有 UE-level KPI 的 KPM Indication
Idle／DL／UL KPI 比較表
DL 與 UL iperf3 結果
三題簡答題
```
