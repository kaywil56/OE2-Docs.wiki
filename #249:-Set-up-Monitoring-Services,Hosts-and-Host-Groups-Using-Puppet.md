### Adding the existing hosts to the nagios config module
Inside of ```/etc/puppetlabs/code/modules/nagios/manifests/config.pp``` <br>
We added the following configs:

![0f6b2b5b-337c-4951-9306-9a329d47811a](https://user-images.githubusercontent.com/71423497/226790542-f3c972f4-6509-445f-aaff-69176fdf4a7c.jpg)
![179bc37d-8e6e-483a-b436-6c68e7be4159](https://user-images.githubusercontent.com/71423497/226793005-63def209-0937-403d-be83-395590c1d27d.jpg)

The next step was to pull the updates from the puppet master as a puppet agent <br> and restart nagios with the following command: ```sudo systemctl restart nagios``` <br>

We then went to the following address to check for updates ```20.5.92.153/nagios3```

![14c5affe-291e-414a-b1ad-a27d0f81002a](https://user-images.githubusercontent.com/71423497/226793025-fe2fceeb-39a0-4401-b1d9-167f46d6c9df.jpg)

### Configuring host groups

The next step is to set up some host groups for both SSH and database
