# 🧾 User Requirements — Dual Raspberry Pi Communication System

## 📘 Overview
This document defines the **user requirements** for a dual Raspberry Pi communication system designed to enable data exchange between **Linux (IVI)** and **QNX (CRC)** platforms.

The system supports:
- Reliable inter-device communication via **vSome/IP**
- Secure **software updates** over **FTP**
- **CRC-based integrity checks**
- A **Qt-based GUI** for control and monitoring

---

## 🎯 Objectives
- Establish reliable communication between **Raspberry Pi running Linux (IVI)** and **QNX virtual machine (CRC)** running on the PC.  
- Enable **software updates** from the **same PC** to the RPI device via **FTP protocol**.  
- Implement **CRC verification** for data integrity during transmission.  
- Utilize **vSome/IP** for structured, service-oriented communication.  
- Provide a user-friendly **Qt interface** for updates, logs, and system states.  
- Ensure scalability for adding future nodes or services.


---

## ⚙️ Functional Requirements

### 1. Communication
- Data exchange must use the **vSome/IP protocol**.  
- The **Linux (IVI)** unit acts as the publisher of SOME/IP events.  
- The **QNX (CRC)** unit subscribes to these events and performs **CRC checks** to validate integrity.  
- Both systems must log all message events and communication errors.

### 2. Software Update Process
- The **PC** initiates updates through the **FTP File Transfer Protocol**.  
- **U-Boot** manages the update and boot sequence on each RPI.  
- After receiving update files, the system must perform **CRC verification** before installation.  
- Updates failing CRC validation must be rejected and logged.

### 3. Data Integrity
- Every data packet must include a **CRC checksum**.  
- Any mismatch between calculated and received CRC results in error handling and rollback.  
- The system should ensure end-to-end integrity from sender to receiver.

### 4. Graphical User Interface (Qt_APP)
- The **Qt-based application** on PC should allow users to:
  - Trigger software updates  
  - Monitor update progress and system status  
  - View logs, errors, and CRC validation results  
- Status indicators: **Connected**, **Updating**, **Success**, **Error**

---

## 🧩 Non-Functional Requirements
| Category | Requirement |
|-----------|--------------|
| **Reliability** | The system must recover automatically from network or power failures. |
| **Security** | Data and updates must be protected during transmission. |
| **Performance** | Low latency for real-time communication and updates. |
| **Scalability** | Must support additional RPIs or new communication nodes. |
| **Maintainability** | Configuration files should be easy to modify and extend. |

---

## 🖥️ System Inputs and Outputs

| Type | Description |
|------|--------------|
| **Inputs** | User commands: start update, trigger CRC check, send data |
| **Outputs** | Logs, status messages, CRC results, communication states |

---

## 🔄 System Flow (Based on Architecture Diagram)

1. The **PC** sends update files via **FTP** to the **Linux RPI (IVI)**.  
2. The **Linux RPI** performs **CRC integrity check** before installation.  
3. **vSome/IP** manages communication between **Linux RPI** and **QNX RPI**.  
4. The **QNX system** receives and validates data using CRC verification.  
5. The **Qt Application** monitors all updates, transfers, and system status in real time.  
6. The system maintains a log for all activities (updates, errors, CRC results).  

---

## 🧠 Summary
This document describes the **user-level requirements** for the communication and software update system integrating **Linux IVI**, **QNX CRC**, and a **PC control interface**.

All requirements aim to ensure:
- Reliable inter-platform data exchange  
- Verified data integrity  
- Secure, maintainable software updates  

> Further implementation details, including protocol configuration and FRAM handling, are provided in the next document:  
> **📄 README — vSome/IP Implementation Guide**

---
