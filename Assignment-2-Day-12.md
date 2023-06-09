# Security Audit  
Install Lynis Audit Tool for ubuntu.

## Management Machine Audit  

Running the Lynis Audit Tool on Management Machine:  
![](https://cdn.discordapp.com/attachments/772573749512765510/1116517465380372570/image.png)  

We found that a reboot was likely needed on the Management Server:  
![](https://cdn.discordapp.com/attachments/772573749512765510/1116517616840876052/image.png)



## Application Machine Audit   

Running the Lynis Audit Tool on Application Machine:  
![](https://cdn.discordapp.com/attachments/772573749512765510/1116504740809945179/image.png)  
  
We found that PHP suhosin extension has a warning, suhosin gives a general protection to PHP programs.  
We would need to make sure suhosin is working correctly to make sure our webservers that use PHP are secure:  
![](https://cdn.discordapp.com/attachments/772573749512765510/1116509124579045416/image.png)  

Once an SSL cert expires users cannot verify authenticity,  
also might not comply with latest sec standards, which could lead to vulnerabilities down the line  
![](https://cdn.discordapp.com/attachments/772573749512765510/1116509809274003507/image.png)  

## Database Machine Audit  

Running the Lynis Audit Tool on the Database Machine:  
![](https://cdn.discordapp.com/attachments/772573749512765510/1116514229810368542/image.png)  

There is no password protecting the databases which could allow a malicious user to gain access to sensitive information:  
![](https://cdn.discordapp.com/attachments/772573749512765510/1116514783638851624/image.png)  

Our SMTP banner announces the software version which could be used maliciously:  
![](https://cdn.discordapp.com/attachments/772573749512765510/1116515837050896415/image.png)  

## General Findings across all Machines Audited

It also mentions there is a lack of security frameworks such as SElinux and grsecuirty  
with a lack of these systems it could make it hard to protect the system if it was ever compromised.  
![](https://cdn.discordapp.com/attachments/772573749512765510/1116510626781614080/image.png)  

We noticed there is no malware scanner installed on the server, This leaves the server vulnerable to accidently  
downloading or installing malicious files.  
![](https://cdn.discordapp.com/attachments/772573749512765510/1116510988846501969/image.png)  

Looking through the Audit output we found some important information, such as,  
The partitions we set up are not encrypted, Making these more vulnerable to data theft:  
![](https://cdn.discordapp.com/attachments/772573749512765510/1116505177772535889/image.png)  

Also important software for server security like fail2ban was not install:  
Fail2ban can detect and prevent when a serious security attack is happening such as a DDoS attack.  
![](https://cdn.discordapp.com/attachments/772573749512765510/1116506118341005352/image.png)  

We found a warning that we have an empty ruleset for our iptables:  
Without a ruleset on the iptables all traffic is ACCEPTED by default, this could allow malicious traffic into the server.  
![](https://cdn.discordapp.com/attachments/772573749512765510/1116508114452221972/image.png)  
