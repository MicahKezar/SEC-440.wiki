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