## OSPF
Multi-area OSPFv2 network with a backbone area, two Area Border Routers (ABRs), an Autonomous System Boundary Router (ASBR) and a simulated ISP.

It demonstrates inter-area routing, default route origination, equal-cost paths and link-failure convergence.

## Layout
![alt text](screenshots/layout.png)

### Addressing:

| Device | Interface |           IP address           |       Connected to      |
|:------:|:---------:|:------------------------------:|:-----------------------:|
| R1     | Gi0/0     | 10.0.12.1/30                   | R2 Gi0/0                |
| R1     | Gi0/1     | 10.0.13.1/30                   | R3 Gi0/1                |
| R1     | Gi0/2     | 10.1.1.1/24                    | SW1                     |
| R2     | Gi0/0     | 10.0.12.2/30                   | R1 Gi0/0                |
| R2     | Gi0/1     | 10.0.23.1/30                   | R3 Gi0/0                |
| R2     | Gi0/2     | 203.0.113.1/30                 | R4 Gi0/0                |
| R3     | Gi0/0     | 10.0.23.2/30                   | R2 Gi0/1                |
| R3     | Gi0/1     | 10.0.13.2/30                   | R1 Gi0/1                |
| R3     | Gi0/2     | 10.2.2.1/24                    | SW2                     |
| R4     | Gi0/0     | 203.0.113.2/30                 | R2 Gi0/2                |
| R4     | Loopback0 | 8.8.8.8/32                     | simulated Internet host |
| PC1    | NIC       | 10.1.1.10/24, gateway 10.1.1.1 | SW1                     |
| PC2    | NIC       | 10.1.1.11/24, gateway 10.1.1.1 | SW1                     |
| PC3    | NIC       | 10.2.2.10/24, gateway 10.2.2.1 | SW2                     |

## What i did (Overview)
- R1, R2 and R3 form the Area 0 backbone. R1's LAN (10.1.1.0/24) is Area 1, and R3's LAN (10.2.2.0/24) is Area 2.

- R1 and R3 are ABRs connecting Areas 1 and 2 to the backbone. R2 is the ASBR connected to R4, which acts as the ISP.

- Added a static default route on R2 pointing to the ISP and advertised it into OSPF with `default-information originate`. R4 has a static return route to 10.0.0.0/8.

- Shutting down the R1–R3 link rerouted traffic through R2, and shutting down the R2–R4 link removed the default route from the network.

- The ISP (R4) is there to give the network something outside the OSPF domain to connect to. Without it, every router would be in OSPF and the lab would only show intra-area and inter-area routing.

## Device Configuration

#### R1 (ABR: Area 0 and Area 1)

```
interface g0/0
 ip address 10.0.12.1 255.255.255.252
 no shutdown
interface g0/1
 ip address 10.0.13.1 255.255.255.252
 no shutdown
interface g0/2
 ip address 10.1.1.1 255.255.255.0
 no shutdown

router ospf 1
 router-id 1.1.1.1
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.13.0 0.0.0.3 area 0
 network 10.1.1.0 0.0.0.255 area 1
 passive-interface g0/2
```

#### R2 (ASBR, backbone)

```
interface g0/0
 ip address 10.0.12.2 255.255.255.252
 no shutdown
interface g0/1
 ip address 10.0.23.1 255.255.255.252
 no shutdown
interface g0/2
 ip address 203.0.113.1 255.255.255.252
 no shutdown

ip route 0.0.0.0 0.0.0.0 203.0.113.2

router ospf 1
 router-id 2.2.2.2
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.23.0 0.0.0.3 area 0
 default-information originate

```

#### R3 (ABR: Area 0 and Area 2)

```
hostname R3
interface g0/0
 ip address 10.0.23.2 255.255.255.252
 no shutdown
interface g0/1
 ip address 10.0.13.2 255.255.255.252
 no shutdown
interface g0/2
 ip address 10.2.2.1 255.255.255.0
 no shutdown

router ospf 1
 router-id 3.3.3.3
 network 10.0.23.0 0.0.0.3 area 0
 network 10.0.13.0 0.0.0.3 area 0
 network 10.2.2.0 0.0.0.255 area 2
 passive-interface g0/2

```

#### R4 (ISP, static routing only)

```
hostname R4
interface g0/0
 ip address 203.0.113.2 255.255.255.252
 no shutdown

interface loopback0
 ip address 8.8.8.8 255.255.255.255
ip route 10.0.0.0 255.0.0.0 203.0.113.1
```

## Verification

R1 sees R2 (2.2.2.2) and R3 (3.3.3.3) as OSPF neighbors

![alt text](screenshots/OSPF_R1_neighbour.png)

`show ip ospf` On R1 = Output says it is an area border router, with Area 0 and Area 1 listed

![alt text](screenshots/OSPF_R1_ip.png)

`show ip route ospf` Output on R1

![alt text](screenshots/OSPF_R1_IP_Route.png)

- O IA is the inter-area route for Area 2, learned through R3, the ABR.
- O*E2 is the default route injected by the ASBR (R2).
- 10.0.23.0/30 has two equal-cost paths (via R2 and via R3), so OSPF load-balances between them.
- Each Gigabit link has an OSPF cost of 1, so the metric to 10.2.2.0/24 is 2 (one link plus the LAN interface).

## Connectivity tests

Pinging PC1 -> PC3

Green packet = ARP ; Black packet = ICMP

![ping Demo](gifs/PC1_PC3_Ping.gif)


Pinging PC1 to 8.8.8.8 (ISP), 
Success, through the default route to R2 then R4

![ping Demo](gifs/PC1_ISP_Ping.gif)


## Failover Tests

Turning off the G0/1 path on R1 and the route will automatically update 

![alt text](screenshots/sutdown_path.png)

On R1 The Path changed

![alt text](screenshots/R1_failover_path.png)

Green packet = ARP ; Pink packet = ICMP

![ping demo ](gifs/PC1_PC3_Ping_failover.gif)

