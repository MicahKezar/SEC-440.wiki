# To Do

✓ Set up u1, u2, u3 with network and basic configuration

✓ Configure them as database servers (MariaDB)

✓ Configure Redundancy (Galera)

✓ on u1, run "mariadb-secure-installation" to secure your database and set a root password. It should sync across u2 and u3. Test by accessing mysql (`mysql -u root -p`) with your new password on each server.

✓ Configure a web application on Web01 and Web02 that utilizes the synchronized u1, u2, and u3 databases.

### Helpful Tips

MariaDB Galera Template:
 `/etc/mysql/mariadb.conf.d`

MariaDB Should Bind TCP 3306 to 0.0.0.0 instead of LocalHost. 

### Helpful Commands
`ss -tlpn` to show listening sockets (eg. 3306 on 0.0.0.0)

`nc -zv x.x.x.x xx` ti determine whether or not a host can connect to another host.

`/var/logs` for troubleshooting

## Install and Configure MariaDB for U1, U2, U3

To install MariaDB, we can run `sudo apt install mariadb-server`

Next, we can configure the /etc/mysql/mariadb.conf.d to change the galera config template. 

![image](https://github.com/MicahKezar/SEC-440/assets/71364527/46f5343a-50b2-4c8f-b02d-da72576195ae)

Make sure to do the configurations for the other two boxes.

Once you're done, your cluster size in MariaDB should show a value of 3.
![image](https://github.com/MicahKezar/SEC-440/assets/71364527/1a1a5b0d-4028-49f1-a7ed-565c687158dc)

## Add Datacenter to HaProxy
![image](https://github.com/MicahKezar/SEC-440/assets/71364527/f18d9fe7-1f17-4138-b5ec-d59c9bc9fdfb)

# Part 2: Tiered Web Application
Configure a web application on Web01 and Web02 that utilizes the synchronized databases on u1, u2, u3.  

## PHP & HTML
I configured a basic PHP web application that utilizes MySQL to Query the user-selected Pokemon, which then displays the selected Pokemon card. 

To do this, I began with my index.html on both webservers. 

![image](https://github.com/MicahKezar/SEC-440/assets/71364527/c1efcb9f-f39a-45cb-81c7-335afb611928)

Next, I utilized the "name" variable from the index.html to point to our pokemon.php page, which will handle the post request.

![image](https://github.com/MicahKezar/SEC-440/assets/71364527/cd5230db-f6de-48e6-8e3a-5416e8a7bd3b)

## MySQL Database
The MySQL Database contains a table called Pokemon. This Table has 3 columns: ID, IMAGE, and name. There are 3 rows for the defined Pokemon. The image column initially was supposed to contain an image file, however I would encounter encoding issues on the website. Instead, I hosted the images locally on both Web01 and Web02 (Poor practice, I know), and then used MySQL as a "Pointer" to tell the webserver where to grab the images from locally. 

This was the simplest way for me to go about image handling with MySQL without digging myself into a deeper hole. 

![image](https://github.com/MicahKezar/SEC-440/assets/71364527/a1b03493-9697-41a0-a4f8-cd2159db2d10)

## Results

The Finished Result is a fully functioning PHP Webserver that utilizes My SQL database. 

![image](https://github.com/MicahKezar/SEC-440/assets/71364527/90ea072e-7943-45e2-bb74-bee3131e24d9)

![image](https://github.com/MicahKezar/SEC-440/assets/71364527/38a469f2-f2c2-4f6a-89a1-22793aac776b)


 