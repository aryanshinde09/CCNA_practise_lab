## DNS
Added a DNS server to LAN 02 and a Web server to LAN 0 


## Layout
![alt text](screenshots/layout.png)

## What i did (Overview)
- Created a new LAN network LAN 2 (192.168.2.0/24) 
- Added a DNS server to LAN2 and then added a web server to LAN 0 
- mapped the web server domain name to ip address in dns server
- Configured DHCP server on LAN1 to send DNS server address to all End devices
- added ip routes to R0, R1 and R2 for connectivity between them

## Configurations

### For R0:

```
enable
Conf t

## adding static ip routes to R1 and R2
ip route 192.168.1.0 255.255.255.0 10.0.0.2
ip route 192.168.2.0 255.255.255.0 10.0.0.2

## adding DHCP relay agent on G0/0 to get ip address from dhcp server in another network
interface GigabitEthernet0/0
ip helper-address 192.168.1.20
```

### For R1:

```
enable
Conf t

## adding static ip routes to R0 and R2
ip route 192.168.0.0 255.255.255.0 10.0.0.1
ip route 192.168.2.0 255.255.255.0 10.0.0.6

```

### For R2:

```
enable
Conf t

## adding static ip routes to R0 and R1
ip route 192.168.0.0 255.255.255.0 10.0.0.5
ip route 192.168.1.0 255.255.255.0 10.0.0.5

## adding DHCP relay agent on G0/0 to get ip address from dhcp server in another network
interface GigabitEthernet0/0
ip helper-address 192.168.1.20
```

### DNS server:

Added entry for http server hosted in 192.168.0.50
![alt text](screenshots/DNS_config.png)


### Web server:

Added a simple http server with index.html

![alt text](screenshots/http_server.png)


### DHCP server:

Added LAN2 and set dns to 192.168.2.50 to all LAN.

![alt text](screenshots/DHCP_config.png)

## Results

AS DHCP sends out DNS address with ip address, End Devices are able to translate domain names in ip address of web server and access the website.

Below are PC7 from LAN 2, PC5 From LAN1, PC1 from LAN0 able to reach the web server:


![alt text](screenshots/pc7_http_server.png)
---
![alt text](screenshots/pc5_website.png)
---
![alt text](screenshots/pc1_website.png)
---

## what i learned

Centralized DHCP server helps a lot with configuring all the End devices from a centralized location.
- able to send dns server address to all end devices.





