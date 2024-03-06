💡 Homeassistant have change the column place over time, so to make sure we have the right column order that fits our data, we need to print out the table data from our homeassistant DB


Install https://sqlitebrowser.org/ and load youre homeassistant_db2 file

Click on `Tables` and click on `Print` right abow and print to pdf

You can now close sqlitebrowser we dont need it anymore.

![Skærmbillede fra 2024-03-06 20-32-17](https://github.com/JacobsenKim/ha2mariadb/assets/157890151/d8c59e9d-7897-49bf-a615-a2d79894d18c)

Now open `a0_homeassistant_costum_tables.sql` located in the `~/ha2mariadb` folder. (The tables in the file is the one matching my DB)

Check that all tables have the same order as your pdf, else the data will end in a wrong row.

When all is ok save and move it to output folder, this file will then import at first and create the tables that match the data set.

💡 Importent to delete the `a0_grep_empty_all_data.sql` file from the output folder, it`s only for those with an new DB tables, the file is copy over when run the grep script to clean and split the dump file, and can also be found in the ha2maria folder.

# 💡 Make sure you start with an complete empty DB in mariaDB else this wont work.

When finish importing the tables and data files, then we need to copy `z9_grep_mysql_importme_last.sql` to the output folder and edit the `12 numbers` to match the one shown when press `Y` after import is finish.

Save the file and make the last import.

This time we press n to show numbers, and the merge from sqlite3 to mariaDB is now complete.

