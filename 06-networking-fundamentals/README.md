# 06 – Fundamentals of Networking

## Contents

1. [Components of a Computer Network](#1-components-of-a-computer-network)
2. [OSI Model](#2-osi-model)
3. [Classification](#3-classification)
4. [Devices](#4-devices)
5. [Home Network](#5-home-network)
6. [IP Addresses](#6-ip-addresses)
7. [Protocols](#7-protocols)
8. [DNS & DHCP](#8-dns--dhcp)
9. [Network Commands](#9-network-commands)

---

## 1. Components of a Computer Network

_Lecture 47_

### What is a computer network?

A computer network is communication between two or more **network interfaces**. Our devices have these network interfaces, and they let the devices form a network where they can exchange data.

### Components

1. **Two or more computers/devices**, such as computers, smartphones or any IoT device
2. **Links** to connect the devices: one or more cables, or a wireless network
3. **Network Interface Card (NIC)** on each device. The cable or wireless network connects to the NIC.
4. **The device itself**, which knows what to do with the data it receives over the network
5. **Switches**, to connect multiple network interfaces together
6. **Routers**, to connect multiple networks together
7. **Software**, starting with the **operating system (OS)** running on the device. It analyzes the data received over the network and presents it to the user.

These are the components generally used to create a computer network.

---

## 2. OSI Model

_Lecture 47_

### Overview

- **OSI** stands for **Open Systems Interconnection**, a communication model.
- The **ISO-OSI model** is a **7-layer architecture**, published by ISO in **1984**.
- Data moves down the layers on the sending device and up the layers on the receiving device.

### The 7 layers

| #   | Layer        | Data unit        | Purpose                                                        |
| --- | ------------ | ---------------- | -------------------------------------------------------------- |
| 7   | Application  | Data             | Allows apps and software to access network resources           |
| 6   | Presentation | Data             | Translates, encrypts/decrypts and compresses data              |
| 5   | Session      | Data             | Establishes, manages and terminates sessions                   |
| 4   | Transport    | Segments         | Reliable end-to-end delivery, acknowledgements, retransmission |
| 3   | Network      | Packets          | Moves data between different networks using IP addresses       |
| 2   | Data Link    | Frames           | Error-free transfer from one node to the next                  |
| 1   | Physical     | Bits (1s and 0s) | The actual physical connection between devices                 |

### Layer details (bottom to top)

#### Layer 1: Physical

- Responsible for the **actual physical connection** between devices, for example a cable from device A to device B, or wireless communication.
- Provides the mechanical and electrical specifications (cables, signals).
- Data is in **bits** (1s and 0s). It receives the signal, converts it into bits, and passes them to the Data Link layer.

#### Layer 2: Data Link

- Makes sure transfer is **error-free from one node to another**.
- Organizes the bits into **frames**, then passes the data to the Network layer.

#### Layer 3: Network

- Handles transmitting data between nodes located in **different networks**.
- Works with **IP addresses**.
- Assembles data into **packets** and places the **sender's and receiver's IP addresses in the header**.
- Packets travel from source to destination, which is what makes internetworking possible.

#### Layer 4: Transport

- Uses the services of the Network layer and provides services to the layers above it.
- Checks the connection and its reliability.
- Responsible for **end-to-end delivery of the complete message** (process-to-process delivery).
- Provides **acknowledgements**, and if data fails or is dropped, it **retransmits** it (error recovery).

#### Layer 5: Session

- **Establishes, manages and terminates sessions**.

#### Layer 6: Presentation

- Handles **security** of the connection: **encryption and decryption**.
- **Translates and compresses** data, then presents it to your apps and software, like browsers and mobile apps.

#### Layer 7: Application

- Allows apps and software to **access network resources**.

> **Note:** In the **TCP/IP model**, the Application, Presentation and Session layers are combined into a single Application layer.

### Devices and apps at each layer

| Layer                                   | Devices / apps                                | Works with    |
| --------------------------------------- | --------------------------------------------- | ------------- |
| 1. Physical                             | Hub, cables                                   | Bits          |
| 2. Data Link                            | Switch                                        | MAC addresses |
| 3. Network                              | Router, firewall, layer 3 switch              | IP addresses  |
| 4. Transport                            | Gateway                                       |               |
| 5–7. Session, Presentation, Application | Web server, mail server, browser, client apps |               |

- A **router** forwards data based on **IP addresses** (layer 3).
- A **switch** forwards data based on **MAC addresses** (layer 2).

> **Note:** Gateways and firewalls can also work at several layers depending on the type. The mapping above follows the course.

### Basic elements of a layered model

| Element       | Meaning                                                    |
| ------------- | ---------------------------------------------------------- |
| **Service**   | A set of actions that a layer offers to the layer above it |
| **Protocol**  | A set of rules that a layer uses to exchange information   |
| **Interface** | How the layers communicate with each other                 |

### What to know for now

1. The **name and purpose** of each layer
2. The **devices and apps** used at each layer
3. The **protocols** at each layer (covered later in the section)

---

## 3. Classification

_Lecture 48_

## 4. Devices

_Lecture 48_

## 5. Home Network

_Lecture 48_

## 6. IP Addresses

_Lecture 48_

## 7. Protocols

_Lecture 49_

## 8. DNS & DHCP

_Lecture 49_

## 9. Network Commands

_Lecture 50_
