# So the script can run
```
chmod +x sql_backup_remote.sh
```

# Create the ~/.backup directory if it doesn't exist
```
mkdir -p ~/.backup
```

# Copy the script file to the ~/.backup directory
```
cp sql_backup_remote.sh ~/.backup/sql_backup_remote.sh
```

# You can schedule the script to run daily at 02:00 using cron. Add the following line to your crontab:
```
crontab -e
```
```
0 2 * * * $HOME/.backup/sql_backup_remote.sh
```

# Run the script like this to test:
```
./sql_backup_remote.sh
```

Now every day at 02:00 it will make backup of your homeassistant mariaDB, want more backups just add more jobs to crontab.

Use the `sql_import_remote.sh` to import the backup back to the server, i used homeassistant2 DB on mariaDB to test my backups on.
Just remember to set the DB name in the `sql_import_remote.sh` so you dont over write your live homeassistant DB.