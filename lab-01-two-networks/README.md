<!--
TO FINISH THIS PAGE
[ ] Save the Packet Tracer file here as lab1.pkt
[ ] Save "show running-config" from R1, SW1 and SW2 as configs/R1.txt, configs/SW1.txt
    and configs/SW2.txt. Delete the "enable secret" line first.
[ ] Save a screenshot of the topology as images/topology.png
[ ] Fill in the Result column, the faults, and what you learned
[ ] Change the status here and in the main README to Complete
Text inside these comment marks does not show on the GitHub page.
-->

# Lab 1: Two networks through a router

**Status:** In progress
**Topics:** subnetting, router interfaces, default gateways

## Goal

Split 192.168.10.0/24 into /26 subnets, place two of them on separate switches, and route traffic between them.

## Topology

```mermaid
graph TD
    R1[R1, Cisco 2911]
    SW1[SW1, Cisco 2960]
    SW2[SW2, Cisco 2960]
    R1 ---|"G0/0 to G0/1"| SW1
    R1 ---|"G0/1 to G0/1"| SW2
    SW1 ---|F0/1| PC1
    SW1 ---|F0/2| PC2
    SW2 ---|F0/1| PC3
    SW2 ---|F0/2| PC4
```

<!-- When the screenshot is saved, add this line outside the comment:
![Topology in Packet Tracer](images/topology.png)
-->

## Addressing

| Network | Subnet | Usable range | Broadcast |
| --- | --- | --- | --- |
| LAN A | 192.168.10.0/26 | .1 to .62 | .63 |
| LAN B | 192.168.10.64/26 | .65 to .126 | .127 |

| Device | Address | Default gateway |
| --- | --- | --- |
| R1 G0/0 | 192.168.10.1/26 | None |
| R1 G0/1 | 192.168.10.65/26 | None |
| PC1 | 192.168.10.10/26 | 192.168.10.1 |
| PC2 | 192.168.10.11/26 | 192.168.10.1 |
| PC3 | 192.168.10.74/26 | 192.168.10.65 |
| PC4 | 192.168.10.75/26 | 192.168.10.65 |

## Checks

| Check | Expected | Result |
| --- | --- | --- |
| `show ip interface brief` on R1 | G0/0 and G0/1 are up/up | |
| `show ip route` on R1 | Two connected /26 networks | |
| PC1 pings PC2 | Works inside one subnet | |
| PC1 pings PC3 | Works across the router | |
| `show mac address-table` on SW1 | Addresses learned on its ports | |

## Faults and fixes

I introduced each fault on purpose, predicted the effect, then tested it.

### 1. Wrong default gateway on PC1

- **Change:** PC1's gateway set to 192.168.10.5
- **What I saw:**
- **Why it happens:**
- **How I would find it:**

### 2. Router interface shut down

- **Change:** G0/1 on R1 shut down
- **What I saw:**
- **Why it happens:**
- **How I would find it:**

### 3. PC3 addressed for the wrong subnet

- **Change:** PC3's address set to 192.168.10.20, gateway unchanged
- **What I saw:**
- **Why it happens:**
- **How I would find it:**

## What I learned

<!-- Two or three sentences in your own words. -->
