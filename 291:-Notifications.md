## Install Slack

## Set up Slack plugin for Nagios

- install Perl modules:

![](https://cdn.discordapp.com/attachments/772573749512765510/1092188825939345469/image.png)

install nagios on slack channel

- download the plugin file:

![](https://cdn.discordapp.com/attachments/772573749512765510/1092198153916272740/image.png)

- update domain and token:

![](https://cdn.discordapp.com/attachments/772573749512765510/1092198777940623440/image.png)

- Copy the file to /usr/lib/nagios/plugins and set its permissions to 0755.

![](https://cdn.discordapp.com/attachments/772573749512765510/1092199017724776620/image.png)

- Create a file /etc/nagios-plugins/config/slack.cfg:
- Define contacts, you have the option of using for your host and service notification command the
commands notify-host-by-slack and notify-service-by-slack.

![](https://cdn.discordapp.com/attachments/772573749512765510/1092201388559323236/image.png)

- configure a nagios contact

![](https://cdn.discordapp.com/attachments/772573749512765510/1092202457192464445/image.png)

- testing notifications

![image](https://user-images.githubusercontent.com/71624904/229381889-a46a137e-33fd-4386-b351-8e7d6acc8870.png)

- ran manual command to test if nagios addon will send notification to slack:

![](https://cdn.discordapp.com/attachments/772573749512765510/1092235658053042306/image.png)  
- we realized our configuration was still incorrect at this point because the nagios msg we received in slack wasn't what was expected.  

- updated our service config, added contacts to to nrpe service, updated our contact config and contact group:

![](https://cdn.discordapp.com/attachments/772573749512765510/1092250038568231053/image.png)

- ran another manual check to see if msg would be sent

![](https://cdn.discordapp.com/attachments/772573749512765510/1092249159563743272/image.png)

- test alert message works once more:

![](https://cdn.discordapp.com/attachments/772573749512765510/1092249303688429628/image.png)
