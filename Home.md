# Homeassistant Sqlite3 to mariaDB merger

Welcome to the ha2mariadb wiki!

# 💡💡This need to wipe all data in mariaDB to work💡💡

So if you have run on mariaDB for some time and want to merge some old sqlight3 DB and at the same time keep the data you have in mariadb, **this wont work**.

# First:

Install mariaDB in homeassistant, use homeassistant as username and databasename and remember to open port 3306.

![Skærmbillede fra 2024-03-02 20-27-13_2](https://github.com/JacobsenKim/ha2mariadb/assets/157890151/89f1b920-ce62-4abc-ba77-6ec78e09c782)

Install phpmyadmin.

Start mariaDB and phpmyadmin

# 💡 Make sure you start with an complete empty DB in mariaDB else this wont work.

Go to phpmyadmin and make sure there is no data in the homeassistant DB

![Skærmbillede fra 2024-03-06 22-57-36](https://github.com/JacobsenKim/ha2mariadb/assets/157890151/91881e00-6448-4745-b642-37259fe545af)


One can now move to linux, i used

# [Ubuntu](https://github.com/JacobsenKim/ha2mariadb/wiki/From-Ubuntu):

💡 mariadb-client cant download to Ubuntu Live-DVD so one cant use Live-DVD.

# Windows and mac:

💡 If one know how to do the last part on Windows and/or mac, fell free to drop a guide in the [Discussions](https://github.com/JacobsenKim/ha2mariadb/discussions/categories/ideas), and i will update the Wiki