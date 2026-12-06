# OSPF-Virtual-Link-Static
# Hybrid OSPF & Static Routing Topology with Virtual Link

## 📌 Overview
This project presents a simulated network topology in **Cisco Packet Tracer** combining **OSPF** on one side of the network with **Static Routing** on the other. It demonstrates multi-area OSPF design, connecting a non-backbone area to the backbone via an **OSPF Virtual Link**, and routing traffic across static segments.

---

## 🖼️ Network Topology
![image](image.png)

---

## 🛠️ What Was Implemented
* **Network Hardware & Cabling:** Built using **Cisco 2911 routers** (equipped with **HWIC-2T** serial interface cards for WAN links), **Cisco 2960 switches** for local switching, and standard **PCs** as end devices. Used **Serial cables** between routers and **Copper Straight-Through cables** to connect routers to switches and switches to end devices.
* **OSPF & Static Routing:** Configured **Multi-Area OSPF** across the left side of the topology and **Static Routing** across the right side to ensure full reachability between all parts of the network.
* **OSPF Virtual Link:** Configured manual **Router IDs** and set up an **OSPF Virtual Link** so the non-backbone area without a direct connection to **Area 0** could connect to the backbone area properly.

---

## 📂 Configurations & Lab Files
* **Full Device Configurations:** If you want to check the detailed CLI configurations, you can view them in the separate configuration file here: 👉 [View Full [Config1](./config1.txt)
* **Packet Tracer File:** The `.pkt` simulation file is hosted separately outside this repository.
