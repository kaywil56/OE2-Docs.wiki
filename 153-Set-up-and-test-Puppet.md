Initially, we set up the puppet master on the management server, following this tutorial: https://www.bogotobogo.com/DevOps/Puppet/Puppet6-Install-on-Ubuntu18.0.4.php. We installed the puppetmaster package and edited the configuration file. Next, we proceeded to set up the puppet agent on the database server. However, we encountered an issue during the setup process that caused the wrong puppet package to be installed.

![image8](https://user-images.githubusercontent.com/71423497/223558960-2d888be1-a389-4a0a-b679-16bbbb218d93.png)

To resolve this issue, we started over and used the application VM as the puppet master instead. Despite going through the puppet master setup on the new VM, we continued to have problems with communication between the master and agent. One of our suspicions was that the puppet port (8140) was closed, so we attempted to open it using the command "ufw enable". Unfortunately, this command disabled port 22, which we needed for SSH, and locked us out of our VMs. We discovered a solution on this website: https://www.jhanley.com/blog/azure-recovering-from-ufw-firewall-lockout-ubuntu/ and used Azure Portal to access the virtual machine serial console to implement solution 3. This restored our access to the machines.

With our access restored, we sought our manager's help in fixing the communication problem. We discovered that the /etc/hosts files on both VMs were configured incorrectly, with incorrect IP addresses and no mention of "<IP address> puppetmaster" in the configuration. Once we corrected these files, we were able to generate the SSL cert request on the client VM. This allowed the SSL cert request to be signed by the puppetmaster, establishing a connection between the two VMs.

![MicrosoftTeams-image](https://user-images.githubusercontent.com/71423497/223562409-81901656-3260-4034-bad6-36048f1594fc.png)

