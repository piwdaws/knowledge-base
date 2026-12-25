# Local network (Layers 2 and 3)

## ARP
- Host knows B's IP but not its MAC. It broadcasts an **ARP request** (dest MAC `ff:ff:ff:ff:ff:ff`).
- B answers with a **unicast ARP reply**. A caches it (entries expire).
- View cache: `ip neigh` or `arp -a`
- No authentication, so any host can lie (**ARP spoofing**, see Module 8).

## Local vs remote delivery
- Host applies its **mask** to the destination. If outside its subnet, it sends to the **default gateway**.
- It ARPs for the **gateway's** IP, never for the remote IP.
- **IPs stay the same end to end. MACs change at every hop.** Each router replaces both source and destination MAC.
- NAT (home routers) also rewrites the source IP.

## Switch
- Learns from the **source MAC** of every frame, recording MAC and port.
- Unknown destination: **flood** out all ports except the incoming one.
- Known destination: forward out **that port only**.
- Entries age out after a few minutes.
- Because of this, another host on the switch can't see unicast traffic between A and B. To see it, an attacker needs **ARP spoofing** or **MAC flooding** (fills the table so the switch falls back to flooding). Promiscuous mode alone doesn't help, since the frames never reach the port.
- Switches handle **frames** (L2), not packets.

## Routing table
- Longest prefix match wins. `0.0.0.0/0` is the default route.
- Entries come from **connected routes** (added when an interface gets an IP), **static routes**, and **routing protocols** (OSPF, BGP).
- Pentest: `ip route` on a compromised host shows networks you can pivot to.

## ICMP, ping, traceroute
- Traceroute manipulates **TTL**, starting at 1 and raising it each round.
- The router that drops the packet at TTL 0 sends **ICMP Time Exceeded**. Traceroute records that router's source IP.
- Reaching the destination: ICMP probes (Windows) get **Echo Reply**. UDP probes (Linux default) get **Port Unreachable**.
- 3 probes per hop. `* * *` means no reply, often a firewall.

## VLANs
- Split one switch into separate **broadcast domains** (less broadcast noise, segmentation).
- Each VLAN is its own subnet, so VLAN to VLAN traffic needs a router.
- **Trunk** links carry several VLANs using **802.1Q tags** ("router on a stick", or a Layer 3 switch).
- Pentest: misconfigured switches allow **VLAN hopping**. Ask "which VLAN am I in, what can I reach?"

## Broadcast
| Type | Address | Example |
|---|---|---|
| L2 broadcast | MAC `ff:ff:ff:ff:ff:ff` | ARP request |
| Limited broadcast | IP `255.255.255.255` | DHCP Discover |
| Directed broadcast | subnet's last address, e.g. `192.168.1.255` | all hosts in that subnet |

- Switch floods broadcasts within the VLAN. **Routers don't forward them.**
- **Broadcast domain** = set of devices that receive each other's broadcasts. Boundary is a router or VLAN.
- IPv6 has no broadcast. It uses multicast (NDP replaces ARP).
- Risks: broadcast storms (switch loops), smurf attacks (directed broadcast amplification).