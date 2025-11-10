# BrightSkies OTA Internship Project – vSome/IP & FrAM Communication

This repository documents my internship project at **BrightSkies**, focusing on the **implementation and analysis of vSome/IP communication** and **FrAM (Frame-based Automotive Messaging)** in an automotive **Over-The-Air (OTA)** system context.

---

## 📘 Overview

The goal of this project is to understand, implement, and document how **vSome/IP** and **FrAM** enable reliable communication between distributed automotive systems such as ECUs and infotainment units.  

The work includes:
- Implementing vSome/IP on embedded Linux (Raspberry Pi) and QNX systems.  
- Understanding service-oriented communication (methods, events, and field notifications).  
- Exploring frame structure, packet flow, and data integrity verification using CRC.  
- Integrating with OTA update mechanisms for software delivery and diagnostics.

---

## ⚙️ System Architecture

[ PC / Host System ]
│
▼
[ RPI Linux / QNX ]
├── vSome/IP Stack
├── FrAM Communication
├── CRC & Logging
└── FTP Transfer (OTA)
│
▼
[ Target ECU / IVI System ]

### Key Components
| Component | Description |
|------------|-------------|
| **PC / Host** | Development environment for sending test data and updates |
| **Raspberry Pi (Linux / QNX)** | Runs vSome/IP and FrAM stack, simulating ECU communication |
| **vSome/IP** | Core protocol handling service discovery, methods, and events |
| **FrAM** | Frame-based layer managing encapsulation and delivery of packets |
| **CRC** | Ensures integrity of transmitted data |
| **FTP / OTA** | Handles over-the-air software updates |

---

## 🧩 1: Implementing vSome/IP

**vSome/IP (Scalable Service-Oriented Middleware over IP)** is used to manage communication between vehicle software components.  

### Implementation Steps
1. **Environment Setup**
   - Install Linux (Yocto) and QNX on Raspberry Pi.
   - Configure Ethernet networking and FTP transfer.
   - Prepare build environment (qMake / QT_APP).

2. **Protocol Integration**
   - Implement vSome/IP stack.
   - Define services, service IDs, and method/event interfaces.

3. **Testing**
   - Send and receive messages between PC and RPI.
   - Validate responses and logs.
   - Verify method calls, event publishing, and error handling.

---

## 🧠 2: How vSome/IP Works

vSome/IP enables **Service-Oriented Communication** across vehicle ECUs using **TCP** (for reliable) or **UDP** (for event-based) transport.

| Element | Description |
|----------|-------------|
| **Service Discovery (SD)** | Dynamically finds available services over the network |
| **Methods** | Request-response type messages |
| **Events** | Asynchronous updates broadcast to subscribers |
| **Fields** | Variable states accessible by clients |
| **Serialization** | Transforms structured data into byte streams for transport |

### Communication Flow
Client → Service Discovery → Request (Method) → Response
Service → Event Notification → Subscribed Clients

---

##  3: How FrAM Works

**FrAM (Frame-based Automotive Messaging)** acts as a lower-level transport and encapsulation layer beneath vSome/IP.

### FrAM Responsibilities
- Wraps vSome/IP packets into structured **frames**.
- Adds **headers, payload metadata, and CRC checks**.
- Manages **sequencing and reassembly** of large messages.
- Ensures message integrity between systems (Linux ↔ QNX ↔ ECU).

**Frame Structure Example:**
| Field | Description |
|--------|-------------|
| Header | Identifies message type, source, and destination |
| Payload | Contains serialized vSome/IP data |
| CRC | Validates transmission integrity |

---

## 🔄 4: Methods, Events & Packet Handling

### Methods
- Represent **remote procedure calls (RPCs)** between client and server.
- Each method includes a **Service ID**, **Method ID**, and **Payload**.

### Events
- Used for **asynchronous communication**.
- Clients subscribe to events they need updates for.
- Example: ECU broadcasting sensor data to multiple receivers.

### Packet Handling
1. vSome/IP message created → serialized.  
2. FrAM encapsulates message into frame.  
3. CRC added for integrity.  
4. Frame transmitted → received → validated → deserialized.  

---

## 📦 Packet Format Summary

| Layer | Field | Description |
|--------|--------|-------------|
| **FrAM** | Header | Source/Destination identifiers |
|          | Payload | vSome/IP packet data |
|          | CRC | Data verification |
| **vSome/IP** | Service ID | Identifies communication service |
|               | Method/Event ID | Operation type |
|               | Payload | Application data |
|               | Return Code | Success/Failure indicator |

---

## 🚀 OTA Integration (Optional Scope)

In OTA (Over-the-Air) update use cases:
1. New firmware is packaged and transferred via FTP.  
2. vSome/IP ensures communication between update manager and target ECU.  
3. FrAM guarantees integrity and delivery of update frames.  
4. CRC verification ensures data reliability before installation.

---

## 🧾 References
- [AUTOSAR vSome/IP Specification](https://www.autosar.org/)
- QNX Neutrino RTOS Documentation  
- Yocto Project Developer Guide  
- BrightSkies Internal OTA Framework Docs *(if available)*  

---

### ✨ Summary
This project demonstrates:
- Practical implementation of **vSome/IP and FrAM** on embedded platforms.  
- Deep understanding of **service-oriented automotive communication**.  
- Real-world application in **OTA update systems** and **vehicle diagnostics**.  

---

**Author:** *Mahmoud Emad El-Den Mohamed*  
**Organization:** BrightSkies Technologies  
**Internship Project:** OTA Communication – vSome/IP & FrAMe
**Year:** 2025

