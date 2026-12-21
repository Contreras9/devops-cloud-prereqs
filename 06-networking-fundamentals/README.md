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

Networks are classified by **geography**, meaning how large an area they cover.

| Type    | Full name                 | Coverage                       | Example                                                                                 |
| ------- | ------------------------- | ------------------------------ | --------------------------------------------------------------------------------------- |
| **PAN** | Personal Area Network     | A few meters, very small range | Bluetooth, your phone's hotspot, your own personal network                              |
| **LAN** | Local Area Network        | One home, office or building   | Devices connected together through cables or devices like a switch                      |
| **CAN** | Campus Area Network       | A few acres, several buildings | An office campus or college campus with computers connected together                    |
| **MAN** | Metropolitan Area Network | A city                         | A metro train computer network system                                                   |
| **WAN** | Wide Area Network         | Countries and continents       | Your smartphone accessing a website hosted in a data center in Europe over the internet |

From smallest to largest: **PAN → LAN → CAN → MAN → WAN**. The internet is the largest WAN.

---

## 4. Devices

_Lecture 48_

### Switch

- Connects all the devices in a network, such as computers, printers and servers, so they can **share resources**, for example in a small business network.
- Works **inside one network** (LAN), using **MAC addresses** (layer 2).

### Router

- **Receives and sends data** across computer networks.
- **Connects multiple networks together**, using **IP addresses** (layer 3).
- Routers are sometimes confused with hubs, modems or switches. The difference is that a router joins _different_ networks, while a switch connects devices _within_ a network.

| Device | Connects                   | Uses          | OSI layer |
| ------ | -------------------------- | ------------- | --------- |
| Switch | Devices within one network | MAC addresses | 2         |
| Router | Multiple networks          | IP addresses  | 3         |

---

## 5. Home Network

_Lecture 48_

You connect your computer, laptop or smartphone to your **Wi-Fi or wired router**. But a home "router" is **not just a router**. It's several devices in one box:

- **Switch / access point:** lets all the devices in your home connect. This is why all the devices on your LAN can communicate with each other.
- **Router:** handles the routing, plus **NAT** (Network Address Translation). NAT is the "magic" that lets all your devices share one connection to the internet.

### How it's connected

1. Your **Internet Service Provider (ISP)** runs a cable to your **modem**.
2. The modem connects to your **router**, which brings the internet into your network.
3. The **switch or access point** lets the computers in your home connect, and it connects to the router.

### How traffic flows

```
Laptop → Switch / Access point → Router → Modem → ISP / Internet
                                                        ↓
Laptop ← Switch / Access point ← Router ← Modem ←  response
```

Traffic generated on your laptop goes to the switch, then the router, then the modem and out to the internet, and the response comes back the same way.

---

## 6. IP Addresses

_Lecture 48_

Every device on a network has an **IP address**.

### Subnets

- A **subnet** (subnetwork) is a smaller network that is part of a larger network.
- Every subnet has its own **IP addressing scheme** (its own range of addresses).

### IPv4 address

- An IPv4 address is a **32-bit binary number**.
- It's usually written in **decimal**, but underneath it's binary.
- It's split into **4 octets**. Each octet is 8 bits (4 × 8 = 32), with a value from 0 to 255.

```
   192   .   168   .   100   .    1
1st octet  2nd octet  3rd octet  4th octet
11000000 . 10101000 . 01100100 . 00000001   ← the same address in binary
```

### IPv4 range

```
0.0.0.0  →  255.255.255.255
```

### Public vs private IP addresses

|                             | Public IP                                      | Private IP                             |
| --------------------------- | ---------------------------------------------- | -------------------------------------- |
| Used on                     | The **internet**                               | **Local networks** (home, office, lab) |
| Assigned by                 | Internet service providers and cloud providers | You, when you design your own network  |
| Reachable from the internet | Yes                                            | No, it needs NAT to reach the internet |

### Private IP ranges

| Class   | Range                             |
| ------- | --------------------------------- |
| Class A | `10.0.0.0` – `10.255.255.255`     |
| Class B | `172.16.0.0` – `172.31.255.255`   |
| Class C | `192.168.0.0` – `192.168.255.255` |

Any address outside these ranges is a public address (apart from a few reserved ranges, such as `127.0.0.1` for localhost).

> **My lab example:** my Vagrant VMs use private Class C addresses like `192.168.30.15`, and my home Wi-Fi uses `192.168.1.x`.

## 7. Protocols

_Lecture 49_

### What is a protocol?

In networking and communications, a **protocol** is the formal specification that defines the procedures to follow when **transmitting or receiving data**. Protocols define the **format, timing, sequence and error checking** used on the network.

### TCP vs UDP (layer 4, Transport)

The Transport layer has two main protocols, **TCP** and **UDP**. The protocols at layers 5, 6 and 7 are divided between these two: each one runs on top of either TCP or UDP.

