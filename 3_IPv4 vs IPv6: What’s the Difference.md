# IP Addressing and Networking Fundamentals

## Introduction to Domain Names and IP Addresses

When you type a website address like `netflix.com` into your browser, you're not actually using an IP address—you're using a **domain name**. This human-readable name needs to be translated into a machine-readable IP address so your device can communicate with the server.

### How Domain Name Resolution Works

```mermaid
graph LR
    A[Your PC] -->|1. Request netflix.com| B[DNS Resolver]
    B -->|2. Returns IP: 52.68.215.225| A
    A -->|3. Connects using IP| C[Netflix Server]
    C -->|4. Sends data back| A
```

**Step-by-step process:**

1. Your computer sends a request for `netflix.com` to a DNS Resolver
2. The DNS Resolver looks up the IP address associated with that domain (e.g., `52.68.215.225`)
3. Your computer uses this IP address to connect directly to Netflix's server
4. The server responds and sends the requested information back to your PC

**Key Point:** Domain names are for human convenience. The actual internet communication happens using IP addresses.

## Understanding IP Address Structure

An IP address consists of four groups of numbers separated by dots. Each group is called an **octet**.

### Example IP Address

```
192.168.1.102
 │   │   │  │
 └───┴───┴──┴── Four octets
```

**Important characteristics of octets:**
- Each octet is a number between **0 and 255** (inclusive)
- IP addresses are always positive (no negative values)
- Total range: `0.0.0.0` to `255.255.255.255`

### Why the Range 0-255?

Each octet represents 8 bits (1 byte) in binary:
- Minimum value: `00000000` (binary) = 0 (decimal)
- Maximum value: `11111111` (binary) = 255 (decimal)

**Mathematical calculation:**

$$2^8 = 256 \text{ possible values}$$

$$\text{Range: } 0 \text{ to } 255 \text{ (256 total values)}$$

## Network Configuration: The Three Key Components

When you check your device's network settings, you'll see three important pieces of information:

| Component | Example Value | Purpose |
|-----------|---------------|---------|
| **IP Address** | `192.168.1.102` | Unique identifier for your device on the network |
| **Subnet Mask** | `255.255.255.0` | Defines which part is the network and which is the host |
| **Default Gateway** | `192.168.1.1` | Router's address for accessing external networks |

### Subnet Mask Explained

The subnet mask determines which portion of the IP address identifies the network and which portion identifies the individual device (host).

**How to read a subnet mask:**

```
IP Address:    192.168.1.102
Subnet Mask:   255.255.255.0
               │   │   │   │
               └───┴───┴───┴── Network vs Host separation
```

**Understanding the values:**

- **255** in subnet mask = This octet is **locked** (part of the network address)
- **0** in subnet mask = This octet can **change** (identifies different hosts)

In the example `255.255.255.0`:
- First three octets (`192.168.1`) = **Network portion** (locked)
- Last octet (`102`) = **Host portion** (can vary)

### Network vs Host Portions

```mermaid
graph TD
    A[IP Address: 192.168.1.102] --> B[Network Portion: 192.168.1]
    A --> C[Host Portion: 102]
    B --> D[Identifies which network the device is on]
    C --> E[Identifies the specific device within that network]
```

## How Devices Communicate on a Network

Your home router assigns IP addresses to all devices on your network. Let's look at a typical home network:

### Example Home Network

| Device | IP Address | Network Part | Host Part |
|--------|-----------|--------------|-----------|
| PC | `192.168.1.102` | `192.168.1` | `102` |
| Phone | `192.168.1.138` | `192.168.1` | `138` |
| Apple Watch | `192.168.1.211` | `192.168.1` | `211` |
| Fridge | `192.168.1.201` | `192.168.1` | `201` |
| Router (Gateway) | `192.168.1.1` | `192.168.1` | `1` |

**Notice:** All devices share the same network portion (`192.168.1`) but have different host portions.

### Communication Rules

```mermaid
graph TD
    A[Device wants to communicate] --> B{Check first 3 octets}
    B -->|Same network| C[Direct communication within network]
    B -->|Different network| D[Route through Default Gateway]
    D --> E[Router forwards to external network]
```

**Same Network Communication:**
- PC (`192.168.1.102`) wants to talk to Phone (`192.168.1.138`)
- First three octets match: `192.168.1` = `192.168.1`
- Devices can communicate directly within the local network

**Different Network Communication:**
- PC (`192.168.1.102`) wants to reach Netflix (`52.68.215.225`)
- First three octets don't match: `192.168.1` ≠ `52.68.215`
- Traffic must go through the router (default gateway) to reach the external network

