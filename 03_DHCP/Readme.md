## DHCP 
Added a DHCP server to my layout

## layout

![Alt text](Screenshots/layout.png)

## What i did (Overview)

- Added a DHCP server on LAN 1 side.
- Configured a static ip of 192.168.1.20 to the DHCP server.
- Added a relay on R1 facing SW1


Add the relay on R1

```
 interface gigabitEthernet0/0
 ip helper-address 192.168.1.20
```

Below is the pool i configured on DHCP server:

![alt text](Screenshots/DHCP_conf.png)

The `server pool` was the default pool in DHCP configuration, I set that all to 0 as IT was not getting deleted.

![alt text](Screenshots/L1_DHCP_conf.png)

The `LAN 1` pool is the one for the 192.168.1.0/24 LAN

![alt text](Screenshots/L0_DHCP_conf.png)

The `LAN 0` pool is the one for the 192.168.0.0/24 LAN

## Results

PC from both LAN1 and LAN0 are able to get ip from DHCP server.

Below is A PC1 on LAN 0 getting a IP from DHCP: 

![alt text](Screenshots/PC1_ip_DHCP.png)

Below is A PC5 on LAN 1 getting a IP from DHCP: 

![alt text](Screenshots/PC5_ip_DHCP.png)

## What i learned


There was a issue of not getting DHCP ip on LAN0 but was able to ping the DHCP server. As DHCP broadcast were getting stopped at routers.
- `ip helper-address 192.168.1.20` helped forwarding DHCP broadcast requests from a LAN0 to a DHCP server on LAN1. 
