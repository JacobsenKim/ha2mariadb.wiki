# Homeassistant Sqlite3 to mariaDB merger

Welcome to the ha2mariadb wiki!

# This need to wipe the mariaDB to work, so if you have run on mariaDB for some time and want to merge some old sqlight DB this wont work.

Install mariaDB in homeassistant, use homeassistant as username and databasename and remember to open port 3306.

Install phpmyadmin.

Start mariaDB and phpmyadmin

In configuration.yaml add (remember to swap out DB_PASSWORD_HERE with youre password)

```
recorder:
    purge_keep_days: 10 # default is 10
    db_url: mysql://homeassistant:DB_PASSWORD_HERE@core-mariadb/homeassistant?charset=utf8mb4
```

 Restart Homeassistant and let it run for 10-15 min. then # infront of the code in configuration.yaml like below

```
recorder:
    purge_keep_days: 10 # default is 10
#    db_url: mysql://homeassistant:DB_PASSWORD_HERE@core-mariadb/homeassistant?charset=utf8mb4
```

Then restart Homeassistant.

Now the DB is created in mariaDB and Homeassistant dont write to it, one can now move to linus, i used

# [PC with Ubuntu](https://github.com/JacobsenKim/ha2mariadb/wiki/PC-with-Ubuntu).

# If you know how to do on Windows and mac, fell free to drop a guide in the [Discussions](https://github.com/JacobsenKim/ha2mariadb/discussions/categories/ideas), and i will update the Wiki