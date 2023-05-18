# VM Restoration Plan
## Restoring MariaDB
Time: 1hr
### Get the db backup script to the VM
```rsync -a group-f@20.5.105.23:/home/group-f/backups/database /home/group-f```

### Next we pull the mariadb module from the puppet master
```sudo ./puppet agent --server=mgmt-f.foo.org.nz --no-daemonize --verbose --onetime```

### Restore the db
```mysql -u [user] -p < [filename].sql```


