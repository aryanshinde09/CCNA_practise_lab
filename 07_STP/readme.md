## STP 
Adding STP to to prevent switching loops and broadcast storms while keeping blocked STP port as redundant port.

## layout
![alt text](screenshots/layout.png)


## What i did (overview)
- Made SW1 a root bridge with priority 4096
- Gave SW2 lower priority than default to win its tie against SW3
- On SW3, left the priority at the default (32768)
- Even if the link between SW1 and SW3 fails, it will automatically open the blocked STP port on SW3

Note: In cisco packet tracer Switches already comes configured with STP.

## Configurations

### For SW1 (root bridge)

```
enable
configure terminal

spanning-tree mode pvst
spanning-tree vlan 1 priority 4096
```
![alt text](screenshots/SW1_STP.png)

### For SW2

```
spanning-tree vlan 1 priority 28672
```
![alt text](screenshots/SW2_STP.png)

### For SW3 left it as default

![alt text](screenshots/SW3_STP.png)

## Results

Before STP was configured it caused broadcast storms, packet loss.

Green packet = ARP AND Black packet = ICMP

Ping: PC1 -> PC2

![Demo GIF](gifs/no_stp.gif)
 
 
After STP was configured

Ping: PC1 -> PC2

![Demo GIF](gifs/stp_added.gif)


Now if the link between SW1 to SW3 fails, SW3's blocked port will transition to forwarding after about 30–50 seconds:

Ping: PC1 -> PC2

![Demo GIF](gifs/stp_switchover.gif)


## Root bridge election

Bridge ID = priority + VLAN ID (the extended system ID) + MAC address. The lowest value wins.

SW1: 4096 + 1 = 4097
SW2: 28672 + 1 = 28673
SW3: 32768 + 1 = 32769

When SW2 and SW3 receive SW1's BPDU, they see a lower root ID than their own. They stop claiming to be root and start relaying SW1's BPDUs instead. If all switches has default vlaue it would be tie on 32769, then only the one with lowest MAC address would win.

## What i learned

- Spanning Tree Protocol (STP) automatically prevents switching loops and broadcast storms on a network by finding redundant paths and blocking extra links while keeping them on standby for failover.
