## Session 2
27/02/2023 - 9:28am

### Actions Taken
- Changed labvm-1 hostname to Management
- Changed labvm-2 hostname to Database

### Lab 2.1
On the management VM we created hello.sh and copied the example bash script into that file.  
Created hello.service unit file and copied the example file, changing the <your home dir> to home/group-f.  
Copied that hello.service file from our home dir into /etc/systemd/system.  
Ran the commands:  
```systemctl list-unit-files | grep hello.service``` ```systemctl start hello.service``` ```systemctl status hello.service``` ```journalctl -u hello -e```  

  We then changed the prompt on each VM to include a timestamp by editing the ~/.bashrc file.  
![timestamp](https://user-images.githubusercontent.com/71624904/223553529-d95f477c-144c-4b8f-bea6-dd692d1432ed.png)  
![timestamp2](https://user-images.githubusercontent.com/71624904/223553549-11e76b33-2fe9-46ae-b444-0f985dbcd220.png)  
![timestampcode](https://user-images.githubusercontent.com/71624904/223553566-003e206e-c053-4fb9-84a3-16f211534daf.png)  
