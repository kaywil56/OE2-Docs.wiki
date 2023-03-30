### Installing the NRPE package
the first step was to install the NRPE package
![](https://cdn.discordapp.com/attachments/772573749512765510/1090464529013555250/image.png)

### NRPE Config
The next step was to allow the NRPE service to listen out for requests from the management server <br>
![](https://cdn.discordapp.com/attachments/772573749512765510/1090462387217367090/image.png) <br>

Then we needed to define a command to check sda that checks the device /dev/sda1 and issues a warning when only 20% of it’s
space remains free and a critical alert when only 10% remains free

![](https://cdn.discordapp.com/attachments/772573749512765510/1090462508923490426/image.png) <br>

### Setting up Management config 
The first step was to install the NRPE plugin on management
![](https://cdn.discordapp.com/attachments/772573749512765510/1090463420610007080/image.png)

Then to create a hostgroup for remote disks

![](https://cdn.discordapp.com/attachments/772573749512765510/1090466569324331119/image.png)

And a nagios service for NRPE <br>
![](https://cdn.discordapp.com/attachments/772573749512765510/1090790449528184912/image.png)  <br>
![](https://cdn.discordapp.com/attachments/772573749512765510/1090481429982494830/image.png)
![](https://cdn.discordapp.com/attachments/772573749512765510/1090481491911376926/image.png)

Next we repeated the process for backup and application and got the following:
![image](https://user-images.githubusercontent.com/71423497/228698991-3fa5ce52-8e64-4e08-b5fe-b4acf7747c00.png)



