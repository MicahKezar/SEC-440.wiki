# Week 1 Notes

Previous courses focused a lot on Confidentiality (encryption in transit / TLS, etc.) and Integrity (hashing) of the CIA triad, but we have not spent a lot of time on Availability. So the next few weeks will focus on the 'Availability' aspect of the Triad. 

## Threats to Availability
### Why is availability important? 
Confidentiality and Integrity means nothing if you can't even access the service. 

### What are the threats to availability? 
DDoS attacks, Ransomware, poorly set up networks, performance issues, natural disasters, power outages, etc. 

### What are the barriers to good availability controls / redundancy?
Money! Redundancy is expensive.

When technology works, people get complacent. Digital Complacency is when organizations get too comfortable with their systems being reliable. So if and when something stops working, it becomes a panic. A good form of redundancy could even be reverting back to Analogue. 

## Risk Analysis
## Why not move everything to the cloud?

### Pros:
If using a large cloud provider with locations all over the world, you now have the ability to obtain your data.
Clouds can scale. Cloudflare has massive connections to the internet, so a sustained flow of 1's and 0's will just be absorbed by the cloud provider. 

### Cons:
What happens if the cloud goes down?

# Project 1: Network Redundancy

## Redundant VyOS Routers
* The 2 routers can "share" the same IPs so that if one fails, no reconfiguration or convergence is required. 
* VRRP (Virtual Router Redundancy Protocol) will be used to make that happen
* Port Forwarding will also help meet the redundancy requirements 
* Just for fun: Set up 2fa for SSH on the web server
* Covering VRRP

# Week 1 Work
## **BE VERY CAREFUL ON THE 10.0.17.x NETWORK**
This is the WAN, our simulated internet. Play nice.

## LAN Network
This will be the 10.0.5.x network. Used for our local devices. 

## To Do
* Get vyos1 and vyos2 configured, get xubuntu wan and lan and web01 routed through vyos and to the internet. 
* Grab and commit copies of your vyos configurations as you go
* Build out the structure of your tech journal
* get port forwarding and 2fa installed on web01






