# PC with Ubuntu.

- Make backup of homeassistant and save the file to ~/ha2mariadb folder 

- Unpack home-assistant_v2.db file to this ~/ha2mariadb/ then from the same folder:

# If one dont have "sqlite3" then one need to install it
```
$ sudo apt install sqlite3 -y
```
# First one need to do a dump of the sqlight3 db to sql so one can work with sql.

```
cd ~/ha2mariadb/
sqlite3 home-assistant_v2.db .dump > sqlite3_dbfile_.dump.sql
```
# Clean and split big files.
```
 $ chmod +x grep_sql_data.sh
```
```
 $ ./grep_sql_data.sh sqlite3_dbfile_.dump.sql
```
# Import remote to homeassistant

 Now import the files to our homeassistant mariaDB (DB name: homeassistant user: homeassistant)
```
 $ chmod +x sql_import_remote.sh
```
```
 $ ./sql_import_remote.sh your_db_IP
```
 It will promt for PASSWORD to the mariaDB (DB name: homeassistant user: homeassistant)

First time one press Y to see the numbers, next time one press n

Follow the description to finish the import.

Last remove the # in configuration.yaml

```
recorder:
    purge_keep_days: 10 # default is 10
    db_url: mysql://homeassistant:DB_PASSWORD_HERE@core-mariadb/homeassistant?charset=utf8mb4
```

Restart homeassistant, and one is now merge to mariaDB, check youre energy stats and history.

# Remember to make backup from phpmyadmin or with some script to make sure you always have a fresh backup of mariaDB.