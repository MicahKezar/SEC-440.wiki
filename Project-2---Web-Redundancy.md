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
This was slightly more difficult. To point to our webservers, we have to download HAProxy for our Ubuntu VM's. Once this is done, we need to create a new config within `/etc/haproxy/` called `haproxy.conf`. Inside the config, we need to include these very important lines. 

![image](https://github.com/MicahKezar/SEC-440/assets/71364527/24c960e6-8148-41e8-b0ab-6cd17289eb6e)
