# DATABASE
![image](https://user-images.githubusercontent.com/111742726/189170296-3bdeb701-0520-4947-a2e4-8964f1d64eb2.png)

 * SQl (mysql,mariaDB,PostgreSQL)
 * noSQL (MongoDB,Cassandra,OrientDB)

# Manage Database (MySQL)

## 1. Buat Server untuk Database

![3](https://user-images.githubusercontent.com/111742726/189171084-49b4fe1a-071e-4722-94e1-f93c484d6d65.png)

## 2. Masuk dan Set SSH

      ssh user@ip-serverDB

![4](https://user-images.githubusercontent.com/111742726/189171790-bee023bc-27f0-49a5-9cef-4fa80e1bcd2f.png)

* Setup dengan local 

      ssh-keygen

![5](https://user-images.githubusercontent.com/111742726/189172000-4f4107ba-7172-4c9d-a446-094c3955ce43.png)

      ssh-copy-id user@ip-serverDB
      ssh user@ip-serverDB

![6](https://user-images.githubusercontent.com/111742726/189172148-f9fa377f-262a-42d5-a3e3-db2cadba0c15.png)

  _jika tidak diminta memasukan password maka setup ssh berhasil_

* Setup dengan ServerApp

  **_ServerApp ke ServerDB_**

      ssh user@ip-serverApp
      ssh-copy-id user@ip-serverDB
      ssh user@ip-serverDB

![ssh key server 2](https://user-images.githubusercontent.com/111742726/189173496-2cef7042-7ab9-4173-a352-fd83db0efdfd.png)

  _jika tidak diminta memasukan password maka setup ssh berhasil_

  **_ServerDB ke ServerApp_**

      ssh-keygen
      ssh-copy-id user@ip-serverApp

![ssh key server 3](https://user-images.githubusercontent.com/111742726/189176144-727e9293-a7f5-43b9-a8c2-f64ac0b89497.png)

      ssh user@ip-serverApp

![ssh key server 4](https://user-images.githubusercontent.com/111742726/189176342-d893c9ce-806c-4fda-a25f-e981da812392.png)

  _jika tidak diminta memasukan password maka setup ssh berhasil_


## 3. Install and Setup Mysql

      sudo apt get update && sudo apt install mysql-server

![8](https://user-images.githubusercontent.com/111742726/189176406-13016bb3-26d2-4775-9e34-2c90bed2849b.png)

      sudo systemctl status mysql

![9](https://user-images.githubusercontent.com/111742726/189177155-e271a553-b7bf-4698-b723-25cc5c8dceaf.png)

* Secure Installation

       sudo mysql

![10](https://user-images.githubusercontent.com/111742726/189177787-246a8fac-7fec-408f-82f4-778760f17093.png)

[Doc] (https://exerror.com/failed-error-set-password-has-no-significance-for-user-rootlocalhost-as-the-authentication-method-used-doesnt-store-authentication-data-in-the-mysql-server/)

       sudo mysql_secure_instalation

* Create User & Database

       mysql -u root -p

  **querry:**

       CREATE USER 'username'@'%' IDENTIFIED BY 'password';
       GRANT ALL PRIVILEGES ON *.* TO 'username'@'%';
       FLUSH PRIVILEGES;

![11](https://user-images.githubusercontent.com/111742726/189179618-590e148e-0c64-4cc5-8e93-86cd1e81bd60.png)

  **querry:**

       CREATE DATABASE namedb;
       SHOW DATABASES;
       USE namedb;
       
![12](https://user-images.githubusercontent.com/111742726/189180557-766fbb7b-7f70-4f6a-bf69-df0fbf728e30.png)

* Setup Config MySQL

       sudo nano /etc/mysql/msql.conf.d/mysqld.conf

![21](https://user-images.githubusercontent.com/111742726/189180887-d90822c4-d03c-4ec1-8ab7-5f192627bf68.png)

       sudo systemctl restart mysql
       sudo systemctl status mysql

![22](https://user-images.githubusercontent.com/111742726/189181223-9d07060d-f1bb-4e4d-86c9-3ae0ba86521e.png)

## 4. Setup Backend (Sequilize)

![16](https://user-images.githubusercontent.com/111742726/189181538-78c261e0-1709-4613-a176-bfb5e3803dc0.png)

       ssh user@ip-serverApp
       git clone https://github.com/dumbwaysdev/dumbflix-backend.git
       npm i sequelize-cli

![17](https://user-images.githubusercontent.com/111742726/189181750-8f21febe-2a32-4f11-a7bb-4de2833a3775.png)

       cat README.md

![18](https://user-images.githubusercontent.com/111742726/189181877-11930e9d-0363-4062-81e1-08b303959a35.png)

       nvm use 10
       cp .env.example .env
       sudo nano config/config.json

![20 ](https://user-images.githubusercontent.com/111742726/189182168-cc715de2-f370-42f2-9d86-4e14b657d87d.png)

       pm2 init simple
       nano ecosystem.config.js

![24](https://user-images.githubusercontent.com/111742726/189182570-0f0acae4-5482-4d60-97b4-8ac680afcd73.png)
![23](https://user-images.githubusercontent.com/111742726/189182629-8516bbd1-1e63-4245-b2a1-4542532b1414.png)

* Migrasi Database

       npx sequelize db:migrate 

![25](https://user-images.githubusercontent.com/111742726/189182795-4391b16f-781a-4484-9417-a8a1ae152aa0.png)

       mysql -u root -p

  **querry:**

       SHOW DATABASE;
       USE nameDB;
       SHOW TABLES;

![26](https://user-images.githubusercontent.com/111742726/189183261-75dfb2c6-b327-4bef-94e1-e1430d066d36.png)

* Jalankan dengan PM2

![27](https://user-images.githubusercontent.com/111742726/189183432-2808bef1-20c2-4fcc-a465-cf00d4d86a6c.png)

## 5. SSL Certbot

* Reverse Proxy

![28](https://user-images.githubusercontent.com/111742726/189184390-8f15e0cb-8363-442b-990c-e9951f34f05b.png)

        ssh user@ip-webserver
        cd /etc/nginx/rp
        sudo nano reverse2.conf

![29](https://user-images.githubusercontent.com/111742726/189185014-64f2bbdf-5130-4584-b47a-451c83bb003a.png)
![30](https://user-images.githubusercontent.com/111742726/189185226-c74fa207-9647-42bf-8d7c-8d7801a26ec2.png)

         sudo nginx -t
         sudo systemctl restart nginx
         sudo systemctl status nginx

![31](https://user-images.githubusercontent.com/111742726/189185643-6bd65495-1653-4a34-8eb9-ca06cc23f364.png)

* Setup Certbot

         sudo snap install --classic certbot
         sudo ln -s /snap/bin/certbot /usr/bin/certbot
         sudo certbot --nginx

![32](https://user-images.githubusercontent.com/111742726/189186422-4e3da286-9df4-47a5-9d71-97c948e11f35.png)

         sudo certbot renew --dry-run

![33](https://user-images.githubusercontent.com/111742726/189186571-d137938a-74cb-42f5-894d-9f102cce2f31.png)
![34](https://user-images.githubusercontent.com/111742726/189186630-6f2fecfb-6033-4033-bb42-e158737e2680.png)

## 6. Integrasi Frontend & Backend

         ssh user@ip-ServerApp
         cd frontend
         cat README.md

![35](https://user-images.githubusercontent.com/111742726/189187165-c4dc48da-c29c-429b-8cba-64c4f9e66d66.png)

         sudo nano /src/config/api.js

![36](https://user-images.githubusercontent.com/111742726/189187299-011adfe0-1e76-4742-85ce-4886d7b63207.png)

         pm2 restart ecosystem.config.js

![3333](https://user-images.githubusercontent.com/111742726/189189562-38bea741-bdc0-410e-8d14-fa8d79502688.png)

### Coba buka pada browser dan coba register

![38](https://user-images.githubusercontent.com/111742726/189187662-96a62b57-50af-4f37-a160-6ca5ab6cadfa.png)
![40](https://user-images.githubusercontent.com/111742726/189187682-0f5bc1bf-27a1-470b-b2f2-1a3c8509d058.png)

