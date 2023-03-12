The first step is to log on to the mgmt. server and create the following directory's inside of ```/etc/puppetlab/code/modules```:<br>
* ntp_service
* ntp_service/manifests
* ntp_service/files
* ntp_service/templates <br>

![d5fc59da-4bda-4029-b563-1073fdd6983c](https://user-images.githubusercontent.com/71423497/223601164-991d6af8-0429-4e12-a505-1cd42b28db7c.jpg) <br>
![561b1b05-823f-42aa-8174-11ea54fefa9b](https://user-images.githubusercontent.com/71423497/223601330-37b37a7d-2b3c-4545-88d9-1932dd82a4f4.jpg)

Inside of ```ntp service/manifests``` we created an ```init.pp``` file

![4d84dc9b-7328-4966-9652-160e11fa3982](https://user-images.githubusercontent.com/71423497/223601843-e8040b08-5ec0-41dd-9358-2467e43a62bd.jpg)

Next we copied the ```ntp.conf.erb``` file from teams into the ```ntp_service/templates``` directory.


We then added the include ```ntp_service``` line for each node inside of the ```/etc/puppetlabs/code/environments/production/manifests/site.pp``` file

![966bc9e4-3af0-4cce-9e9c-5ee97f78cb61](https://user-images.githubusercontent.com/71423497/223603469-e7ff025f-0f29-4c29-82d5-5467a9ec93c9.jpg)

Finally we SSH into each client machine and run the command: ```sudo puppet agent --server=mgmt-x.foo.org.nz --no-daemonize --verbose --onetime```

![image](https://user-images.githubusercontent.com/71423497/224534669-3932fec0-e07d-4c89-a026-f898170e2503.png)

