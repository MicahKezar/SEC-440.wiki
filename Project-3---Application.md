# To Do

✓ Set up u1, u2, u3 with network and basic configuration

Configure them as database servers (MariaDB)

Configure Redundancy (Galera)

on u1, run "mariadb_secure_install" to secure your database and set a root password. It should sync across u2 and u3. Test by accessing mysql (`mysql -u root -p`) with your new password on each server.

Configure a web application on Web01 and Web02 that utilizes the synchronized u1, u2, and u3 databases.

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


