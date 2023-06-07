# Recovering data
## Restoring the database
We logged on to the database VM and looked for a SQL dump file  that was before VM breakdown <br>
we decided to go with ```05-06-2023-04-00-01-db-dump.sql``` file <br>
we then ran the command to retore the database to the 05/06/2023: <br>
```console 
mysql -u group-f -p < 05-06-2023-04-00-01-db-dump.sql
```
## Confirming on Owncloud
After restoring the database on owncloud we confirmed that it worked. We logged in to jdoe's account on owncloud.
we confirmed that the data had returned: <br>
![](https://cdn.discordapp.com/attachments/772573749512765510/1116119931143078059/image.png)

