# OAI RAN
## Git clone 

```bash
git clone https://gitlab.eurecom.fr/oai/openairinterface5g.git
```

## build 

```bash
cd ~/henry/openairinterface5g/cmake_targets
./build_oai -I -w SIMU --gNB --nrUE --build-e2
```

`--build-e2` is required only when using FlexRIC / nearRT-RIC / xApps. It is
safe to keep it enabled for the complete teaching environment.

- when it finish, you will see the end of log like these:

```bash
Checking validity of VCD files
Built target check_vcd
Built target generate_T
Built target SIMU
Consolidate compiler generated dependencies of target noise_device
Built target noise_device
Building C object radio/emulator/CMakeFiles/rf_emulator.dir/rf_emulator.c.o
Linking C shared module ../../librf_emulator.so
Built target rf_emulator
BUILD SHOULD BE SUCCESSFUL
```

## Start the RFsim gNB and UE

- First you can open two termianls, this way will let you observe them easily.

### RUN gNB

```bash 
cd openairinterface5g/cmake_targets/ran_build/build

sudo -E RFSIMULATOR=server ./nr-softmodem   -O ../../../ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf   --rfsim
```

- when UE is connected, you will see some logs like these:

```bash
[NR_MAC] Frame.Slot 128.0
UE RNTI f534 CU-UE-ID 1 in-sync PH 48 dB PCMAX 20 dBm, average RSRP -43 (16 meas)
UE f534: dlsch_rounds 19/0/0/0, dlsch_errors 0, pucch0_DTX0 (SNR 20.0+0.0) RSSI -37.3, BLER 0.01668 MCS (0) 0 (Qm 2)CCE fail 17
UE f534: ulsch_rounds 178/0/0/0, ulsch_errors 0, ulsch_DTX0, BLER 0.00000 MCS (0) 0 (Qm 2 deltaMCS 0) NPRB 5 SNR 22.6 (+2.6) RSSI -42.0 CCE fail 0
UE f534: LCID 1, goodput DL    0.00 UL    0.00 Mbps
```

### Save the log 

```bash
cd ~/henry/openairinterface5g/cmake_targets/ran_build/build

sudo -E env RFSIMULATOR=server stdbuf -oL -eL ./nr-softmodem \
  -O ../../../ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf \
  --rfsim 2>&1 | tee /tmp/gnb.log
```

### RUN UE 

```bash 
cd openairinterface5g/cmake_targets/ran_build/build

sudo -E RFSIMULATOR=127.0.0.1 ./nr-uesoftmodem   -O ../../../targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf   --rfsim   -r 106   --numerology 1   --band 78  -C 3619200000
```

- When it is connected, you will see some logs like these:

```bash
[NR_MAC] UE 0 RNTI f534 stats sfn: 896.8, cumulated bad DCI 0
    DL Chan: SSB 0 SINR 46.3 dB RSRP -42 dBm, RI 1 CQI: N/A
    DL harq: 6/0 avg code rate 0.0, avg bit/symbol 0.0, avg per TB: (nb RBs 0.0, nb symbols 0.0)
    UL harq: 51/0 avg code rate 0.1, avg bit/symbol 2.1, avg per TB: (nb RBs 7.0, nb symbols 12.4)
[NR_MAC] UE 0 RNTI f534 stats sfn: 0.8, cumulated bad DCI 0
    DL Chan: SSB 0 SINR 44.1 dB RSRP -42 dBm, RI 1 CQI: N/A
    DL harq: 8/0 avg code rate 0.0, avg bit/symbol 0.0, avg per TB: (nb RBs 0.0, nb symbols 0.0)
    UL harq: 64/0 avg code rate 0.1, avg bit/symbol 2.1, avg per TB: (nb RBs 6.6, nb symbols 12.5)
[NR_MAC] UE 0 RNTI f534 stats sfn: 128.8, cumulated bad DCI 0
```

# Core Network

## Git clone 

```bash 
git clone https://github.com/OPENAIRINTERFACE/oai-cn5g-fed.git
cd oai-cn5g-fed/docker-compose
```

## Create Wrapper

