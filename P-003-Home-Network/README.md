# P-003 | Mapping the first hop from my laptop

[All labs](../README.md) · Windows and Lucidchart · September 2026

I started my home network diagram with the laptop I was using. Windows showed me several addresses, and I needed to work out which one belonged to the laptop and which one to put beside the router.

## How I identified the gateway

1. I ran `ipconfig /all` and found the IPv4 address, physical address and default gateway for the connected adapter.
2. I pinged the default gateway. All four requests came back.
3. I ran `arp -a` and matched the gateway's IPv4 address to the physical address in the local ARP table.

The physical address beside my own adapter in `ipconfig` belonged to the laptop. The entry for the gateway in the ARP table gave me the address to use for the router's local interface.

```mermaid
flowchart LR
    L[Windows laptop] <-->|Four replies| G[Local gateway]
    G -.->|Outside this test| I[Internet]
```

I drew the original map in Lucidchart. This simplified version follows my September notes and shows only the connection I checked. I've left out real addresses, household devices and the Wi-Fi name.

The result told me that I could reach the gateway. In the pfSense lab, I also used a public IP test and a hostname test so I could tell where a connection stopped working.

[See the three checks I used with pfSense](../P-002-pfSense/README.md)
