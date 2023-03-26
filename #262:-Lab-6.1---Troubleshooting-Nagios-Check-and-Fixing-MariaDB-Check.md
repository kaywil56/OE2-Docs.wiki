## Check MariaDB service
- Our nagios check still fails for the check command : ```check_sql```

## Review configuration file
- Find the hostgroup to which the check applies;  
The check applies to the my-db-server
- See what the check command is:  
The check command is ```check_command check_mysql```

![](https://cdn.discordapp.com/attachments/772573749512765510/1089627450641764412/image.png)

## Test the check command manually
- we ran the command ```sudo ./check_mysql -H database```  
we get the same output as the nagios web interface  

![](https://cdn.discordapp.com/attachments/772573749512765510/1089628826297958461/image.png)
![](https://cdn.discordapp.com/attachments/772573749512765510/1089628745771516004/image.png)

## Investigate MariaDB 
- Create user and grant select rights in mariaDB

![](https://cdn.discordapp.com/attachments/772573749512765510/1089637154977763368/image.png)

- check command to see if host can connect with username and password
  
![](https://cdn.discordapp.com/attachments/772573749512765510/1089655370055684276/image.png)


## Modify your check command 

![](https://cdn.discordapp.com/attachments/772573749512765510/1089667052400283668/image.png)

- check to see if mariaDB service is working on the nagios web app

![](https://cdn.discordapp.com/attachments/772573749512765510/1089666829674369145/image.png)
