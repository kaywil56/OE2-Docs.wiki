### Creating the users module
The folder ```users``` is created inside of ```/etc/puppetlabs/code/modules``` <br>
the file ```īnit.pp``` is created inside of ```ūsers/manifests``` with the following config: <br>

![54e44f70-efb5-4a68-9157-1797f5bca527](https://user-images.githubusercontent.com/71423497/224846950-d14c65a8-9d21-4fe5-9ed9-03dc11224271.jpg) <br>

The config above contains instructions for creating user accounts for both teams members. <br>
The next step was to include the users module for each node in the ```site.pp``` file with the line: ```include users```

Once the updates were pulled on the agent machine the following users were created:

![1aa733fb-fc5d-4a9b-a9f6-a04e0259c52c](https://user-images.githubusercontent.com/71423497/224847937-49a74b28-ed17-413b-9fe5-bcf6ab432240.jpg)
