## To Do
* Configure OPT VRRP Network on VyOS01 & VyOS02
* Configure Web02 to have a basic Apache web server.
* Set up HaProxy01 to point to Web01 and Web02
* Set up Haproxy02 to point to Web01 and Web02
* Set up VRRP between both Haproxies.

## Configuring the OPT VRRP Network
This was very easy, especially when this is our third time configuring VRRP Networks. It's basically the same thing as configuring the LAN network.

![image](https://github.com/MicahKezar/SEC-440/assets/71364527/bf826380-8c35-4187-9dfc-bf9c3a564790)
![image](https://github.com/MicahKezar/SEC-440/assets/71364527/c99f5aa8-b9f7-4bb3-91b9-fc726131b1bb)

## Setting up HAProxy01 & HAProxy02
This was slightly more difficult. To point to our webservers, we have to download HAProxy for our Ubuntu VM's. 

```sudo apt-get install haproxy```

Once this is done, we need to create edit the config at `/etc/haproxy/haproxy.conf`. Inside the config, we need to include these very important lines. 

![image](https://github.com/MicahKezar/SEC-440/assets/71364527/24c960e6-8148-41e8-b0ab-6cd17289eb6e)

## Set up VRRP Between HAProxy01 & HAProxy02
Now that we have both HAProxies pointing to our Web01 and Web02 servers, we can now set up VRRP between the two Proxies for even more redundancy.

To do this, we need to download Keepalived. 

```sudo apt-get install keepalived```

Once haproxy is done installing, start the service with systemctl.

We need to create a file in the /etc/keepalived/ directory called keepalived.conf. This is where we can define our VRRP instance.

### HAProxy01
![image](https://github.com/MicahKezar/SEC-440/assets/71364527/eb444226-2cef-4ce8-8f24-fcb5595951f7)

### HAProxy02
![image](https://github.com/MicahKezar/SEC-440/assets/71364527/a561efc4-a858-4dfd-8cab-2aad8522088d)

## Firewall Configurations
We need to allow the 10.0.6.0 network to pass through the firewall properly. To do so, we have to make a few changes. 

The first thing we need to do is change our NAT rule that points to the webserver. We need to point it to the load balancer instead.
![image](https://github.com/MicahKezar/SEC-440/assets/71364527/f06e8666-b6d5-4366-ba05-e9d289b913c7)


Next, I created a source rule for the 6.0 network to allow the traffic to be masquerated.
![image](https://github.com/MicahKezar/SEC-440/assets/71364527/6869e268-5378-4b52-8a40-0cec0b24f6ca)

These were all of the changes that needed to be made. Everything works perfectly!
