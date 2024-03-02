# Homeassistant Sqlite3 to mariaDB merger

Welcome to the ha2mariadb wiki!

# This need to wipe the mariaDB to work, so if you have run on mariaDB for some time and want to merge some old sqlight DB this wont work.

Install mariaDB in homeassistant, use homeassistant as username and database name and remember to open port 3306.

Install phpmyadmin.

Start mariaDB and phpmyadmin and let it run for 10-15 min. then # infront of the code in configuration.yaml and restart Homeassistant.

Now the DB is created in mariaDB and Homeassistant dont write to it, one can now move to linus PC with Ubuntu.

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