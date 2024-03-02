# From Ubuntu.


# Get the latest script, open terminal and type or copy in.
```
sudo apt update -y
```
```
wget https://github.com/JacobsenKim/ha2mariadb/archive/refs/heads/main.zip
```
```
unzip main.zip
```
```
rm main.zip
```
```
mv ./ha2mariadb-main/ha2mariadb ./ha2mariadb
```
```
cd ./ha2mariadb
```
# Or this command will execute each command one after the other, only if the previous command succeeds.

```
wget https://github.com/JacobsenKim/ha2mariadb/archive/refs/heads/main.zip && unzip main.zip && rm main.zip && mv ./ha2mariadb-main/ha2mariadb ./ha2mariadb && cd ./ha2mariadb

```

- Make backup of homeassistant and save the file to `~/ha2mariadb/` folder 

- Unpack `home-assistant_v2.db` file to this `~/ha2mariadb/` folder, then from the same folder:

# If one dont have `sqlite3` then one need to install it
```
sudo apt install sqlite3 -y
```
# First do a dump of the `home-assistant_v2.db` to `sqlite3_dbfile_.dump.sql` so one can work with sql.

```
sqlite3 home-assistant_v2.db .dump > sqlite3_dbfile_.dump.sql
```
# Clean and split big files.
```
chmod +x grep_sql_data.sh
```
```
./grep_sql_data.sh sqlite3_dbfile_.dump.sql
```

# If one dont have `mariadb-client` then one need to install it

```
sudo apt install mariadb-client -y
```

# Import remote to homeassistant

 Now import the files to our homeassistant mariaDB (DB name: homeassistant user: homeassistant)
```
chmod +x sql_import_remote.sh
```
```
./sql_import_remote.sh your_db_IP
```
 It will promt for PASSWORD to the mariaDB (DB name: `homeassistant` user: `homeassistant`)

First time one press `Y` to see the numbers, next time one press `n`

Follow the description to finish the import.

Last remove the `#` in configuration.yaml

```
recorder:
    purge_keep_days: 10 # default is 10
    db_url: mysql://homeassistant:DB_PASSWORD_HERE@core-mariadb/homeassistant?charset=utf8mb4
```

Restart homeassistant, and one is now merge to mariaDB, check youre energy stats and history.

# Remember to make backup from phpmyadmin or with some script to make sure you always have a fresh backup of mariaDB.