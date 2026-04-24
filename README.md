# Packet_drop_simulator
# Packet Drop Simulator using SDN (Ryu + Mininet)

## 📌 Overview
This project implements a **Packet Drop Simulator** using **Software Defined Networking (SDN)** concepts.  
It uses a **Ryu Controller** and **Mininet** to simulate how packets can be selectively dropped or forwarded based on predefined rules.

---

## 🎯 Objective
- To understand SDN architecture
- To implement packet filtering using controller logic
- To demonstrate flow rule installation in OpenFlow switches

---

## 🧠 Concepts Used
- Software Defined Networking (SDN)
- Control Plane vs Data Plane
- OpenFlow Protocol
- Packet_in and Packet_out messages
- Flow Table Rules (OFPFlowMod)

---

## ⚙️ Working Principle
1. Switch receives packets and sends unknown packets to controller
2. Controller analyzes packet using **in_port**
3. Decision:
   - If packet comes from **port 1 → DROP**
   - Else → FORWARD
4. Controller installs flow rules
5. Future packets are handled directly by the switch

---

## 🔴 Packet Drop Logic
- Packets arriving from **port 1** are dropped  
- Implemented by installing a flow rule with **no actions**

---

## ✅ Packet Forwarding Logic
- Packets from other ports are forwarded using **flooding**
- Flow rule installed for faster processing

---

## 📁 Project Structure
Use this ready-to-paste README.md. It’s structured enough for evaluation and short enough to read.

# Packet Drop Simulator using SDN (Ryu + Mininet)

## 📌 Overview
This project implements a **Packet Drop Simulator** using **Software Defined Networking (SDN)** concepts.  
It uses a **Ryu Controller** and **Mininet** to simulate how packets can be selectively dropped or forwarded based on predefined rules.

---

## 🎯 Objective
- To understand SDN architecture
- To implement packet filtering using controller logic
- To demonstrate flow rule installation in OpenFlow switches

---

## 🧠 Concepts Used
- Software Defined Networking (SDN)
- Control Plane vs Data Plane
- OpenFlow Protocol
- Packet_in and Packet_out messages
- Flow Table Rules (OFPFlowMod)

---

## ⚙️ Working Principle
1. Switch receives packets and sends unknown packets to controller
2. Controller analyzes packet using **in_port**
3. Decision:
   - If packet comes from **port 1 → DROP**
   - Else → FORWARD
4. Controller installs flow rules
5. Future packets are handled directly by the switch

---

## 🔴 Packet Drop Logic
- Packets arriving from **port 1** are dropped  
- Implemented by installing a flow rule with **no actions**

---

## ✅ Packet Forwarding Logic
- Packets from other ports are forwarded using **flooding**
- Flow rule installed for faster processing

---

## 📁 Project Structure


packet-drop-simulator/
│── packet_drop_controller.py # Ryu controller logic
│── topology.py # Mininet topology
│── README.md # Project documentation

## ▶️ How to Run

### Step 1: Start Ryu Controller
```bash
ryu-manager packet_drop_controller.py

Step 2: Start Mininet
sudo mn --custom topology.py --topo simpletopo --controller=remote

Step 3: Test Connectivity
h1 ping h2
h2 ping h3


-
