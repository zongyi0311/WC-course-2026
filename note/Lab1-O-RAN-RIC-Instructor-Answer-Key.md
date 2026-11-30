# Lab 1: OAI gNB to Near-RT RIC — Instructor Answer Key

> Instructor-only document. Do not distribute this file with the student
> guide. The student guide is `Lab1-O-RAN-RIC-Connection-Guide.md`.

## 1. Purpose and Assessment Principle

The lab is not assessed by whether a student can reproduce a screenshot. A
complete answer must connect a configuration value, a gNB-side event, a
RIC-side event, and an xApp-side observation.

Expected evidence chain:

```text
gNB configuration
      ↓
gNB E2 Agent sends E2 Setup Request
      ↓
RIC receives request and registers E2 node / RAN Functions
      ↓
Hello World xApp connects through E42 and discovers the same E2 node
```

## 2. Verified Baseline Values in This Teaching Environment

The following values were verified from the current environment. Values in
student reports should be checked against their own logs, not copied blindly.

| Item | Expected value | Source |
|---|---|---|
| gNB ID in configuration | `0xe00` | gNB configuration |
| Decimal gNB / E2 Node ID | `3584` | `0xe00 = 3584` |
| PLMN | MCC `208`, MNC `95` | gNB configuration and RIC log |
| gNB RAN type | `ngran_gNB` | gNB, RIC, and xApp logs |
| Near-RT RIC address for E2 | `127.0.0.1:36421` | gNB E2 Agent log |
| Near-RT RIC address for E42 | `127.0.0.1:36422` | xApp log |
| E2 node count | `1` | Hello World xApp log |

The different ports are intentional in FlexRIC:

- E2 Agent to Near-RT RIC uses E2/SCTP port `36421`.
- xApp to Near-RT RIC uses E42 port `36422`.

## 3. Checkpoint 1 — gNB Identity (5 points)

### Expected answer

The configuration identifies the gNB with an ID, PLMN, and E2 Agent endpoint.
For the baseline configuration:

```conf
gNB_ID = 0xe00;
mcc = 208;
mnc = 95;
near_ric_ip_addr = "127.0.0.1";
sm_dir = "/usr/local/lib/flexric/";
```

`0xe00` is hexadecimal. Its decimal value is:

```text
14 × 16² = 3584
```

Therefore, an RIC log reporting Node ID `3584` can refer to the configured
gNB ID `0xe00`.

### Grading notes

- Award full credit only if the student explicitly performs or explains the
  hexadecimal-to-decimal conversion.
- `208.95` in the RIC log is the PLMN representation of MCC 208 and MNC 95.
- A screenshot alone is insufficient unless the student states what the values
  identify.

## 4. Checkpoint 2 — E2 Setup Verification (30 points)

### Expected gNB-side evidence

The essential gNB-side messages are equivalent to:

```text
[E2-AGENT]: E2 SETUP-REQUEST tx
[E2-AGENT]: E2 SETUP RESPONSE rx
```

The gNB may also print E2 node identity and the configured RIC endpoint, for
example an `E2 NODE` line and an `E2 AGENT` initialization line.

### Expected RIC-side evidence

The essential RIC-side messages are equivalent to:

```text
[E2AP]: E2 SETUP-REQUEST rx from PLMN 208.95 Node ID 3584 RAN type ngran_gNB
[NEAR-RIC]: Accepting RAN function ID ...
```

### Expected procedure table

| E2 Setup event | Correct source | Expected interpretation |
|---|---|---|
| gNB transmits E2 Setup Request | gNB log | The E2 Agent initiates E2 node registration with the RIC. |
| RIC receives E2 Setup Request | RIC log | The RIC has received a request from the gNB identified by its PLMN, Node ID, and RAN type. |
| RIC accepts RAN Function(s) | RIC log | The RIC accepts the functions advertised by that E2 node. |
| gNB receives E2 Setup Response | gNB log | The gNB knows the RIC accepted the E2 setup. |

### Required explanation

A full-credit explanation states that one side alone is weaker evidence:

- gNB `tx` proves only that it attempted to send a request.
- RIC `rx` proves that the RIC actually received the request.
- gNB `E2 SETUP RESPONSE rx` proves that the response travelled back to the
  gNB.

Together, the logs show a completed request/response handshake.

### Common mistakes

| Incorrect claim | Correction |
|---|---|
| `E2 SETUP-REQUEST tx` alone proves setup succeeded. | No. It proves transmission, not receipt or acceptance. |
| `Accepting RAN function` means an xApp is using KPM. | No. It only means the RIC accepted a function advertised during E2 Setup. |
| E2 Setup establishes a UE PDU session. | No. E2 Setup is between gNB E2 Agent and RIC; UE registration/PDU session uses the 5GC path. |

## 5. Checkpoint 3 — xApp Connection and Discovery (20 points)

### Expected evidence

The Hello World xApp should show messages equivalent to:

