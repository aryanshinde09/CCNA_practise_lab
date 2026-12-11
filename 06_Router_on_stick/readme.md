## Router on a stick
Added a Router for Inter VLAN communication.


## Layout
![alt text](screenshots/layout.png)


## What i did (Overview)
- Configured R1 to have sub-interfaces on G0/0
    - G0/0.10 For VLAN 10
    - G0/0.20 For VLAN 20
    - G0/0.30 For VLAN 30

- PC settings

|    PCs   |      IP      |      Mask     | Default Gateway |
|:--------:|:------------:|:-------------:|:---------------:|
| PC1, PC2 | 192.168.10.x | 255.255.255.0 | 192.168.10.1    |
| PC3, PC4 | 192.168.20.x | 255.255.255.0 | 192.168.20.1    |
| PC6, PC7 | 192.168.30.x | 255.255.255.0 | 192.168.30.1    |



## Configuration
Continuation from previous lab

### on SW1

```
enable
conf t

! Trunk to the router
interface fa0/7
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
```
### on R1

```
enable
configure terminal

interface gig0/0
 no shutdown
exit

interface gig0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0

interface gig0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0

interface gig0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
end
```

## Results

End host from one VLANs are able to communicate with other VLANs 

When PC1 pings PC4, the packet goes PC1 → switch → up the trunk to R1 → routed → back down the same trunk → switch → PC4.

![alt text](screenshots/ping.png)

The broadcast does not cross to other VLANS and the router helps to transfer the packet to intended subnet

