## Assignment 2 Day 2
Checked our nagios monitoring service at 11:20am this morning to see that it was offline.

## Steps for recovery of Nagios Monitoring Service.  
Login to management server.  
Check nagios3.service status: (inactive)  

First thing we thought to do was try restart the service. 
This worked as the nagios3.service was now active again.

## Steps for recovery of ownCloud Server.  
We proceeded to check if our ownCloud Server was still active.  
When we went to the web address of our ownCloud Server we noticed it was offline.  

First step in our recovery plan was to check the status of the Apache2.service on our application server.  
We found that the Apache web service had been shutdown: status (inactive).  
We proceeded to restart apache2.service and the web server came back online.  
Finally we checked the ownCloud web URL it was now working and we logged in to make sure our users were still there.  