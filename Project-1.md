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
![image](https://github.com/MicahKezar/SEC-440/assets/71364527/a219089e-4c5a-4088-a351-bf02af729474)

## VRRP Configuration

# vyos02
## Basic Network Configuration
![image](https://github.com/MicahKezar/SEC-440/assets/71364527/9eaeb2e1-f525-4850-9a8c-2bf737605a76)

## NAT Configuration
![image](https://github.com/MicahKezar/SEC-440/assets/71364527/1affa6b5-1fec-4084-aadc-82c72f18bc2b)


## Testing

### Test 1: From WAN, using arp, determine the real firewall host behind your virtual IP

![image](https://github.com/MicahKezar/SEC-440/assets/71364527/62323cda-a1d4-4915-a2b1-be2434c42e1f)

## Test 2: From xubuntu-lan, determine active firewall using tracepath 10.0.17.2

![image](https://github.com/MicahKezar/SEC-440/assets/71364527/86dcbdc5-b9bf-469e-a0ae-a050a73f30aa)

## Test 3: 

