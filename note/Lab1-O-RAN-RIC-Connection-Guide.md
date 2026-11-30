# Lab 1: Connecting an OAI gNB to Near-RT RIC (Student)

## 1. Lab Overview

In the previous lab, you connected an OAI UE, gNB, and 5G Core. This lab adds
the O-RAN control-plane path:

```text
Hello World xApp  -- E42 -->  Near-RT RIC  -- E2 -->  E2 Agent in OAI gNB
```

This is a log-analysis lab. Commands are provided. You do **not** need to write
or modify C code, subscribe to KPIs, or control radio resources.

### Learning Objectives

After this lab, you should be able to:

1. Identify the Near-RT RIC, E2 Agent, E2 node, and xApp.
2. Explain the difference between E2 and E42.
3. Prove from both sides that the gNB completed E2 Setup with the RIC.
4. Prove that the Hello World xApp connected to the RIC and discovered the gNB.
5. Explain what the Hello World xApp does and does not do.

---

## 2. Preparation

The previous lab has already prepared the Core Network and an OAI RAN build
with E2 support:

```bash
cd ~/openairinterface5g/cmake_targets
./build_oai -I -w SIMU --gNB --nrUE --build-e2
```

Use this gNB configuration:

```text
~/openairinterface5g/ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf
```

It already contains the supplied E2 Agent configuration:

```conf
e2_agent = {
  near_ric_ip_addr = "127.0.0.1";
  sm_dir = "/usr/local/lib/flexric/";
};
```

> Do not use `gnb.sa.band78.106prb.rfsim.flexric.conf`; its Core-network
> settings do not match this lab environment.

Open four terminals:

| Terminal | Role |
|---|---|
| A | Near-RT RIC |
| B | OAI gNB |
| C | OAI UE (optional in this lab) |
| D | Hello World xApp |

The UE is not required to prove E2 connectivity. Lab 1 is graded from RIC,
gNB, and xApp evidence.

---

## Evidence Submission Rule

A screenshot by itself receives only partial credit. For every requested
evidence item, use the following format in your report:

```text
Evidence:     Screenshot or copied log excerpt. Mark the relevant line(s).
Observation:  State exactly what the marked line shows.
Explanation:  Explain which components participate, the purpose of the
              procedure, and what the evidence does not prove.
```

Write approximately 80–120 English words, or 100–150 Chinese characters, for
each requested explanation. Do not explain every startup message; focus on the
E2 and E42 procedures specified in this guide.

---

## 3. Identify the gNB Before It Connects

Inspect the configured gNB identity:

```bash
grep -nE 'gNB_ID|mcc =|mnc =|mnc_length|near_ric_ip_addr|sm_dir' \
  ~/openairinterface5g/ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf
```

Complete this table.

| Item | Value in your configuration |
|---|---|
| gNB ID | |
| MCC | |
| MNC | |
| Near-RT RIC IP | |
| SM library path | |

The gNB ID is hexadecimal. Convert the configured value to decimal and show
your conversion method in the report.

### Hexadecimal conversion note

In this lab, a number beginning with `0x` is hexadecimal (base 16). The gNB
configuration may display a gNB ID in hexadecimal, while the RIC and xApp logs
display the corresponding Node ID in decimal (base 10).

You may convert a hexadecimal value in the terminal with:

```bash
printf '%d\n' 0xVALUE
```

Replace `0xVALUE` with the value you found in your configuration. Include the
command and its output in your report as the conversion method.

### Checkpoint 1: gNB Identity — 5 points

Submit:

- A screenshot of the command output and the completed table. — 2 points
- One sentence explaining how the hexadecimal gNB ID and decimal RIC Node ID
  can identify the same gNB. — 3 points

---

## 4. Build and Start the Near-RT RIC

In Terminal A:

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
cmake -S . -B build
cmake --build build -j"$(nproc)"
sudo cmake --install build
```

Start the RIC and save its log:

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric/build
stdbuf -oL -eL ./examples/ric/nearRT-RIC 2>&1 | tee /tmp/nearRT-RIC.log
```

Leave Terminal A running.

---

## 5. Start the E2-enabled gNB

Stop any old gNB with `Ctrl-C`. In Terminal B:

```bash
cd ~/openairinterface5g/cmake_targets/ran_build/build

sudo -E env RFSIMULATOR=server stdbuf -oL -eL ./nr-softmodem \
  -O ../../../ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf \
  --rfsim 2>&1 | sudo tee /tmp/gnb.log
```

`sudo tee` is required because an earlier gNB run may have created
`/tmp/gnb.log` as root. If you see `Permission denied`, the active gNB output
is not being recorded.

### 5.1 gNB-side evidence

```bash
grep -Ei 'E2 NODE|E2 AGENT|E2.?SETUP' /tmp/gnb.log
```

From the output, identify and capture these three pieces of evidence:

1. The E2 Agent initialization line. Record the RIC IP address, port, RAN
   type, and gNB/node identifier.
2. The line showing that the gNB transmitted an E2 Setup Request.
3. The line showing that the gNB received an E2 Setup Response.

In your report, mark the meaning of `tx` and `rx` on the screenshot.

### 5.2 RIC-side evidence

In Terminal A, or in another terminal:

```bash
grep -Ei 'E2[ _-]SETUP[ _-]REQUEST|Accepting RAN function' \
/tmp/nearRT-RIC.log
```

From the output, identify and capture:

1. The line proving that the RIC received an E2 Setup Request.
2. The advertised PLMN, Node ID, and RAN type.
3. One or more lines showing that the RIC accepted an advertised RAN Function.

> If the RIC is restarted, restart the gNB afterwards. The gNB must send a
> fresh E2 Setup Request to the new RIC process.

### Checkpoint 2: E2 Setup Verification — 30 points

Submit:

- Screenshot of gNB `E2 SETUP-REQUEST tx` and `E2 SETUP RESPONSE rx`. — 10 points
- Screenshot of RIC `E2 SETUP-REQUEST rx` and one accepted RAN Function. — 10 points
- Completed E2 Setup procedure table. — 5 points
- Explanation: why both gNB-side and RIC-side evidence are needed to prove a
  completed E2 Setup procedure. — 5 points

| E2 Setup event | Log source | Your evidence line(s) | What does this establish? |
|---|---|---|---|
| gNB transmits E2 Setup Request | | | |
| RIC receives E2 Setup Request | | | |
| RIC accepts advertised RAN Function(s) | | | |
| gNB receives E2 Setup Response | | | |

---

## 6. Build and Run the Hello World xApp

In Terminal D:

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
cmake --build build --target xapp_hw -j"$(nproc)"

~/openairinterface5g/openair2/E2AP/flexric/build/examples/xApp/c/helloworld/xapp_hw \
  2>&1 | tee /tmp/xapp-hw.log
```

Use the xApp log to find and capture:

1. E42 Setup request transmission and response reception.
2. The number of connected E2 nodes.
3. The identity, PLMN, and RAN type of the discovered E2 node.
4. The discovered node's supported RAN Function IDs.
5. The line indicating that the xApp finished successfully.

Use values from your own log. Do not use example values from another group.

### Checkpoint 3: xApp Connection and gNB Discovery — 20 points

Submit **exactly two items** for this checkpoint.

#### Item 3A — Screenshot evidence (18 points)

Submit **one annotated screenshot** of the Hello World xApp output. Highlight
or draw boxes around all four required log items below:

| Required item in the same screenshot | Points |
|---|---:|
| E42 Setup Request transmission and E42 Setup Response reception | 6 |
| The line reporting the number of connected E2 nodes | 4 |
| The `E2 node 0 info` line, including its RAN type | 5 |
| The line listing supported RAN Function IDs | 3 |

#### Item 3B — Written response (2 points)

Write **two numbered answers** below the screenshot. Each answer should be
one or two sentences and cite a line from your Item 3A screenshot.

1. What is counted by `Connected E2 nodes = ...`: a UE, a gNB-side E2 node, or
   another object?
2. Does this output prove that the xApp subscribed to KPM KPI data? Why or why
   not?

---

## Activity A: gNB Identity Change Experiment — 20 points

This activity extends the baseline xApp discovery you just completed. It
verifies that a value in the gNB configuration is carried through E2 Setup,
stored by the RIC, and returned to the xApp. You will change a
**configuration value only**; do not modify C source code.

### A.1 Record the baseline and predict the effect of a target change

**Do not edit the configuration in this step.** Use the baseline RIC and xApp
evidence from Sections 5 and 6 as your reference. Record the original
`gNB_ID`, RIC Node ID, and xApp `nb_id`.

For this activity, use the following **target value**. Do not write it into the
configuration yet:

```conf
gNB_ID = 0xe01;
```

Complete the prediction table for this hypothetical change:

```text
current/original gNB_ID  →  target gNB_ID 0xe01
```

Only after completing the table should you proceed to Section A.2.

| Question | Your prediction |
|---|---|
| What decimal Node ID does `0xe01` represent? | |
| What Node ID will the RIC log show after the change? | |
| What `nb_id` will the Hello World xApp show? | |
| Will MCC/MNC change? Why or why not? | |
| Will the advertised RAN Function IDs change? Why or why not? | |

### A.2 Apply the target change and compare results

Stop the gNB using `Ctrl-C`. Now edit the supplied configuration file and
replace the original `gNB_ID` you recorded in Section 3 with the target value:

```text
~/openairinterface5g/ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf
```

First, confirm the line that you are about to change:

```bash
grep -n 'gNB_ID' \
  ~/openairinterface5g/ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf
```

Then open that same file in a terminal editor:

```bash
nano ~/openairinterface5g/ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf
```

```conf
gNB_ID = 0xe01;
```

Do not change MCC, MNC, TAC, AMF address, E2 Agent address, or radio
parameters. In `nano`, save with `Ctrl-O`, press `Enter`, and exit with
`Ctrl-X`.

Start the gNB again using the command in Section 5. Then run `xapp_hw` again
using the command in Section 6. Compare the new RIC and xApp evidence with the
baseline evidence you collected before this activity.

### A.3 Restore the environment

After collecting evidence, restore the original `gNB_ID` value recorded in
Section 3.

If another lab will use the gNB immediately, restart the gNB once more after
restoring the value. If the UE was running during this experiment, it may need
to be restarted after the final gNB restart.

### Checkpoint A: Identity Propagation — 20 points

Submit:

- Your completed prediction table. — 5 points
- Screenshot of the changed configuration line. — 3 points
- Screenshot of the RIC log showing the changed Node ID. — 4 points
- Screenshot of the Hello World xApp showing the changed `nb_id`. — 4 points
- Explanation: compare baseline and changed results, then describe the path
  from `gNB_ID` in the configuration to the RIC Node ID and xApp `nb_id`.
  State whether your prediction was correct. — 4 points

---

## 7. Analysis Questions — 25 points

Answer with references to your screenshots or log excerpts.

1. Draw the path `Hello World xApp → Near-RT RIC → E2 Agent in OAI gNB`.
   Label the E42 and E2 interfaces. — 4 points
2. Which component sends and which component receives `E2 SETUP-REQUEST`?
   What does the RIC learn during E2 Setup? — 4 points
3. Use PLMN and gNB/Node ID to prove that the E2 node shown in the RIC log is
   the gNB you started. Include hexadecimal-to-decimal conversion. — 4 points
4. Which components participate in E42 Setup? Why does an xApp connect to the
   RIC instead of directly to the gNB? — 4 points
5. State two things the Hello World xApp does in this lab. — 3 points
6. Does it subscribe to KPM data, receive RIC Indications, or control the gNB
   scheduler? Explain from its log and behavior. — 4 points
7. What does `supported RAN function's IDs` mean? Does an advertised RAN
   Function prove that a control action was performed? Explain. — 2 points

---

## 8. Submission Checklist — 100 points

| Category | Points |
|---|---:|
| Checkpoint 1: gNB identity | 5 |
| Checkpoint 2: E2 Setup verification | 30 |
| Activity A: identity propagation experiment | 20 |
| Checkpoint 3: xApp connection and gNB discovery | 20 |
| Analysis questions | 25 |
| **Total** | **100** |

Submit one PDF or Markdown report containing all screenshots, completed tables,
the architecture drawing, and answers to Questions 1–7.

---

## 9. Scope of This Lab

Success proves this connection path:

```text
gNB E2 Agent ↔ Near-RT RIC ↔ Hello World xApp
```

It does **not** prove KPI subscription, RIC Indications, or RAN control. Those
are the focus of later labs.

## 10. Clean Up

Stop the gNB and RIC with `Ctrl-C` when instructed. The Core Network may remain
running for the next lab.
