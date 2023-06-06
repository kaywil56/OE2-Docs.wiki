# Creating 10 staff members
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