# LineBridge

**A lightweight, secure signaling bridge to repurpose old Android phones, doorbells, and voice hardware into SIP and IP telephony.**

📅 Project started: **March 2025**

---

## Overview

LineBridge is a modular signaling bridge designed to connect *non-traditional* and *legacy* voice endpoints—such as old Android phones, Bluetooth hands-free devices, doorbells, and intercoms—into modern IP telephony systems like SIP PBXs.

The goal of LineBridge is to:
- Reuse and recycle existing hardware instead of sending it to landfill
- Provide a simple, secure signaling layer independent of media transport
- Enable experimentation with low-cost, embedded, and unconventional voice endpoints

LineBridge focuses on **signaling and control**, not raw audio transport, making it flexible and extensible across many protocols and devices.

---

## Key Concepts

- **LINE Protocol**  
  A lightweight TCP-based signaling protocol (default port **5463**) used to exchange call events and control messages.

- **Driver-based Architecture**  
  Each endpoint (Android phone, Bluetooth HFP device, SIP trunk, mock line, etc.) connects to LineBridge as a *driver*.

- **Signaling Only**  
  LineBridge does **not** carry audio media. Media is negotiated and transported out-of-band using driver-appropriate mechanisms (RTP, ALSA, Bluetooth SCO, etc.).

- **Local and Remote Drivers**  
  Drivers may run locally (localhost TCP) or remotely (LAN/WAN), using the same protocol and authentication model.

---

## Current Status

🚧 **Early development / experimental**

Implemented or in progress:
- LINE TCP signaling server
- Configuration-driven line inventory
- Secure PSK-based authentication
- Non-hardcoded, portable configuration paths
- Mock and test driver groundwork

Planned:
- SIP adapter
- Bluetooth HFP/HSP adapter
- Android-based line drivers
- Media allocation and negotiation
- Optional TLS (STARTTLS-style upgrade)
- WebRTC and other telephony backends

---

## Why LineBridge?

- Reuse old Android phones as inbound/outbound phone lines
- Turn simple doorbells or intercoms into SIP endpoints
- Experiment with low-cost telephony hardware
- Build a bridge between embedded devices and PBXs
- Explore telephony signaling without heavy stacks

---

## Repository Structure (initial)
