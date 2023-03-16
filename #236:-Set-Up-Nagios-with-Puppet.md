## Set up Nagios Module
- Set up nagios directory, add files, manifests and templates dir inside.
- add init.pp, install.pp, config.pp, service.pp into manifests dir.

![bc3065a7-33f2-4fd7-9bda-36479a8b7d69](https://user-images.githubusercontent.com/71624904/225189728-e54e40f8-f072-40a1-a097-a8887b559a44.jpg)

![1e687df2-b604-4e9a-8ef2-70e0ad392f97](https://user-images.githubusercontent.com/71624904/225190078-688a36e9-27ce-411f-85b0-ee9103c8bce5.jpg)

- install.pp file and class

![image](https://user-images.githubusercontent.com/71624904/225496333-119c7be0-be16-43cb-b59d-904a88f7c3ea.png)

- config.pp file

![image](https://user-images.githubusercontent.com/71624904/225496798-2e005d9a-0e3d-438a-b86f-659d63bccafa.png)

- service.pp file

![image](https://user-images.githubusercontent.com/71624904/225496883-bbe3d628-c70d-442e-b7c7-d66f93923122.png)

- init.pp file

![image](https://user-images.githubusercontent.com/71624904/225497079-59ffd4ad-8152-43a4-af73-b307b6a4b8d0.png)

- add include nagios to the management node.

![8680837d-b438-4464-9506-1f0f8932b31e](https://user-images.githubusercontent.com/71624904/225191926-bdc89016-b773-4907-9c39-c6d1fefd10f4.jpg)

- we manually ran the dkpg command from the docs

![image](https://user-images.githubusercontent.com/71624904/225258809-21351f38-76ac-4ad4-a8d9-c01a1df7be88.png)

- gained access to the nagios3 webserver

![image](https://user-images.githubusercontent.com/71624904/225258693-7fb0bf90-3774-4a84-b28e-3056209fa46a.png)

![image](https://user-images.githubusercontent.com/71624904/225262669-8edbf0d2-b299-4a80-aacf-0ebde27646f3.png)

- had to install nagios-core

![image](https://user-images.githubusercontent.com/71624904/225450410-11a51cd5-023a-4fc9-b8b0-8b0a08eb4409.png)

- ping_check failed at hostname/address

![image](https://user-images.githubusercontent.com/71624904/225498456-d25c39ce-261f-468b-b6f4-78037c53216d.png)

- fixed ping check by changing hostname of database to db.foo.org.nz

![image](https://user-images.githubusercontent.com/71624904/225495936-ec0e2a18-5b4b-4526-b54d-176bf22d647d.png)
