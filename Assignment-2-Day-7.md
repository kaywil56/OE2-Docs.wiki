## Database disk check command critical  
We got a notification today about the disk check command being critical.  

## Frist step of recovery  
Log in to Management VM to find the check_command config file.  
Turns out our local sql dump had filled up all the space on our database machine.

We removed all these backups and updated our script to delete backups automatically so our disk wont get full again. 

