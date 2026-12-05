## Basic Network

Added a Switch (Cisco Catalyst 2960) And 4 PC End Devices

## Layout
![alt text](screenshots/image.png)


## What I did

- Placed a 2960 switch and 4 PCs and connected them with copper straight-through cables.
- Assigned static IPs in 192.168.0.0/24.
- Tested connectivity with ping between all PCs.

## Results

![alt text](screenshots/result.png)


## What went wrong / what I learned

- I learned that changing hostname in switches requires to be in global configuration mode.

``` 
Switch# configure terminal
Switch(config)# hostname SW1 
```

