# Lab 1: Two networks through a router

**Status:** Complete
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
    SW1 ---|F0/1| PC0
    SW1 ---|F0/2| PC1
    SW2 ---|F0/1| PC2
    SW2 ---|F0/2| PC3
```

![Topology in Packet Tracer](images/lab1.png)

## Addressing

| Network | Subnet | Usable range | Broadcast |
| --- | --- | --- | --- |
| LAN A | 192.168.10.0/26 | .1 to .62 | .63 |
| LAN B | 192.168.10.64/26 | .65 to .126 | .127 |

| Device | Address | Default gateway |
| --- | --- | --- |
| R1 G0/0 | 192.168.10.1/26 | None |
| R1 G0/1 | 192.168.10.65/26 | None |
| PC0 | 192.168.10.10/26 | 192.168.10.1 |
| PC1 | 192.168.10.11/26 | 192.168.10.1 |
| PC2 | 192.168.10.74/26 | 192.168.10.65 |
| PC3 | 192.168.10.75/26 | 192.168.10.65 |

## Checks

| Check | Expected | Result |
| --- | --- | --- |
| `show ip interface brief` on R1 | G0/0 and G0/1 are up/up | Passed |
| `show ip route` on R1 | Two connected /26 networks | Passed |
| PC0 pings PC1 | Works inside one subnet | Passed |
| PC0 pings PC2 | Works across the router | Passed, 4 of 4 replies |
| `show mac address-table` on SW1 | Addresses learned on its ports | Passed |

![PC0 pinging PC2 across the router](images/lab1ping.png)

## Faults and fixes

I introduced each fault on purpose, predicted the effect, tested it, then put it right.

### 1. Wrong default gateway on PC0

- **Change:** PC0's gateway set to 192.168.10.5
- **Why it happens:** A PC delivers traffic for its own subnet directly, and sends everything else to its gateway. No device has the address 192.168.10.5, so traffic for the other subnet goes nowhere.
- **How I would find it:** Ping a PC in the same subnet, then one in the other subnet. If only the second fails, compare the gateway in `ipconfig` with the router port on that side.
- **Fix:** Set the gateway back to 192.168.10.1.

### 2. Router interface shut down

- **Change:** G0/1 on R1 shut down
- **What I saw:** As I predicted, the PCs on LAN A could not reach LAN B, while PCs on the same switch could still reach each other.
- **Why it happens:** G0/1 is the only way into LAN B. With the port shut down, there is no path between the two networks.
- **How I would find it:** `show ip interface brief` lists the port as administratively down, and the LAN B network is missing from `show ip route`.
- **Fix:** Run `configure terminal`, `interface g0/1`, `no shutdown`, then `end`.

### 3. PC2 addressed for the wrong subnet

- **Change:** PC2's address set to 192.168.10.20, gateway unchanged
- **What I saw:** Pings from PC2 timed out.
- **Why it happens:** The address belongs to LAN A, but the PC is connected to LAN B. It cannot reach anyone, because its address belongs to the other side of the network.
- **How I would find it:** Compare the address in `ipconfig` with the subnet used on that switch. The cable and link lights look normal, so the settings are the clue.
- **Fix:** Set the address back to 192.168.10.74.

## What I learned

This was a simple first lab to get acquainted with Cisco Packet Tracer. Shutting down one router port showed me that the router is the only link between the two networks: when the port went down, LAN A could no longer reach LAN B.