```bash
mkdir -p ~/bin

printf '#!/bin/sh\nexec docker compose "$@"\n' > ~/bin/docker-compose
chmod +x ~/bin/docker-compose

echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc
export PATH="$HOME/bin:$PATH"
```

## Run OAI Core

```bash
cd ~/henry/oai-cn5g-fed/docker-compose

python3 ./core-network.py --type start-basic --scenario 1
```

- Check all services, if you see all service are healthy, that is good.

```bash
oaicn@oaicn-virtual-machine:~/henry/oai-cn5g-fed/docker-compose$ docker compose -f docker-compose-basic-nrf.yaml ps
NAME         IMAGE                                     COMMAND                  SERVICE      CREATED        STATUS                    PORTS
mysql        mysql:9.6.0                               "docker-entrypoint.s…"   mysql        20 minutes ago   Up 20 minutes (healthy)   3306/tcp, 33060/tcp
oai-amf      oaisoftwarealliance/oai-amf:develop       "/openair-amf/bin/oa…"   oai-amf      20 minutes ago   Up 20 minutes (healthy)   80/tcp, 8080/tcp, 9090/tcp, 38412/sctp
oai-ausf     oaisoftwarealliance/oai-ausf:develop      "/openair-ausf/bin/o…"   oai-ausf     20 minutes ago   Up 20 minutes (healthy)   80/tcp, 8080/tcp
oai-ext-dn   oaisoftwarealliance/trf-gen-cn5g:latest   "/bin/bash /tmp/trfg…"   oai-ext-dn   20 minutes ago   Up 20 minutes (healthy)   
oai-nrf      oaisoftwarealliance/oai-nrf:develop       "/openair-nrf/bin/oa…"   oai-nrf      20 minutes ago   Up 20 minutes (healthy)   80/tcp, 8080/tcp, 9090/tcp
oai-smf      oaisoftwarealliance/oai-smf:develop       "/openair-smf/bin/oa…"   oai-smf      20 minutes ago   Up 20 minutes (healthy)   80/tcp, 8080/tcp, 8805/udp
oai-udm      oaisoftwarealliance/oai-udm:develop       "/openair-udm/bin/oa…"   oai-udm      20 minutes ago   Up 20 minutes (healthy)   80/tcp, 8080/tcp
oai-udr      oaisoftwarealliance/oai-udr:develop       "/openair-udr/bin/oa…"   oai-udr      20 minutes ago   Up 20 minutes (healthy)   80/tcp, 8080/tcp
oai-upf      oaisoftwarealliance/oai-upf:develop       "/openair-upf/bin/oa…"   oai-upf      20 minutes ago   Up 20 minutes (healthy)   2152/udp, 8805/udp
```

- docker start

```bash
oaicn@oaicn-virtual-machine:~/henry/oai-cn5g-fed/docker-compose$ docker compose -f docker-compose-basic-nrf.yaml start
[+] Running 9/9
 ✔ Container mysql       Started                                                                 0.6s 
 ✔ Container oai-ext-dn  Started                                                                 0.6s 
 ✔ Container oai-nrf     Started                                                                 0.6s 
 ✔ Container oai-upf     Started                                                                 1.0s 
 ✔ Container oai-amf     Started                                                                 0.9s 
 ✔ Container oai-udr     Started                                                                 0.8s 
 ✔ Container oai-ausf    Started                                                                 0.9s 
 ✔ Container oai-smf     Started                                                                 0.8s 
 ✔ Container oai-udm     Started   
 ```

 - docker stop

 ```bash
 oaicn@oaicn-virtual-machine:~/henry/oai-cn5g-fed/docker-compose$ docker compose -f docker-compose-basic-nrf.yaml stop
[+] Stopping 9/9
 ✔ Container oai-smf     Stopped                                                                 1.7s 
 ✔ Container oai-ausf    Stopped                                                                 1.4s 
 ✔ Container oai-udr     Stopped                                                                 1.4s 
 ✔ Container oai-udm     Stopped                                                                 1.4s 
 ✔ Container oai-ext-dn  Stopped                                                                 0.7s 
 ✔ Container oai-amf     Stopped                                                                 2.4s 
 ✔ Container oai-upf     Stopped                                                                 1.4s 
 ✔ Container mysql       Stopped                                                                 1.8s 
 ✔ Container oai-nrf     Stopped                                                                 0.7s 
 ```    

