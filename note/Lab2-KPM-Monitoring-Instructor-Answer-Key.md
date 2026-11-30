# Lab 2: KPM xApp Monitoring and Traffic Observation — Instructor Answer Key

> Instructor-only document. Student handout:
> `Lab2-KPM-Monitoring-Guide.md`.

## 1. Lab purpose

Lab 1 proved that the gNB advertises KPM capability during E2 Setup. Lab 2
proves that an xApp can subscribe to KPM reports and receive measurements from
the gNB through the Near-RT RIC.

```text
Lab 1: gNB advertises KPM capability
Lab 2: xApp subscribes to KPM and receives KPM reports
        ↓
        compare Idle, DL, and UL traffic
```

## 2. Expected environment

| Item | Expected value or condition |
|---|---|
| KPM RAN Function | ID `2`, `ORAN-E2SM-KPM` |
| UE tunnel IP | Usually `12.1.1.130`; students verify their own value |
| External DN IP | Usually `192.168.70.134`; students verify with `docker inspect` |
| KPM xApp | `build/examples/xApp/c/monitor/xapp_kpm_moni` |
| KPM report period | Approximately one second |

Students need a UE with an active PDU Session and `oaitun_ue1`. A missing PDU
Session means there may be no useful UE-level KPM report.

## 3. Expected logs

### Subscription

Equivalent xApp lines:

```text
[xApp]: E42 RIC SUBSCRIPTION REQUEST tx RAN_FUNC_ID 2 ...
[xApp]: SUBSCRIPTION RESPONSE rx
[xApp]: Successfully subscribed to RAN_FUNC_ID 2
```

More than one request/response pair is normal because the example subscribes
to more than one KPM report style.

### UE-level KPM report

The required report has entries equivalent to:

```text
KPM ind_msg ...
UE ID type = gNB, ...
DRB.UEThpDl = ...
DRB.UEThpUl = ...
RRU.PrbTotDl = ...
RRU.PrbTotUl = ...
```

The example can also print long `CARR.PDSCHMCSDist[...]` reports. These are
cell-level MCS-distribution reports. They are valid KPM data, but students do
not use them for the required Idle/DL/UL table.

The printed `KPM ind_msg latency` can be unrealistically large in this
environment because the KPM collection timestamp and xApp clock do not use a
matching reference. Do not grade this value and do not ask students to analyse
it.

## 4. Expected traffic trends

| Condition | Main expected trend |
|---|---|
| Idle | DL/UL DRB throughput is low compared with traffic runs. PRB values may not be exactly zero. |
| DL, `iperf3 ... -R` | `DRB.UEThpDl` and usually `RRU.PrbTotDl` rise. |
| UL, `iperf3 ...` | `DRB.UEThpUl` and usually `RRU.PrbTotUl` rise. |

Opposite-direction values can be non-zero because of TCP ACKs, HARQ feedback,
control signalling, or background activity. Do not require KPM throughput and
iperf3 throughput to be numerically identical: they can use different layers,
time windows, and units.

The supplied gNB is TDD with more DL than UL resources. Slower UL throughput
is expected and is not a failure by itself.

## 5. Marking guide

| Item | Full-credit evidence |
|---|---|
| Task 1A — 15 | Screenshot shows request `tx` and response `rx`; explanation correctly describes request transmission and response reception from xApp perspective. |
| Task 1B — 15 | Screenshot shows one KPM Indication and at least two valid KPI values; explanation correctly identifies the traffic condition. |
| Task 2 table — 15 | Four conditions are filled using UE-level reports with values/units and report numbers. |
| Task 2 DL/UL evidence — 20 | Both directions include matching KPM and iperf3 evidence; explanation identifies the appropriate throughput and PRB KPI. |
| Task 2 comparison — 10 | Correctly compares idle with DL and UL; does not require exact numerical equality. |
| Task 3 — 25 | See expected answers below. |

## 6. Expected answers to Task 3

### Q1. Lab 1 and Lab 2 — 8 points

Lab 1 only showed that the gNB advertised `ORAN-E2SM-KPM`. Lab 2 adds the
xApp `RIC SUBSCRIPTION REQUEST tx`, `SUBSCRIPTION RESPONSE rx`, and `KPM
ind_msg` evidence. The Indication with KPI values is direct evidence that
measurement data reached the xApp.

### Q2. Traffic direction — 8 points

In iperf3 reverse mode, the remote server sends data to the local client. Here
the remote server is external DN and the local client uses the UE tunnel, so
`-R` creates DL traffic. A valid answer cites DL measurements such as
`DRB.UEThpDl` and `RRU.PrbTotDl`, and contrasts them with the UL row.

### Q3. Monitoring and control — 9 points

The xApp requested KPM reports and received KPM Indications. It did not change
the scheduler or resource allocation. The log contains subscription and
indication events, but no `CONTROL-REQUEST` event or verified gNB-side control
action. This demonstrates monitoring, not RAN control.

## 7. Suggested timing

| Activity | Approximate time |
|---|---:|
| Start the previously taught environment and verify UE tunnel | 10 min |
| Task 1: xApp subscription and first report | 15 min |
| Task 2: Idle/DL/UL traffic runs and table | 25–30 min |
| Screenshots, explanations, and Task 3 | 25–30 min |
| **Total** | **75–85 min** |
