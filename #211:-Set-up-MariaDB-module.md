## Module setup
created a standard module structure with the following files in the ```/etc/puppetlabs/code/modules``` directory of the puppetmaster.  

![d1476ff5-b4f3-495e-b55b-d53688745307](https://user-images.githubusercontent.com/71624904/224567545-71be918a-93c8-49ab-b83c-8e9c173e7195.jpg)  

![1abdb0d6-f359-4da4-b67a-38df92314554](https://user-images.githubusercontent.com/71624904/224567551-a3ae7896-df6d-410f-a892-5166138f7c8c.jpg)  

![4ed4cf57-c0d6-4bff-b3ef-b7f4d54a4378](https://user-images.githubusercontent.com/71624904/224567556-a71f9aaa-f526-442c-adb0-2f0b49024c1d.jpg)  

![49608d34-9d9f-4056-9613-16a67250842e](https://user-images.githubusercontent.com/71624904/224567562-d44fb7a2-647a-4c8b-9611-5c25d092c22d.jpg)  

Copy of the 50-server.cnf file.  

![423df872-7f36-4124-b3e6-ac914182b3b1](https://user-images.githubusercontent.com/71624904/224567774-da303541-c675-45fb-860d-137dd8f52ffc.jpg)

## Mariadb::install
config in the install.pp file.

![1bf3351e-0baa-4f74-9383-d9708b9a7eb8](https://user-images.githubusercontent.com/71624904/224567826-86ecb2f2-418a-40bc-aa2b-3b09b381afba.jpg)

## Mariadb::config
config in the config.pp file.

![5888e896-57dc-4aae-a648-fc3b90686e8c](https://user-images.githubusercontent.com/71624904/224567937-258d2ce5-7f85-4e2f-b2e8-d602d9bb3346.jpg)

## Mariadb::service
config in the service.pp file.

![92e4cd88-9ab0-4b50-9346-be13e2ef4413](https://user-images.githubusercontent.com/71624904/224568014-6be55443-b169-46b6-bf7e-9c2aacd11d14.jpg)


## Mariadb class
update the init.pp file to include class mariadb

![8784f414-806e-434e-a1bd-328015449858](https://user-images.githubusercontent.com/71624904/224568089-bad604d6-436f-4a56-84c6-bfe15b4bef96.jpg)

## Add includes mariadb into db node on management.

![650a4ff1-b4da-416d-a04b-ef60d2533f5c](https://user-images.githubusercontent.com/71624904/224568272-1b199f2a-ed90-4cc7-9b27-58adb58afa77.jpg)

## Apply the module to the db VM

![17759db3-0890-49c2-809b-045103fa4372](https://user-images.githubusercontent.com/71624904/224568520-90c9bcc1-6399-47d6-b2b5-2aa806861acb.jpg)