## Before RUNNING

- Confirm that the RAN and Core Network repositories have been cloned and built successfully.
- Confirm that Docker and Docker Compose are installed and working.
- Confirm that the `docker-compose` compatibility wrapper is available if `core-network.py` requires it:

  ```bash
  docker-compose version
  ```

- Confirm that the Core Network compose file exists:

  ```bash
  test -f ~/henry/oai-cn5g-fed/docker-compose/docker-compose-basic-nrf.yaml
  ```

- Confirm that the Core Network containers are running and healthy:

  ```bash
  docker compose -f docker-compose-basic-nrf.yaml ps
  ```

- Confirm the AMF container IP address. The value may change when the Core Network is recreated:

  ```bash
  docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' oai-amf
  ```

- In the gNB configuration, check that:
  - the AMF IP address matches the current `oai-amf` container IP;
  - the NG-AMF and NG-U interface addresses match the host's Core-network interface;
  - MCC, MNC, TAC, SST, and SD match the Core Network configuration;
  - the configuration file path is valid.

- Check the host interfaces and routing to the AMF:

  ```bash
  ip -br addr
  ip route get <AMF_IP>
  ```

- In `ue.conf`, check that the IMSI, authentication credentials, DNN, SST, and SD belong to a subscriber provisioned in the Core Network database.
- Check that the gNB and UE use matching RF simulator settings, including band, numerology, bandwidth, center frequency, and RF simulator server/client roles.
- Start the Core Network first, then the gNB, and finally the UE.

### Values used by this lab

The `basic-nrf` database used in this environment provisions the following UE:

```conf
IMSI = 208950000000036
Key  = 0C0A34601D4F07677303652C0462535B
OPc  = 63bfa50ee6523365ff14c1f45f88737d
DNN  = oai
SST  = 1
SD   = ffffff
PLMN = 208/95
TAC  = 40960
```

The `ue.conf` and `gnb.sa.band78.106prb.rfsim.conf` files must contain matching
values. In particular, the gNB must use `tracking_area_code = 40960`; otherwise
the AMF rejects NG Setup.

The OAI Core containers use dynamic addresses. After every Core restart, check
the current AMF address and update `amf_ip_address` in the gNB configuration if
needed:

```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' oai-amf
```

For this Docker topology, the gNB NG interfaces use the host bridge address:

```conf
GNB_IPV4_ADDRESS_FOR_NG_AMF = "192.168.70.129";
GNB_IPV4_ADDRESS_FOR_NGU    = "192.168.70.129";
```

## Test (gNB, UE and CN)

### RUN CN

 - Make sure the Core is already running 

 ```bash
oaicn@oaicn-virtual-machine:~/henry/oai-cn5g-fed/docker-compose$ docker compose -f docker-compose-basic-nrf.yaml ps
NAME         IMAGE                                     COMMAND                  SERVICE      CREATED        STATUS                    PORTS
mysql        mysql:9.6.0                               "docker-entrypoint.s…"   mysql        20 minutes ago   Up 20 minutes (healthy)   3306/tcp, 33060/tcp
oai-amf      oaisoftwarealliance/oai-amf:develop       "/openair-amf/bin/oa…"   oai-amf      20 minutes ago   Up 20 minutes (healthy)   80/tcp, 8080/tcp, 9090/tcp, 38412/sctp
oai-ausf     oaisoftwarealliance/oai-ausf:develop      "/openair-ausf/bin/o…"   oai-ausf     20 minutes ago   Up 20 minutes (healthy)   80/tcp, 8080/tcp
oai-ext-dn   oaisoftwarealliance/trf-gen-cn5g:latest   "/bin/bash /tmp/trfg…"   oai-ext-dn   20 minutes ago   Up 20 minutes (healthy)   
oai-nrf      oaisoftwarealliance/oai-nrf:develop       "/openair-nrf/bin/oa…"   oai-nrf      20 minutes ago   Up 20 minutes (healthy)   80/tcp, 8080/tcp, 9090/tcp
oai-smf      oaisoftwarealliance/oai-smf:develop       "/openair-smf/bin/oa…"   oai-smf      20 minutes ago   Up 20 minutes (healthy)   80/tcp, 8080/tcp, 8805/udp
oai-udm      oaisoftwarealliance/oai-udm:develop       "/openair-udm/bin/oa…"   oai-udm      20 minutes ago   Up 20 minutes (healthy)   80/tcp, 8080/tcp
oai-udr      oaisoftwarealliance/oai-udr:develop       "/openair-udr/bin/oa…"   oai-udr      20 minutes ago   Up 20 minutes (healthy)   80/tcp, 8080/tcp
oai-upf      oaisoftwarealliance/oai-upf:develop       "/openair-upf/bin/oa…"   oai-upf      20 minutes ago   Up 20 minutes (healthy)   2152/udp, 8805/udp
```

