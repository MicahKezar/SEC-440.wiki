# Project 1 Setup

## Checklist
✓ Network configured for vyos01 and vyos02 
✓ New Users created for vyos01 and vyos02

✓ Network configured for xubuntu wan and lan
✓ New Users created for xubuntu wan and lan

VRRP will eventually be the gateway (10.0.5.1), but in the meantime, set up NAT on both firewalls to allow the 5 network to pass through the 17 network. Inbound, outbound, masquerade, etc. 

✓ Set Up VRRP on vyos01 and vyos02 and configure all boxes to use the VRRP IP as the gateway.

Configured Port forwarding for 80, set it up for 22.


## vyos01 and vyos02
* Created new user and changed hostnames
* Configured WAN and LAN IP's for both firewalls and assigned the default gateway [10.0.17.2]

# vyos01
## Basic Network Configuration
![image](https://github.com/MicahKezar/SEC-440/assets/71364527/6b240424-00e2-4d0a-901f-0054854f3e9d)

## NAT Configuration
![image](https://github.com/MicahKezar/SEC-440/assets/71364527/93bb2405-0197-47e9-ac1f-8bb154ef15fe)
![image](https://github.com/MicahKezar/SEC-440/assets/71364527/765212c0-36a5-4bf6-aec3-aaaf8446c094)
![image](https://github.com/MicahKezar/SEC-440/assets/71364527/0d0d60a9-c023-437a-ba07-6a37a47e2b53)


## VRRP Configuration
![image](https://github.com/MicahKezar/SEC-440/assets/71364527/e2c3b13c-f2fe-4404-8c28-8f02d7f1b80c)
![image](https://github.com/MicahKezar/SEC-440/assets/71364527/6c6c3c9a-f691-403b-955c-120461d637d2)

# vyos02
## Basic Network Configuration
![image](https://github.com/MicahKezar/SEC-440/assets/71364527/9eaeb2e1-f525-4850-9a8c-2bf737605a76)

## NAT Configuration
![image](https://github.com/MicahKezar/SEC-440/assets/71364527/887d4b07-58e4-487a-9052-e2d47647d71b)
![image](https://github.com/MicahKezar/SEC-440/assets/71364527/b0f5a665-95bf-4072-b077-4f5f13feccec)
![image](https://github.com/MicahKezar/SEC-440/assets/71364527/9d2af293-1fbb-4737-aceb-141270c86749)

## VRRP Configuration
![image](https://github.com/MicahKezar/SEC-440/assets/71364527/3eb597bd-bb79-41d3-8aba-66fc3728d30f)
![image](https://github.com/MicahKezar/SEC-440/assets/71364527/02786f2b-b4b6-4224-a940-8deb6c304904)

# Testing

## Test 1: From WAN, using arp, determine the real firewall host behind your virtual IP

![image](https://github.com/MicahKezar/SEC-440/assets/71364527/62323cda-a1d4-4915-a2b1-be2434c42e1f)

## Test 2: From xubuntu-lan, determine active firewall using tracepath 10.0.17.2

![image](https://github.com/MicahKezar/SEC-440/assets/71364527/86dcbdc5-b9bf-469e-a0ae-a050a73f30aa)

## Test 3: Kill the active firewall, and test HTTP / SSH (with MFA)
![image](https://github.com/MicahKezar/SEC-440/assets/71364527/5ac33ca7-1732-471a-9222-a7b0ce3ade27)
![image](https://github.com/MicahKezar/SEC-440/assets/71364527/a62de55c-9e83-40eb-a287-1fd01a4f2fbf)

## Test 4: Xubuntu-lan should still be able to route to the internet
![image](https://github.com/MicahKezar/SEC-440/assets/71364527/c7e7eb77-d95b-439b-8845-617cbf41a44e)


## Test 5: Tracepath/traceroute from xubuntu-lan should show the first hop as the redundant firewall.
![image](https://github.com/MicahKezar/SEC-440/assets/71364527/2a3d98b6-2320-4c03-a342-8cc603aa2e31)


# Troubleshooting

About halfway through my steps, my webserver stopped wanting to communicate over WAN, and could only be accessed from LAN. My SSH on the other hand would either work, or it wouldn't. It was very random and very spacey. I spent several hours trying to figure out what went wrong, and even had Cole help me. We could figure out anything. Eventually, Cole said, "Check your ARP Tables real quick." I checked, and instantly saw something wrong. 

![image](https://github.com/MicahKezar/SEC-440/assets/71364527/10fe769e-20d6-4a0c-8342-9c951a92f9ee)

Longo's VyOS was showing up in my table. As soon as we figured this out, Longo joined our call by pure coincidence and we spent several hours trying to figure out what was happening. By now, Paul and Jmay joined, and we were all just stumped. Paul had the brilliant idea of having Longo check his VRRP configurations. Turns out he was using Oliver's VRRP ID. Lastly, Paul wanted him to check his network adapters in vSphere.

Lo and behold:

![image](https://github.com/MicahKezar/SEC-440/assets/71364527/99b1e9e3-4fa6-4322-bed2-f201b4eb6a2a)

None of his adapters were configured properly, causing a mass IP conflict with all of us. 

Finally, I was able to get back into my webserver!!!

![image](https://github.com/MicahKezar/SEC-440/assets/71364527/9b4b4e4b-ab2c-4055-a438-18eeda2b4fd7)

During the troubleshooting process, I really wanted to find a workaround to block Longo's firewalls from ARP poisoning me. So I built some nifty firewall rules.

![image](https://github.com/MicahKezar/SEC-440/assets/71364527/54d170a1-359d-49df-a8bb-4795759f40c1)

While I didn't get to test them in the moment, I'm hoping they will prove useful in future sabotages. 
 