```text
[xApp]: E42 SETUP-REQUEST tx
[xApp]: E42 SETUP-RESPONSE rx
Connected E2 nodes = 1
E2 node 0 info: ... ran_type ngran_gNB
E2 node 0 supported RAN function's IDs: ...
Hello World
Test xApp run SUCCESSFULLY
```

### Expected explanation

- E42 Setup is between the xApp and Near-RT RIC, not between the xApp and gNB.
- `Connected E2 nodes = 1` means the RIC currently exposes one connected E2
  node to the xApp. It does **not** mean one UE is connected.
- The node information allows correlation with the gNB identity seen at E2
  Setup.
- The RAN Function ID list describes advertised capability. It does not prove
  that an xApp subscribed to data or sent a control action.

## 6. Activity A — gNB Identity Propagation (20 points)

This activity occurs after students have collected baseline xApp discovery
evidence. They change the gNB ID and compare the new RIC/xApp identity with
the baseline.

### Expected prediction and result

The student changes the original baseline gNB ID to:

```conf
gNB_ID = 0xe01;
```

Correct predictions:

| Question | Expected answer |
|---|---|
| Decimal value of `0xe01` | `3585` |
| RIC Node ID after restart | `3585` |
| Hello World xApp `nb_id` | `3585` |
| Does MCC/MNC change? | No. They are separate configuration fields and were not edited. |
| Do RAN Function IDs change? | No. They are determined by supported Service Models, not gNB ID. |

### Required explanation

The student should describe this path:

```text
gNB_ID = 0xe01 in gNB configuration
      ↓
E2 Agent includes decimal identity 3585 in E2 Setup Request
      ↓
RIC registers Node ID 3585
      ↓
xApp asks RIC for connected E2 nodes and receives nb_id 3585
```

### Grading notes

- Full credit requires both RIC and xApp evidence after the change.
- Deduct if students changed PLMN, E2 endpoint, or radio parameters in addition
  to gNB ID.
- Require restoration of the original `gNB_ID` at the end.
- If a UE was running, a gNB restart can remove its PDU session. This is not a
  failure of Activity A; restarting the UE restores the session.

## 7. Model Answers for Analysis Questions (25 points)

### Q1. Architecture

```text
Hello World xApp -- E42 --> Near-RT RIC -- E2 --> E2 Agent in OAI gNB
```

E42 is the xApp-to-RIC interface. E2 is the RIC-to-E2-node interface. The E2
Agent is embedded in the gNB.

### Q2. E2 Setup

The gNB E2 Agent sends E2 Setup Request. The Near-RT RIC receives it and
returns E2 Setup Response. The RIC learns the E2 node identity, including
PLMN, node ID, RAN type, and advertised RAN Functions.

### Q3. Identity correlation

The configuration has MCC 208, MNC 95, and `gNB_ID = 0xe00`. Because `0xe00`
equals decimal 3584, a RIC log with PLMN `208.95` and Node ID `3584` identifies
the same gNB. The xApp should report the same PLMN and `nb_id`.

### Q4. E42 Setup

Hello World xApp sends E42 Setup Request to the Near-RT RIC and receives E42
Setup Response from it. The xApp does not connect directly to the gNB because
the RIC manages E2 nodes, routes subscriptions and control messages, and
provides the xApp-facing E42 interface.

### Q5. What Hello World does

It connects to the Near-RT RIC and asks the RIC for connected E2 nodes. It
prints node identity and supported RAN Function IDs.

### Q6. What Hello World does not do

It does not subscribe to KPM, receive RIC Indications, or control the gNB
scheduler. The source only initializes the xApp API, retrieves the E2 node
array, prints it, and stops. No subscription or control API is invoked.

### Q7. RAN Function IDs

The IDs identify RAN Functions advertised by the gNB during E2 Setup. Their
presence only shows that the RIC accepted advertised capability; it does not
show that an xApp used a function, received measurements, or changed RAN
behavior.

## 8. Marking Summary

| Category | Points |
|---|---:|
| Checkpoint 1: gNB identity | 5 |
| Checkpoint 2: E2 Setup verification | 30 |
| Activity A: identity propagation experiment | 20 |
| Checkpoint 3: xApp connection and discovery | 20 |
| Analysis questions | 25 |
| **Total** | **100** |

## 9. Instructor Runtime Notes

- Start order: Near-RT RIC → gNB → optional UE → xApp.
- If RIC is restarted, restart gNB so it sends a fresh E2 Setup Request.
- Start the gNB with `| sudo tee /tmp/gnb.log`; otherwise a root-owned prior
  log file can cause a permission error and hide current output.
- If the gNB is restarted while the UE is active, `oaitun_ue1` may disappear.
  Restart the UE after the gNB becomes stable.
- For a live demonstration, retain screenshots or terminal panes from gNB, RIC,
  and xApp simultaneously. This makes the request/response relationship clear.
