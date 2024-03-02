# Homeassistant Sqlite3 to mariaDB merger

Welcome to the ha2mariadb wiki!

# 💡💡This need to wipe all data in mariaDB to work💡💡

So if you have run on mariaDB for some time and want to merge some old sqlight3 DB and at the same time keep the data you have in mariadb, **this wont work**.

# First:

Install mariaDB in homeassistant, use homeassistant as username and databasename and remember to open port 3306.

![Skærmbillede fra 2024-03-02 20-27-13_2](https://github.com/JacobsenKim/ha2mariadb/assets/157890151/89f1b920-ce62-4abc-ba77-6ec78e09c782)

Install phpmyadmin.

Start mariaDB and phpmyadmin

In configuration.yaml add (remember to swap out DB_PASSWORD_HERE with youre password)

```
recorder:
    purge_keep_days: 10 # default is 10
    db_url: mysql://homeassistant:DB_PASSWORD_HERE@core-mariadb/homeassistant?charset=utf8mb4
```

 Restart Homeassistant and let it run for 5-10 min. then add `#` infront of the code in configuration.yaml like below

```
recorder:
    purge_keep_days: 10 # default is 10
#    db_url: mysql://homeassistant:DB_PASSWORD_HERE@core-mariadb/homeassistant?charset=utf8mb4
```

Save and then restart Homeassistant.

💡 Now the DB is created in mariaDB and Homeassistant dont write to it, now we can wipe the data from DB and import our sqlite3 DB to Maria.


![Skærmbillede fra 2024-03-02 20-35-07](https://github.com/JacobsenKim/ha2mariadb/assets/157890151/7d841302-d1e4-4c61-91e4-5c366114078e)


One can now move to linux, i used

# [Ubuntu](https://github.com/JacobsenKim/ha2mariadb/wiki/From-Ubuntu):

💡 mariadb-client cant download to Ubuntu Live-DVD so one cant use Live-DVD.

# Windows and mac:

💡 If one know how to do the last part on Windows and/or mac, fell free to drop a guide in the [Discussions](https://github.com/JacobsenKim/ha2mariadb/discussions/categories/ideas), and i will update the Wiki