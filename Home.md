# Homeassistant Sqlite3 to mariaDB merger

Welcome to the ha2mariadb wiki!

# This need to wipe the mariaDB to work, so if you have run on mariaDB for some time and want to merge some old sqlight DB this wont work.

Install mariaDB in homeassistant, use homeassistant as username and database name and remember to open port 3306.

Install phpmyadmin.

Start mariaDB and phpmyadmin and let it run for 10-15 min. then # infront of the code in configuration.yaml and restart Homeassistant.

Now the DB is created in mariaDB and Homeassistant dont write to it, one can now move to linus, i used [PC with Ubuntu](https://github.com/JacobsenKim/ha2mariadb/wiki/PC-with-Ubuntu).
