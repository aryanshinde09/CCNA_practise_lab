## Port security

A hands-on lab that demonstrates how `Cisco port security` protects a switch from unauthorized devices.

It uses one switch, three trusted PCs, a server and a rogue laptop, and shows the three violation modes (shutdown, restrict, protect) side by side.

## layout

![alt text](screenshots/layout.png)

## Devices and addressing

|    Device    |         Role         |   IP address   |  Subnet mask  |       Switch port      |
|:------------:|:--------------------:|:--------------:|:-------------:|:----------------------:|
| SW1          | Catalyst 2960 switch | n/a            | n/a           | n/a                    |
| PC1          | Trusted host         | 192.168.1.1    | 255.255.255.0 | Fa0/1                  |
| PC2          | Trusted host         | 192.168.1.2    | 255.255.255.0 | Fa0/2                  |
| PC3          | Trusted host         | 192.168.1.3    | 255.255.255.0 | Fa0/3                  |
| Server       | Ping target          | 192.168.1.100  | 255.255.255.0 | Fa0/24                 |
| Rogue laptop | Unauthorized device  | 192.168.1.66   | 255.255.255.0 | Swapped in for testing |


## What I did (Overview)

- Configured port security on three access ports of a Catalyst 2960 switch.
- Used `sticky MAC learning` so the switch automatically remembers the first device it sees on each port.
- Limited each port to one MAC address.
- Assigned a different violation mode to each port so the behavior of all three can be compared.
- Simulated an intrusion by swapping a PC for a rogue laptop and observing the result.
- Shut down all unused ports as a basic hardening step.

## Configs

### ON SW1:

```
interface range fa0/1 - 3
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky

interface fa0/1
 switchport port-security violation shutdown
interface fa0/2
 switchport port-security violation restrict
interface fa0/3
 switchport port-security violation protect

interface fa0/24
 switchport mode access

interface range fa0/4 - 23
 shutdown
```

Administratively disables unused ports (Fa0/4–23) is standard hardening, so nobody can plug into an unprotected port.

## Testing

### ON SW1:

![alt text](screenshots/SW1_port_security.png)

![alt text](screenshots/SW1_port_sec_interface.png)

Each secured port show one secure address and zero violations.

## Simulate the intrusion

### Rouge laptop on fa0/1 (Shutdown violation mode)

![alt text](screenshots/fa1_swap.png)

Rogue Laptop tries to ping the server.

![alt text](screenshots/fa1_swap_ping.png)

Port goes err-disabled and the link light turns red. Ping fails.

on SW1:

![alt text](screenshots/SW1_fa1_swap_output.png)

---

### Rouge laptop on fa0/2 (Restrict violation mode)

![alt text](screenshots/fa2_Swap.png)

Rogue Laptop tries to ping the server.

![alt text](screenshots/fa2_Swap_ping.png)

The rogue's traffic is dropped, the port stays up, and the violation counter increases

On SW1:

![alt text](screenshots/SW1_fa2_swap_output.png)

---

### Rouge laptop on fa0/3 (Protect violation mode)

![alt text](screenshots/fa3_swap.png)

Rogue Laptop tries to ping the server.

![alt text](screenshots/fa3_swap_ping.png)

The rogue's traffic is dropped, but the port stays up and the violation counter stays at 0. The switch stays silent, which is the key difference from restrict.

ON SW1:

![alt text](screenshots/SW1_fa3_swap_output.png)

## How it works

- When a PC pings the server, its frame reaches the switch with the PC's MAC address. Because `sticky learning` is on, the switch records that MAC against the port and stores it in the running configuration.

- With `maximum 1`, the port will only ever allow one secure MAC address. Once the PC's MAC is learned, the port is effectively locked to that device.

- If the PC is unplugged and the rogue laptop is connected, its frames arrive with a different source MAC. The switch detects a violation and reacts according to the violation mode set on that port.

## What i learned

- Port security limits access at Layer 2, before any IP-level protection comes into play.
- Sticky MAC learning reduces administrative work compared with entering MAC addresses manually.
- Unused ports should always be shut down.
- Port security is one layer of defense. It can be bypassed by MAC spoofing, so it works best alongside other controls such as 802.1X, DHCP snooping and Dynamic ARP Inspection.