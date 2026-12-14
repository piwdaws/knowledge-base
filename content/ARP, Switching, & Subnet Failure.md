![[01-arp-switching.pkt]]

# Setup

- Two PCs (PC0 and PC1) are connected to one switch using copper straight-through cables.
- PC0 is configured with IP `192.168.1.10` and PC1 with `192.168.1.20` (both using a `/24` or `255.255.255.0` subnet mask).

---

# Normal Ping (Same Network)

- PC0 initiates a `ping` to PC1 (`192.168.1.20`), generating an **ICMP Echo Request**.
- Because PC0 does not have PC1's MAC address in its ARP cache, it holds the ICMP packet and broadcasts an **ARP Request** asking which device owns `192.168.1.20`.
- PC1 receives the request and responds with a unicast **ARP Reply** containing its MAC address.
- PC0 saves PC1's MAC address in its ARP table, encapsulates the waiting **ICMP Echo Request** in an Ethernet frame, and sends it to PC1.
- PC1 receives the request and replies with an **ICMP Echo Reply**.

---

# Break 1: Different Subnet with No Default Gateway

- PC1's IP address is changed to `192.168.2.20` with no default gateway configured on either PC.
- When PC0 pings `192.168.2.20`, it compares the destination IP with its own IP and subnet mask, determining that PC1 is on a different network.
- For off-network traffic, PC0 looks for a default gateway to forward the packet.
- Because no default gateway is configured, PC0 drops the packet immediately (resulting in a `Destination host unreachable` or `Request timed out` message without sending any ARP or ICMP traffic onto the network).

---

# Break 2: Different Subnet with a Non-Existent Default Gateway

- A non-existent default gateway (`192.168.1.1`) is configured on PC0.
- When PC0 pings `192.168.2.20`, it recognizes the traffic is off-network and attempts to send the ICMP packet to the default gateway's MAC address instead of PC1's.
- Because PC0 does not have the gateway's MAC address cached, it broadcasts an **ARP Request** asking _"Who has 192.168.1.1?"_.
- Since no device on the network owns `192.168.1.1`, PC0 never receives an ARP Reply, cannot encapsulate the ICMP packet, and the ping times out.

