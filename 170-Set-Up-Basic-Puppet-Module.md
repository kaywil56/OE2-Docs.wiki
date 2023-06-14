## Set Up Basic Puppet Module
First we completed step 3 of lab 2.2 "Sample agent configuration"  
- removed vim from db VM ```sudo apt remove vim```
- added mode into the site.pp file on management VM  

![image2](https://user-images.githubusercontent.com/71624904/223559468-b5cbd476-2e49-4682-a095-0e641cbc17ea.png)  
![image25](https://user-images.githubusercontent.com/71624904/223559688-da112355-e18b-4819-a8b5-e9f9a79f6998.png)  

When then moved onto lab 3.1
- Created the sudo directory
- Created subdirectories, files, manifests and templates
- Inside manifests created init.pp file
- Inserted the basic package structure into init.pp
- Added ```include sudo``` into the site.pp file
- Ran the command ```sudo ./puppet agent --server=mgmt-x.foo.org.nz --no daemonize --verbose --onetime``
- Check to see if the sudoers directory had been created in the agent VMs

![image9](https://user-images.githubusercontent.com/71624904/223560980-a002f8c1-78de-4f89-b77d-4232a9714761.png)  
![image7](https://user-images.githubusercontent.com/71624904/223561026-46a85b34-3b86-4834-b44f-6ba879801aed.png)  
![image24](https://user-images.githubusercontent.com/71624904/223561159-43d4ec87-f07c-4e4d-92a6-43b934a9861d.png)  
![image6](https://user-images.githubusercontent.com/71624904/223561329-5122c3fb-3b9f-4ddb-9f47-976b9075fef4.png)  
![image26](https://user-images.githubusercontent.com/71624904/223561478-d6ea8248-7229-421b-9f38-fe48e1242b8a.png)  
![image22](https://user-images.githubusercontent.com/71624904/223562274-a5435ba0-fc3e-429b-897a-29701fb4895f.png)  
![image21](https://user-images.githubusercontent.com/71624904/223562384-424d290e-fc76-4afa-adcf-826df1038e8e.png)  
![image14](https://user-images.githubusercontent.com/71624904/223562471-53f19493-9575-4598-a1c5-9f36f836f86f.png)



