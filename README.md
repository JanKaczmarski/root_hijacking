# STP Root Hijacking Demo

This project demonstrates an attack on the Spanning Tree Protocol (STP) by injecting "Superior BPDUs" with the highest priority (0). This forces a network topology recalculation, establishing the attacker's machine as the Root Bridge and enabling Man-in-the-Middle (MitM) positions.

## Docker Demo Setup

Follow these steps to create an isolated lab environment using Docker.

### 1. Run Container
Launch an Ubuntu container with network privileges:
```bash
docker run -it --privileged --rm --name stp-demo ubuntu:latest bash
```

### 2. Install Dependencies
Inside the container, install Python, Scapy, and network tools:
```bash
apt-get update && \
apt-get install -y python3 python3-pip bridge-utils iproute2 net-tools && \
pip3 install scapy --break-system-packages
```

### 3. Setup Virtual Network
Create a victim switch (bridge) and connect virtual cables:
```bash
# Create switch and enable STP
ip link add name br-victim type bridge
ip link set br-victim type bridge stp_state 1
ip link set br-victim type bridge priority 32768
ip link set br-victim up

# Create virtual link (veth pair)
ip link add veth0 type veth peer name veth1
ip link set veth0 master br-victim
ip link set veth0 up
ip link set veth1 up
```

### 4. Verify Baseline
Check the current Root Bridge ID (starts with 8000):
```bash
brctl showstp br-victim
```

### 5. Execute Attack
Run the script to start injecting malicious BPDUs:
```bash
python3 main.py veth1
```

### 6. Verify Impact
Check the STP status again. The "designated root" should now match the attacker's MAC with priority 0:
```bash
brctl showstp br-victim
```
