# Lab 2: Monitoring UE Traffic with a KPM xApp (Student)

## 1. What this lab is about

In Lab 1, the gNB told the Near-RT RIC that it supports the KPM Service Model.
In this lab, you will run a KPM xApp that subscribes to KPM data and prints
reports from the gNB.

You will compare three situations:

```text
Idle: no intentional application traffic
DL:   external DN sends traffic to the UE
UL:   UE sends traffic to the external DN
```

The goal is to see whether the KPM values match the traffic direction. You do
not need to modify C code or the gNB configuration in this lab.

## 2. What to submit

Submit the following five items.

| Item | What to submit |
|---|---|
| 1A | One screenshot of the KPM subscription request and response, with a brief explanation. |
| 1B | One screenshot of a KPM Indication and two KPI values, with a brief explanation. |
| 2A | One completed Idle / DL / UL KPI comparison table. |
| 2B | DL and UL evidence: KPM output plus the corresponding iperf3 result for each direction, with brief explanations. |
| 3 | Answers to the three final questions. |

The screenshots do not need arrows, boxes, or image annotations. Place a short
explanation directly below each screenshot in your report.

---

## 3. Before starting the xApp

Start the Core, Near-RT RIC, gNB, and UE using the same commands as Lab 1.
This guide assumes that OAI is located at:

```text
~/openairinterface5g
```

Open five terminals:

| Terminal | Use |
|---|---|
| A | Near-RT RIC |
| B | OAI gNB |
| C | OAI UE |
| D | KPM xApp |
| E | iperf3 and log inspection |

Before continuing, confirm that the UE has a PDU Session and an IP address:

```bash
ip -br addr show oaitun_ue1
```

Record the UE IP address. In the supplied environment it is normally:

```text
12.1.1.130
```

---

## 4. Run the KPM xApp

In Terminal D, build the KPM monitoring xApp:

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
cmake --build build --target xapp_kpm_moni -j"$(nproc)"
```

Start it for 55 seconds and save the output:

```bash
XAPP_DURATION=55 stdbuf -oL -eL \
  ./build/examples/xApp/c/monitor/xapp_kpm_moni \
  2>&1 | tee /tmp/xapp-kpm.log
```

The xApp output is saved in:

```text
/tmp/xapp-kpm.log
```

To inspect the log after the xApp ends:

```bash
less /tmp/xapp-kpm.log
```

Inside `less`:

| Type | Result |
|---|---|
| `/SUBSCRIPTION` then `Enter` | Find subscription messages. |
| `/KPM ind_msg` then `Enter` | Find KPM reports. |
| `/UE ID type` then `Enter` | Find UE-level reports used in this lab. |
| `n` | Go to the next result. |
| `q` | Quit. |

You can also print only UE-level reports with:

```bash
grep -n -A 10 'UE ID type' /tmp/xapp-kpm.log | less
```

### Which KPM report should you use?

Use reports that contain lines like:

```text
UE ID type = ...
DRB.UEThpDl = ...
DRB.UEThpUl = ...
RRU.PrbTotDl = ...
RRU.PrbTotUl = ...
```

The xApp also prints long reports beginning with:

```text
CARR.PDSCHMCSDist[...]
```

Ignore those reports in this lab. They are MCS-distribution reports, not the
UE traffic reports used for the Idle / DL / UL comparison.

---

## 5. Task 1: Prove that the xApp receives KPM data — 30 points

### Item 1A: Subscription evidence — 15 points

From `/tmp/xapp-kpm.log`, find lines equivalent to:

```text
[xApp]: E42 RIC SUBSCRIPTION REQUEST tx RAN_FUNC_ID 2 ...
[xApp]: SUBSCRIPTION RESPONSE rx
```

Submit one screenshot containing both lines. Under the screenshot, briefly
explain:

- what the xApp transmitted;
- what the response means;
- what `tx` and `rx` mean from the xApp's point of view.

Seeing more than one request/response pair is normal. The example xApp can
subscribe to more than one KPM report style.

### Item 1B: KPM Indication evidence — 15 points

From the same log, find one UE-level report containing:

```text
KPM ind_msg ...
UE ID type = ...
DRB.UEThpDl = ...
DRB.UEThpUl = ...
```

Submit one screenshot containing `KPM ind_msg` and at least two KPI values.
Under the screenshot, briefly explain:

- what `KPM ind_msg` proves;
- which two KPI values you selected and what they measure;
- whether this report appears to be idle, DL traffic, or UL traffic.

---

## 6. Task 2: Compare Idle, DL, and UL traffic — 45 points

### 6.1 Start the iperf3 server

In Terminal E, start the external-DN iperf3 server:

```bash
docker exec -d oai-ext-dn iperf3 -s
docker exec oai-ext-dn ss -lntp | grep 5201
```

`LISTEN` on port `5201` means the server is ready. Starting the server again is
not necessary if it is already listening.

Check the current external-DN address:

```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' \
  oai-ext-dn
