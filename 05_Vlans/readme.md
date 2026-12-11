## VLANs 
Created 3 Vlans network

## layout
![alt text](screenshots/layout.png)

## What i did (overview)
- Configured SW1 to have 3 vlans 
    - VLAN 10 for fa0/1 and fa0/2 interface (Sales department)
    - VLAN 20 for fa0/3 and fa0/4 interface (HR department)
    - VLAN 30 for fa0/5 and fa0/6 interface (Engineering department)

## Configurations

### For SW1:

```
enable
configure terminal

vlan 10
 name Sales

vlan 20
 name HR

vlan 30
 name Engineering


interface range fa0/1-2
 switchport mode access
 switchport access vlan 10

interface range fa0/3-4
 switchport mode access
 switchport access vlan 20

interface range fa0/5-6
 switchport mode access
 switchport access vlan 30

```

## Results

Before VLANS, any pc in the network was able to send broadcast address to all interfaces connected to switch:

Ping : PC1 -> PC2 

Green packets are ARP protocol

![Demo GIF](gifs/pc2_ping_no_vlan.gif)


After VLANs, each Departments are isolated and have its own broadcast domain:

Ping : PC1 -> PC2
Green packets are ARP protocol

![Demo GIF](gifs/pc2_ping_vlan.gif)

## What i learned

VLANs (Virtual Local Area Networks) are best for logically dividing a physical network into separate virtual networks to improve security, cut down broadcast traffic.

For making VLANs talk to each other i now need to add router (Router on a stick) in next lab