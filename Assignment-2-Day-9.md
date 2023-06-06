## Creating 10 staff members
We created a shell script to speed up the process of creating 10 staff members
```bash
#!/bin/bash

Set the group name
group_name="staff"

Set a default password for new users
default_password="password@oe22023"

for ((i=1; i<=10; i++))
do
    # Generate the username
    username="staffmember$i"

    # Add the user, set the default password, and specify the shell and home directory
    useradd -m -p $(openssl passwd -1 "$default_password") -s /bin/bash -d /home/$username/ -G sudo $username

Force password change on first login
    chage -d 0 $username

    # Add the user to the specified group
    usermod -aG $group_name $username
done

Display the number of users created
echo "10 users have been created"
```

## Creating 25 standard users
We did the same with the 25 standard users
```bash
#!/bin/bash

Set the number of users to create
num_users=25

Set a default password for new users
default_password="password@oe22023"

for ((i=1; i<=num_users; i++))
do
    # Generate the username
    username="standarduser$i"

    # Add the user and set the default password
    useradd -p $(openssl passwd -1 "$default_password") $username

    # Force password change on first login
    chage -d 0 $username
done

Display the number of users created
echo "$num_users users have been created"
```
## Running the scripts
We ran the above scripts on all of our servers <br>
* Database
* Backup
* Management
* Application <br><br>
![](https://cdn.discordapp.com/attachments/772573749512765510/1115785266171498577/image.png)

## Testing password change on login
We tested the password change on login for both a standard user and a staff member <br><br>
![](https://cdn.discordapp.com/attachments/772573749512765510/1115785442126729336/image.png)

## Creating Owncloud users
We also create 6 owncloud users for each group (A-G) <br><br>
![](https://cdn.discordapp.com/attachments/772573749512765510/1115784777958699088/image.png)
