## Routers
Adding Routers between two LAN and connecting them.


## Layout
![alt text](screenshots/layout.png)


## What I did (overview)
- Added Router R1 and R2 in between two LAN networks
- The link Between R1 and R2 needs its own subnet,because a router forwards traffic between networks. That's why is choose 10.0.0.0/8
- 10.0.0.0/8 is a private range, and I picked it so it clearly doesn't collide with 192.168 addresses


For R1 Configuration
- Set ip on interface G0/0 towards SW1 192.168.0.254/24
- Set ip on interface G0/1 towards R2 10.0.0.1/30 
- Also Set up ip route on R1 to forward packets destined for 192.168.1.0/24 subnet to have next hop  10.0.0.2/30. 

The below is for R1:
```
enable
configure terminal

interface G0/0
 ip address 192.168.0.254 255.255.255.0
 no shutdown

interface G0/1
 ip address 10.0.0.1 255.255.255.252
 no shutdown
exit

ip route 192.168.1.0 255.255.255.0 10.0.0.2
end
```

For R2 configuration:

- Set ip on interface G0/1 towards SW2 192.168.1.254/24
- Set ip on interface G0/0 towards R1 10.0.0.2/30
- Also Set up ip route on R2 to forward packets destined for 192.168.0.0/24 subnet to have next hop  10.0.0.1/30.

The below is for R2:

```
enable
configure terminal

interface G0/1
 ip address 192.168.1.254 255.255.255.0
 no shutdown

interface G0/0
 ip address 10.0.0.2 255.255.255.252
 no shutdown
exit

ip route 192.168.0.0 255.255.255.0 10.0.0.1
end
```

Note: Also added default gateway on both side of end devices. 
- PC1 to PC4 default gateway 192.168.0.254
- PC5 and PC6 default gateway 192.168.1.254

# Results
![alt text](screenshots/ping.png)
PC1 (192.168.0.1) is able to ping PC5(192.168.1.5)

## What i learned
- It is better to write down the plan on paper before which can help to avoid mistakes of searching which cable is connect to which interface or which ip to address to add.
- `Tracert` is a good tool to use to see where the packet is going from start to finish and watching where the packet gets dropped.




