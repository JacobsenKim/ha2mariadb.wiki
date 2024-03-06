# From Ubuntu.


# 💡 If one dont have `sqlite3` then one need to install it

Open terminal and type or copy in. - To open terminal press `(Ctrl + Alt + T)` on keyboard.

```
sudo apt update -y
```

```
sudo apt install sqlite3 -y
```
# 💡 If one dont have `mariadb-client` then one need to install it
```
sudo apt install mariadb-client -y
```

# 💡 Get the latest script:

```
wget https://github.com/JacobsenKim/ha2mariadb/archive/refs/heads/main.zip && unzip main.zip && rm main.zip && mv ./ha2mariadb-main/ha2mariadb ./ha2mariadb && cd ./ha2mariadb
```
- Make backup of homeassistant and save the file to `~/ha2mariadb/` folder 

- Unpack `home-assistant_v2.db` file to this `~/ha2mariadb/` folder, then from the same folder:

# Now do a dump of the `home-assistant_v2.db` to `sqlite3_dbfile_.dump.sql` so one can work with sql.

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
This will create an `output` folder with all files, the split folder is the big files over 50000 lines split in to small files if neded.

💡 Homeassistant have change the table column order over time, so to make sure we have the right column order that fits our data, we need to print out the table data from our homeassistant DB

Install https://sqlitebrowser.org/ and load youre homeassistant_db2 file

Click on `Tables` and click on `Print` right abow and print to pdf

You can now close sqlitebrowser we dont need it anymore.

![Skærmbillede fra 2024-03-06 20-32-17](https://github.com/JacobsenKim/ha2mariadb/assets/157890151/83c4b96d-1b53-4c1b-b811-5e02c55b8af5)


Copy the `a0_homeassistant_costum_tables.sql` to the output folder and open with text editor, and check it match youre pdf file.

This file match my tables from my homeassistant that i startet 2022-12-01, so you may have to edit it to match your DB.

Make sure the tables column order match the one from youre sqlit3 DB

Make sure the file is in the output folder before you import, this file will create the Tables for the data.

# Import remote to homeassistant

💡 This will `import` all .sql files in the `output` folder and move successful imported files to `successful` folder.

Now import the files to our homeassistant mariaDB (DB name: homeassistant user: homeassistant)
```
chmod +x sql_import_remote.sh
```
```
./sql_import_remote.sh your_db_IP
```
It will promt for PASSWORD to the mariaDB (DB name: `homeassistant` user: `homeassistant`)

First time one press `Y` to see the numbers, next time one press `n`

When finish importing the tables and data files, then we need to copy `z9_grep_mysql_importme_last.sql` to the output folder and edit the `12 numbers` to match the one shown when press `Y` after import is finish.

`Save the file` and make the last import.

This time we press `n` to show numbers, and the merge from sqlite3 to mariaDB is now complete.


Last remove the `#` in configuration.yaml and save.

```
recorder:
    purge_keep_days: 10 # default is 10
    db_url: mysql://homeassistant:DB_PASSWORD_HERE@core-mariadb/homeassistant?charset=utf8mb4
```

Restart homeassistant, and one is now merge to mariaDB, check youre energy stats and history.

# 💡 Remember to make backup from phpmyadmin or with some script, to make sure always have a fresh backup of mariaDB.