### RUN gNB

```bash
cd ~/henry/openairinterface5g/cmake_targets/ran_build/build

sudo -E env RFSIMULATOR=server stdbuf -oL -eL ./nr-softmodem \
  -O ../../../ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf \
  --rfsim 2>&1 | tee /tmp/gnb.log
```

For the Core Network connection, the gNB log must show `NGSetupResponse`.

### RUN UE 

```bash
cd ~/henry/openairinterface5g/cmake_targets/ran_build/build

sudo -E RFSIMULATOR=127.0.0.1 ./nr-uesoftmodem \
  -O ../../../targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf \
  --rfsim -r 106 --numerology 1 --band 78 -C 3619200000
```

# Flexric 

```bash
cd ~/henry/openairinterface5g

git submodule update --init --recursive
```

```bash
cd ~/henry/openairinterface5g/openair2/E2AP/flexric

mkdir -p build
cd build

cmake ..
make -j"$(nproc)"
```

```bash
sudo make install
```

- Make sure E2 Agent start

```bash
oaicn@oaicn-virtual-machine:~/henry/openairinterface5g/cmake_targets$ grep E2_AGENT \
  ~/henry/openairinterface5g/cmake_targets/ran_build/build/CMakeCache.txt
E2_AGENT:STRING=ON
//STRINGS property for variable: E2_AGENT
E2_AGENT-STRINGS:INTERNAL=ON;OFF
```

## Test E2E

- RUN **Core** → **nearRT-RIC** → **gNB** → **UE** → **xApp**

### RUN nearRT-RIC 

- Please follow previous chapter to RUN **core**, **gNB**, **UE**.

```bash
cd ~/henry/openairinterface5g/openair2/E2AP/flexric/build

./examples/ric/nearRT-RIC
```

- Check there is this config in gNB config file

```conf
e2_agent = {
  near_ric_ip_addr = "127.0.0.1";
  sm_dir = "/usr/local/lib/flexric/";
};
```

- please use these command to check, or just check that file directly.

```bash
grep -n -A 5 "e2_agent" \
  ~/henry/openairinterface5g/ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf
```

- and then check the gNB log, you have to see:

```
[E2-AGENT]: E2 SETUP RESPONSE rx
[E2-AGENT]: Transaction ID E2 SETUP-REQUEST 0 E2 SETUP-RESPONSE 0
```

- these mean gNB already connect to FlexRIC successfully


## Verify the PDU session and generate traffic

The `oaitun_ue1` interface appears only after the UE receives a PDU Session
Establishment Accept.

```bash
ip -br addr show oaitun_ue1
```

For IMSI `208950000000036`, the expected address is `12.1.1.130/24`.
Do not assume that the external-DN container keeps the same IP after a Core
restart. Obtain its current address and start an iperf3 server:

```bash
EXT_DN_IP=$(docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' oai-ext-dn)
echo "$EXT_DN_IP"

docker exec -d oai-ext-dn iperf3 -s
docker exec oai-ext-dn ss -lntp | grep 5201
```

Run a downlink traffic test. `-R` makes the external DN send data to the UE,
therefore exercising the gNB downlink scheduler:

```bash
UE_IP=$(ip -4 -o addr show dev oaitun_ue1 | awk '{print $4}' | cut -d/ -f1)
iperf3 -B "$UE_IP" -c "$EXT_DN_IP" -R -t 30
```

Use the final `receiver` bitrate as the downlink throughput result.

