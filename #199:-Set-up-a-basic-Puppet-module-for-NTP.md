The first step is to log on to the mgmt. server and create the following directory's inside of ```/etc/puppetlab/code/modules```:<br>
* ntp service
* ntp service/manifests
* ntp service/files
* ntp service/templates <br>

![d5fc59da-4bda-4029-b563-1073fdd6983c](https://user-images.githubusercontent.com/71423497/223601164-991d6af8-0429-4e12-a505-1cd42b28db7c.jpg) <br>
![561b1b05-823f-42aa-8174-11ea54fefa9b](https://user-images.githubusercontent.com/71423497/223601330-37b37a7d-2b3c-4545-88d9-1932dd82a4f4.jpg)

Inside of ```ntp service/manifests``` we created an ```init.pp``` file

![4d84dc9b-7328-4966-9652-160e11fa3982](https://user-images.githubusercontent.com/71423497/223601843-e8040b08-5ec0-41dd-9358-2467e43a62bd.jpg)
