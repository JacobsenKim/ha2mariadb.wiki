# Some of the steps take some time on larger data sets, so be patient when importing.

# 💡 If you dont have `sqlite3` then you need to install it

Open terminal and type or copy in. - To open terminal press `(Ctrl + Alt + T)` on keyboard.

```
sudo apt update -y
```

```
sudo apt install sqlite3 -y
```
# 💡 If you dont have `mariadb-client` then you need to install it
```
sudo apt install mariadb-client -y
```

# 💡 Get the latest script:

```
wget https://github.com/JacobsenKim/ha2mariadb/archive/refs/heads/main.zip && unzip main.zip && rm main.zip && mv ./ha2mariadb-main/ha2mariadb ./ha2mariadb && cd ./ha2mariadb
```
- Make backup of homeassistant and save the file to `~/ha2mariadb/` folder 

- Unpack `home-assistant_v2.db` file to this `~/ha2mariadb/` folder, then from the same folder:

# 💡 Now do a dump of the `home-assistant_v2.db` to `sqlite3_dbfile_.dump.sql` so one can work with sql.

```
sqlite3 home-assistant_v2.db .dump > sqlite3_dbfile_.dump.sql
```
And lets dump the Tables schema also to compare the column order is right in the import file `a0_homeassistant_custom_tables.sql`.
```
sqlite3 home-assistant_v2.db ".schema" > sqlite3_dbfile_tables_schema.sql
```

# 💡 Clean and split big files (only data in the files).
```
chmod +x grep_sql_data.sh
```
```
./grep_sql_data.sh sqlite3_dbfile_.dump.sql
```
This will create an `output` folder with all files, the split folder is the big files over 50000 lines split in to small files if neded.

The big files is still in the output folder and is the one that is imported.

💡 Homeassistant have change the table column order over time, so to make sure we have the right column order that fits our data, we need to use the table column order from our homeassistant DB

Open in text editor `sqlite3_dbfile_tables_schema.sql`

From the output folder open `a0_homeassistant_custom_tables.sql` with text editor, and check the column order match youre `sqlite3_dbfile_tables_schema.sql` files column order, if not edit the order so it match else the data will end in a wrong column.

This file match my tables from my homeassistant that i startet 2022-12-01, so you may have to edit it to match your DB.

Ill leve an example file from the "today" homeassistant tabel column order, you might check it out if it match youre tables_schema.

The file name is: `a0_homeassistant_schema_tables.sql`

💡 If you have an older homeassistant DB ill advice to use the `a0_homeassistant_custom_tables.sql` and edit the order to match.


💡 Make sure the tables column order match the one from youre sqlit3 DB `sqlite3_dbfile_tables_schema.sql`

💡 Make sure its the `a0_homeassistant_custom_tables.sql` file in the output folder you edit, this file will create the Tables for the data set.

💡 Dont have `sqlite3_dbfile_tables_schema.sql` in output folder it stays in `ha2mariadb` folder (we dont want to import that file)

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

When finish importing the tables and data files, then we need to copy `z9_grep_mysql_importme_last.sql` from `ha2mariadb` to the `output` folder and edit the `12 numbers` to match the one shown when press `Y` after import is finish.

`Save the file` and make the last import.

This time we press `n` to show numbers, and the merge from sqlite3 to mariaDB is now complete.


Last add to configuration.yaml and save.

Remember to use your password `DB_PASSWORD_HERE`

```
recorder:
    purge_keep_days: 36 # default is 10
    db_url: mysql://homeassistant:DB_PASSWORD_HERE@core-mariadb/homeassistant?charset=utf8mb4
```

Restart homeassistant, and you are now merge to mariaDB, check your energy stats and history.

# 💡 Remember to make backup from phpmyadmin or with script, to make sure always have a fresh backup of mariaDB.

💡 [Script: sql_backup_remote.sh](https://github.com/JacobsenKim/ha2mariadb/wiki/x-sql_backup_remote.sh) <--------

You can remove the port number from mariaDB settings to close the remote acces to mariaDB if you are not using it any more.

# Purge and repack the database of MariaDB

The last call-service will purge the entire database and issue a repack command.

Please note that this is a heavy command, which will rebuild the entire database, optimize or recreate the events and states tables.

Use this only if you have slowdown issues.

From `/developer-tools/service`

```
service: recorder.purge
data:
  keep_days: 36
  repack: true
```

This made my DB from 3100 MiB to 608 MiB.

Find more info about [Optimize Your Home Assistant Database](https://smarthomescene.com/guides/optimize-your-home-assistant-database/); <--------