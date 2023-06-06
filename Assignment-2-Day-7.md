## Database disk check command critical  
We got a notification today about the disk check command being critical.  

## Frist step of recovery  
Log in to Management VM to find the check_command config file.  
Turns out our local sql dump had filled up all the space on our database machine.

We removed all these backups and updated our script to delete backups automatically so our disk wont get full again. 

## The next day..
Logged in to find our problems were not quite over.  
After some further investigation into our disk space problem we found:  
There was bloatware on all our machines, we had to locate and remove this.  

Machines effected by bloatware:  
Management, Application, Database  

We found the effected directory in Management at:  
```/etc/puppetlabs/environments/production/tmp```   

We found the effected directory in Database at:   
```/home/group-f/tmp```  

We found the effected directory in Application at:  
```/var/www/owncloud/data```  


## After the bloatware was removed  
We noticed the ownCloud was not running, this was either caused by the bloatware itself,  
or the recovery process we took to remove the bloatware.  
We decided to replace our damaged ownCloud with a new copy.  
We did this to ensure the effects of the bloatware were completely removed. 

