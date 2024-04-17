# Homeassistant Sqlite3 to mariaDB merger

Welcome to the ha2mariadb wiki!

Update to work with the new schema version 43 - 2024-04-17


# 💡💡This need to wipe all data in mariaDB to work💡💡

So if you have run on mariaDB for some time and want to merge some old sqlight3 DB and at the same time keep the data you have in mariadb, **this wont work**.

# First:

Install mariaDB in homeassistant, use `homeassistant` as `username` and `databasename` and remember to open port `3306`.

![Skærmbillede fra 2024-03-02 20-27-13_2](https://github.com/JacobsenKim/ha2mariadb/assets/157890151/89f1b920-ce62-4abc-ba77-6ec78e09c782)

Start mariaDB

Install phpmyadmin and start phpmyadmin.

# 💡 Make sure you start with an complete empty DB in mariaDB else this wont work.

Go to phpmyadmin and make sure there is no data in the homeassistant DB

![Skærmbillede fra 2024-03-07 00-41-04](https://github.com/JacobsenKim/ha2mariadb/assets/157890151/08ea4d9b-5d9d-4f33-a097-22904be35706)

We can now move to linux, i used

# [Ubuntu](https://github.com/JacobsenKim/ha2mariadb/wiki/From-Ubuntu):

💡 mariadb-client cant download to Ubuntu Live-DVD so one cant use Live-DVD.

# Windows and mac:

💡 If you know how to do the last part on Windows and/or mac, fell free to drop a guide in the [Discussions](https://github.com/JacobsenKim/ha2mariadb/discussions/categories/ideas), and i will update the Wiki