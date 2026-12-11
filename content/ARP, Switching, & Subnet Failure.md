![[01-arp-switching.pkt]]

# Setup
- 2 PC with 1 switches connected through copper straight through
- Set PC0 with 192.168.1.10 and PC1 with 192.168.1.20

--- 
# Normal ping
- PC0 start a ping to PC1 , which generate an ICMP echo request 
- Since PC0 didnt cache PC1 MAC Address, PC0 send an ARP request looking for device who own the 192.168.1.20
- PC1 receive the request and reply with ARP REPLY containing its MAC Address
- Now that PC0 receive the reply. Its cache PC1 MAC Address in its ARP table 

---
# Break 1
- PC1 moved to  `192.168.2.20` with no gateway setup.
- If we ping PC1 from PC0, the PC01 will look its own IP and subnet mask and ask if its on same network. If no, the ping will go to the default gateway
- But since we didnt setup the default gateway, the ping got nowhere to go and just timed out

---
# Break 2
- Added a gateway that doesnt exist. Set the default gateway in PC0 with `192.168.1.1`
- Once we setup, the ping will go to its gateway MAC instead since its off-network traffic.
- But since we didnt setting up a device with the gateway, PC0 wont get any response