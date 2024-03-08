# So the script can run
```
chmod +x sql_backup_remote.sh
```
Now open the file with a text editor and make sure the settings is right.

# Create the ~/.backup directory if it doesn't exist
```
mkdir -p ~/.backup
```

# Copy the script file to the ~/.backup directory
```
cp sql_backup_remote.sh ~/.backup/sql_backup_remote.sh
```

# You can schedule the script to run daily at 02:00 using cron:
```
crontab -e
```

Insert at the bottom af the file, and save with ctrl+s then ctrl+x to exit.
```
0 2 * * * $HOME/.backup/sql_backup_remote.sh
```

![Skærmbillede fra 2024-03-08 00-35-36](https://github.com/JacobsenKim/ha2mariadb/assets/157890151/d07d5ead-fbc0-4e16-84b3-308faff1e352)


# Run the script like this to test:
```
./sql_backup_remote.sh
```
![Skærmbillede fra 2024-03-08 00-43-13](https://github.com/JacobsenKim/ha2mariadb/assets/157890151/1aebb2ab-cd79-4359-8f20-4d217d25adb5)


Now every day at 02:00 it will make backup of your homeassistant mariaDB, want more backups just add more jobs to crontab.

Use the `sql_import_remote.sh` to import the backup back to the server, i used homeassistant2 DB on mariaDB to test my backups on.

Just remember to set the DB name in the `sql_import_remote.sh` so you dont over write your live homeassistant DB.


# A nother way to make an backup is local, in homeassistant install `Advanced SSH & Web Terminal`

Make `sql` folder in your `config` folder.

Then from terminal run `this code` to backup homeassistant DB to the sql folder.
```
mysqldump homeassistant > /homeassistant/sql/"$(date +'%Y-%m-%d_%H-%M-%S')-homeassistant.sql"

```
![Skærmbillede 2024-03-08 210107](https://github.com/JacobsenKim/ha2mariadb/assets/157890151/f30c01b1-1429-498b-81f9-7252dd6b1d6d)

If it works now we can setup a cronjob, type
```
crontab -e
```
Press `i` to enter insert mode.

Paste your command.
```
0 2 * * * /bin/bash -c 'mysqldump homeassistant > /homeassistant/sql/$(date +"\%Y-\%m-\%d_\%H-\%M-\%S")-homeassistant.sql'
```
Press `Esc` to exit insert mode.

Type `:wq` and press `Enter` to save and exit.

This will save your cron job in crontab and exit VI.

Now look for new files in the sql folder after the time you set (in example its 02:00)




[10 other Ways to Automatically & Manually Backup MySQL Database](https://www.jotform.com/blog/how-to-backup-mysql-database/)