```

In the supplied environment it is normally `192.168.70.134`. The example
commands below use this address. If your command above prints a different
address, replace `192.168.70.134` with your own address.

### 6.2 First run: Idle and DL traffic

Run the KPM xApp from Section 4. For the first 10–15 seconds, do not run
iperf3. This is the **Idle before DL** sample.

Then, while the xApp is still running, execute in Terminal E:

```bash
iperf3 -B 12.1.1.130 -c 192.168.70.134 -R -t 30
```

`-R` means reverse mode: the external-DN server sends data to the UE. This is
**downlink (DL)** traffic.

When this xApp run ends, keep the log for your report:

```bash
cp /tmp/xapp-kpm.log /tmp/xapp-kpm-idle-dl.log
```

### 6.3 Second run: Idle and UL traffic

Start a new KPM xApp run:

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric

XAPP_DURATION=60 stdbuf -oL -eL \
  ./build/examples/xApp/c/monitor/xapp_kpm_moni \
  2>&1 | tee /tmp/xapp-kpm-ul.log
```

For the first 10 seconds, do not run iperf3. This is the **Idle before UL**
sample.

Then execute in Terminal E:

```bash
iperf3 -B 12.1.1.130 -c 192.168.70.134 -t 30
```

There is no `-R` in this command. The UE sends data to the external DN, so this
is **uplink (UL)** traffic.

### 6.4 What to record

For each condition, select one representative UE-level KPM report. Record the
values exactly as printed, including units.

| Condition | `DRB.UEThpDl` | `DRB.UEThpUl` | `RRU.PrbTotDl` | `RRU.PrbTotUl` | KPM report number |
|---|---:|---:|---:|---:|---:|
| Idle before DL | | | | | |
| DL iperf3 (`-R`) | | | | | |
| Idle before UL | | | | | |
| UL iperf3 (no `-R`) | | | | | |

### 6.5 Submit traffic evidence

Submit the completed table above. Then submit:

1. **DL evidence:** one screenshot of a UE-level KPM report during the DL
   iperf3 run, plus the iperf3 result. Briefly explain which values show that
   the traffic direction is DL.
2. **UL evidence:** one screenshot of a UE-level KPM report during the UL
   iperf3 run, plus the iperf3 result. Briefly explain which values show that
   the traffic direction is UL.
3. **Comparison:** briefly compare the idle, DL, and UL rows in your table.
   State which KPI values changed most clearly in each traffic direction.

Do not expect DL and UL throughput to be equal. This gNB uses a TDD
configuration with more DL than UL radio resources.

---

## 7. Task 3: Short questions — 25 points

Answer the following questions using your own screenshots and table.

1. **Lab 1 and Lab 2 — 8 points**  
   In Lab 1, the gNB advertised that it supports KPM. What new evidence in
   Lab 2 proves that the KPM xApp is actually receiving measurement data?

2. **Traffic direction — 8 points**  
   Why does adding `-R` to the iperf3 command create DL traffic in this
   topology? Give one DL KPI and one UL KPI from your table that support your
   answer.

3. **Monitoring and control — 9 points**  
   What did the KPM xApp do in this lab? Did it change the gNB scheduler or
   resource allocation? Explain your answer using the events present in the
   xApp log and one event that is absent.

---

## 8. Scoring and final checklist

| Submission | Points |
|---|---:|
| Task 1A: Subscription screenshot and explanation | 15 |
| Task 1B: KPM Indication screenshot and explanation | 15 |
| Task 2: KPI table | 15 |
| Task 2: DL and UL evidence with explanations | 20 |
| Task 2: Idle / DL / UL comparison | 10 |
| Task 3: Short questions | 25 |
| **Total** | **100** |

Before submitting, check that you included:

```text
Subscription request and response
KPM Indication with UE-level KPI values
Idle / DL / UL comparison table
DL and UL iperf3 results
Answers to the three short questions
```
