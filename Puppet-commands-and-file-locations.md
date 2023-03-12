* Hosts: ```/etc/hosts```
* Modules location: ```/etc/puppetlabs/code/modules``` 
* site.pp: ```/etc/puppetlabs/code/environments/production/manifests/site.pp```
* list certs: inside of: ```/opt/puppetlabs/bin``` run: ```sudo ./puppetserver ca list --all```
* sign all certs: inside of: ```/opt/puppetlabs/bin``` run: ```sudo ./puppetserver ca sign --all``` 
* pull changes from puppetmaster inside of ```/opt/puppetlabs/bin``` run: ```sudo ./puppet agent --server=mgmt-f.foo.org.nz --no-daemonize --verbose --onetime``` 