|             | TCP                                                | UDP                                      |
| ----------- | -------------------------------------------------- | ---------------------------------------- |
| Full name   | Transmission Control Protocol                      | User Datagram Protocol                   |
| Reliability | **Reliable**: delivery is guaranteed               | **Unreliable**: no delivery guarantee    |
| Connection  | Performs a **3-way handshake** before sending data | No handshake, just sends                 |
| Ordering    | Data arrives in the correct sequence               | No proper sequencing of data units       |
| Speed       | Slower                                             | **Much faster**                          |
| Used when   | Data must arrive complete and correct              | Speed matters more than perfect delivery |
| Examples    | HTTP, HTTPS, FTP, SSH, SMTP                        | DNS, DHCP, TFTP                          |

Most applications use TCP for reliable, guaranteed transmission.

**The TCP 3-way handshake:**

```
Client  ── SYN ──────▶  Server     "I want to connect"
Client  ◀── SYN-ACK ──  Server     "OK, I'm ready"
Client  ── ACK ──────▶  Server     "Connected" (data can now flow)
```

> **Note:** The course lists **ARP and RARP** with UDP. They aren't carried over UDP. They work at a lower level, translating between IP and MAC addresses, so I've listed them under the Internet layer below instead.

### Common protocols and port numbers

| Protocol | Service                             | Transport | Port(s)  |
| -------- | ----------------------------------- | --------- | -------- |
| FTP      | File Transfer Protocol              | TCP       | 20, 21   |
| SSH      | Secure Shell (terminal)             | TCP       | 22       |
| Telnet   | Telnet terminal (unencrypted)       | TCP       | 23       |
| SMTP     | Simple Mail Transfer Protocol       | TCP       | 25       |
| DNS      | Domain Name System                  | UDP / TCP | 53       |
| DHCP     | Dynamic Host Configuration Protocol | UDP       | 67, 68   |
| HTTP     | Web                                 | TCP       | 80       |
| POP      | Post Office Protocol (POP2 / POP3)  | TCP       | 109, 110 |
| SNMP     | Simple Network Management Protocol  | UDP / TCP | 161, 162 |
| HTTPS    | Secure Web (SSL/TLS)                | TCP       | 443      |
| AFP      | Apple Filing Protocol               | TCP       | 548      |

- **DNS** mostly uses UDP 53. It uses TCP 53 for large responses and for copying zone data between DNS servers.
- **SNMP** mostly uses UDP.
- **SSH replaced Telnet**, because Telnet sends everything, including passwords, in plain text.

> **Note:** The course table lists AFP as "447, 548". AFP's port is **548**. The other number in tables like this is usually 427, which belongs to a related Apple discovery service.

### Ports I've used in my labs

| Port | Service               | Where I used it                               |
| ---- | --------------------- | --------------------------------------------- |
| 22   | SSH                   | `vagrant ssh`, `ssh devops@web02`, SSH tunnel |
| 80   | HTTP (Apache `httpd`) | Websites deployed by `websetup.sh`            |
| 3306 | MySQL / MariaDB       | WordPress database on `db1`                   |
| 8080 | Tomcat / Spring Boot  | Default port for my microservices             |

### OSI model vs TCP/IP model

The TCP/IP model is the one the internet actually uses. It groups the 7 OSI layers into 4.

| OSI model                                       | TCP/IP model          | Protocols                                            |
| ----------------------------------------------- | --------------------- | ---------------------------------------------------- |
| 7. Application<br>6. Presentation<br>5. Session | **Application**       | HTTP, HTTPS, FTP, TFTP, SMTP, Telnet, SSH, DNS, DHCP |
| 4. Transport                                    | **Transport**         | TCP, UDP                                             |
| 3. Network                                      | **Internet**          | IP, ICMP, ARP, RARP                                  |
| 2. Data Link<br>1. Physical                     | **Network Interface** | Ethernet, Wi-Fi                                      |

- **ICMP** is used by `ping`.
- **ARP** finds the MAC address that belongs to an IP address. **RARP** does the reverse.

### How IP addresses and port numbers work together

- The **IP address** finds the **machine**.
- The **port number** finds the **service (application) on that machine**.

**Example:** a Tomcat server running a web application needs to store data in a MySQL database server.

```
Tomcat server  ──▶  MySQL server IP : 3306
                    (which machine)  (which service)
```

Tomcat sends the traffic to the **destination IP address** of the MySQL server and the **port number** of the service, **3306** (MySQL's default port). That guarantees it reaches the right server and the right service on it.

**Key takeaway:** when two computers or virtual machines need to connect to each other, you should know:

1. Which **IP addresses** they're using
2. Which **port number** they're communicating on
3. Which **protocol** they're using (TCP or UDP, and the application protocol)

## 8. DNS & DHCP

_Lecture 49_

## 9. Network Commands

_Lecture 50_