### The Role of the Default Gateway (Router)

The default gateway acts as the "exit point" from your local network:

1. **Checks the destination IP address**
2. **Compares network portions:**
   - If same network → forwards within local network
   - If different network → sends to external internet
3. **Acts as intermediary** between your private network and the public internet

## IPv4 vs IPv6: Address Space and the Future

### IPv4 (Current Standard)

**Structure:**
- 32-bit address
- Four octets (4 bytes)
- Example: `192.168.1.102`

**Total possible addresses:**

$$\text{Total IPv4 addresses} = 2^{32} = 4{,}294{,}967{,}296$$

$$\approx 4.3 \text{ billion addresses}$$

**The Problem:** With more than 4 billion devices connected to the internet (smartphones, IoT devices, computers, etc.), we've exceeded this limit.

### IPv6 (Future Standard)

**Structure:**
- 128-bit address
- Eight groups of hexadecimal numbers
- Example: `2001:0db8:85a3:0000:0000:8a2e:0370:7334`

**Total possible addresses:**

$$\text{Total IPv6 addresses} = 2^{128}$$

$$= 340{,}282{,}366{,}920{,}938{,}463{,}463{,}374{,}607{,}431{,}768{,}211{,}456$$

$$\approx 340 \text{ undecillion addresses}$$

$$\text{(340 trillion trillion trillion addresses)}$$

### Comparison Table

| Feature | IPv4 | IPv6 |
|---------|------|------|
| **Address Size** | 32 bits | 128 bits |
| **Format** | Decimal (0-255) | Hexadecimal (0-F) |
| **Total Addresses** | ~4.3 billion | ~340 undecillion |
| **Example** | `192.168.1.102` | `2001:0db8:85a3::8a2e:0370:7334` |
| **Adoption** | Currently dominant | Gradually replacing IPv4 |

**Why the transition matters:**
- Every device needs a unique IP address
- IoT (Internet of Things) is creating billions of new connected devices
- IPv6 provides enough addresses for every device on Earth and beyond

## Key Concepts Summary

```mermaid
mindmap
  root((IP Addressing))
    Domain Names
      Human readable
      Converted by DNS
      Example: netflix.com
    IP Address Structure
      Four octets
      Range: 0-255 each
      Example: 192.168.1.102
    Subnet Mask
      255 = locked/network
      0 = variable/host
      Example: 255.255.255.0
    Network Communication
      Same network = direct
      Different network = via gateway
      Router assigns addresses
    IP Versions
      IPv4: 32-bit, 4 billion addresses
      IPv6: 128-bit, 340 trillion trillion addresses
```

## Practical Examples

### Example 1: Determining if Devices Are on the Same Network

Given two IP addresses, determine if they're on the same network:

**Device A:** `192.168.1.50` (Subnet mask: `255.255.255.0`)  
**Device B:** `192.168.1.75` (Subnet mask: `255.255.255.0`)

**Analysis:**
1. Compare the network portions (first three octets)
2. Device A network: `192.168.1`
3. Device B network: `192.168.1`
4. **Result:** Same network ✓ → Can communicate directly

**Device C:** `192.168.2.50` (Subnet mask: `255.255.255.0`)  
**Device A:** `192.168.1.50` (Subnet mask: `255.255.255.0`)

**Analysis:**
1. Device C network: `192.168.2`
2. Device A network: `192.168.1`
3. **Result:** Different networks ✗ → Must communicate through router

### Example 2: Reading Your Network Configuration

Your device shows:
```
IP Address:      10.0.0.45
Subnet Mask:     255.255.255.0
Default Gateway: 10.0.0.1
```

**Interpretation:**
- **Your device address:** `10.0.0.45` (host 45 on the network)
- **Your network:** `10.0.0.x` (all devices with IPs from `10.0.0.1` to `10.0.0.254`)
- **Your router:** `10.0.0.1` (gateway to internet)
- **Available host addresses:** `10.0.0.2` through `10.0.0.254` (253 devices possible)

## Important Reminders

1. **All octets range from 0 to 255** - no exceptions
2. **Subnet mask of 255 = locked (network), 0 = variable (host)**
3. **Same network portion = direct communication, different = via router**
4. **Domain names (like netflix.com) must be resolved to IP addresses via DNS**
5. **IPv4 is running out of addresses; IPv6 is the solution**
6. **The router (default gateway) assigns IP addresses to devices and manages network traffic**
