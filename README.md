# Seamless Data Transmission through Hybrid LiFi/WiFi Communication

This project creates a hybrid LiFi/WiFi network for seamless connectivity. It leverages LiFi's ultra-high speeds for stationary tasks and WiFi's broad coverage for mobility. A smart controller manages an automatic handover, switching between LiFi /WiFi based on signal strength, eliminating connection drops and ensuring a continuous user experience.

![Project Banner](https://img.shields.io/badge/Project-Hybrid%20LiFi%2FWiFi%20Network-blue)
![Status](https://img.shields.io/badge/Status-In%20Development-yellow)
![License](https://img.shields.io/badge/License-MIT-green)

A novel networking project to create an intelligent, hybrid wireless system that integrates LiFi (Light Fidelity) and WiFi (Wireless Fidelity) to provide uninterrupted, high-performance data transmission.

---

## 📖 Table of Contents
* [Problem Statement](#-problem-statement)
* [Proposed Solution](#-proposed-solution)
* [Key Features](#-key-features)
* [System Architecture](#-system-architecture)
* [Technology Stack](#-technology-stack)
* [How It Works](#-how-it-works-handover-logic)
* [Getting Started](#-getting-started)
* [Contributing](#-contributing)
* [License](#-license)

---

## 🎯 Problem Statement

Modern wireless users demand both **high speed** and **constant mobility**. These two requirements are often in conflict:

* **WiFi (RF-based):** Offers excellent mobility and coverage but suffers from spectrum congestion, interference, and inconsistent speeds in high-density areas.
* **LiFi (VLC-based):** Delivers ultra-fast, secure, and interference-free data via visible light. However, it is limited by its strict line-of-sight (LoS) requirement and cannot penetrate walls, making mobility a major challenge.

Relying on either technology alone leads to a compromised user experience (e.g., a video call dropping when moving out of a LiFi-enabled room).

---

## 💡 Proposed Solution

This project implements a **hybrid network architecture** that intelligently unifies LiFi and WiFi. The system is managed by a central network controller that monitors connection quality and user location in real-time.

This controller facilitates **seamless, "make-before-break" handovers**, automatically switching a user's connection between LiFi and WiFi access points without any perceptible interruption. The goal is to leverage LiFi for high-bandwidth, stationary tasks and WiFi for mobility, creating a single, robust, and efficient network.

---

## ✨ Key Features

* **Seamless Handover:** Intelligently switches between LiFi and WiFi networks based on signal strength (RSSI), network load, and user mobility, ensuring zero packet loss during transition.
* **Dynamic Load Balancing:** Automatically offloads high-bandwidth, low-mobility users to the LiFi network, freeing up the WiFi spectrum for mobile users and improving overall network throughput.
* **Quality of Service (QoS) Management:** Prioritizes traffic (like video streaming or VoIP) to ensure a smooth, uninterrupted experience during handovers.
* **Centralized Control:** Uses a Software-Defined Networking (SDN) inspired controller to manage all APs (both LiFi and WiFi) from a single point.

---

## 🏗️ System Architecture

The network consists of three primary components:

1.  **User Equipment (UE):** A device (e.g., laptop, smartphone) equipped with a **hybrid dongle** containing both a WiFi antenna and a LiFi photodetector.
2.  **Access Points (APs):**
    * **LiFi APs:** LED light fixtures equipped with data modulation hardware.
    * **WiFi APs:** Standard wireless routers.
3.  **Hybrid Network Controller:** A central server that runs the handover algorithms. It communicates with all APs to gather network state and sends commands to switch user connections.

+---------------------------+
| Hybrid Network Controller |
| (Handover & Load Logic)   |
+-------------+-------------+
              |
      +-------+-------+
      |               |
+-----v-----+   +-----v-----+
|  WiFi AP  |   |  LiFi AP  |
|  (RF)     |   |  (Light)  |
+-----+-----+   +-----+-----+
      |               |
      +-------+-------+
              |
      +-------v-------+
      | Hybrid Dongle |
      | (User Device) |
      +---------------+

---

## 🔧 Technology Stack

* **Controller Logic:** **Python 3** (using frameworks like Flask/FastAPI for API-based control, or an SDN controller like Ryu).
* **Network Simulation (Optional):** **OMNeT++**, **ns-3**, or **Mininet** to model the hybrid network and test handover algorithms.
* **Hardware Prototyping (Optional):**
    * **LiFi AP/Receiver:** Raspberry Pi / Arduino, LEDs, and Photodetectors.
    * **Controller:** Raspberry Pi or a dedicated PC.
* **Networking Protocols:** TCP/IP, UDP, 802.11 (WiFi), 802.15.7 (LiFi).

---

## ⚙️ How It Works: Handover Logic

1.  **Monitor:** The hybrid dongle continuously measures the signal strength (RSSI) from all nearby LiFi and WiFi APs and reports this to the controller.
2.  **Evaluate:** The controller analyzes these metrics.
    * `IF` LiFi signal is strong (> Threshold_High) `THEN` prioritize LiFi for high speed.
    * `IF` LiFi signal is weakening (< Threshold_Low) `AND` WiFi signal is strong `THEN` prepare for handover.
3.  **Execute (Make-Before-Break):**
    * The controller establishes a connection to the target WiFi AP *while* the LiFi connection is still active.
    * Once the new link is stable, it seamlessly switches the data flow.
    * The old LiFi link is terminated.
4.  **Result:** The user (e.g., on a video call) experiences zero downtime or lag.

---

## 🚀 Getting Started

To get a local copy up and running, follow these steps.

### Prerequisites

* Python 3.8+
* (If simulating) An installation of ns-3 or your chosen simulator.

### Installation

1.  Clone the repository:
    ```sh
    git clone [https://github.com/your-username/hybrid-lifi-wifi.git](https://github.com/your-username/hybrid-lifi-wifi.git)
    ```
2.  Navigate to the project directory:
    ```sh
    cd hybrid-lifi-wifi
    ```
3.  Install the required Python packages (for the controller):
    ```sh
    pip install -r requirements.txt
    ```

### Running the Controller

```sh
python controller.py
