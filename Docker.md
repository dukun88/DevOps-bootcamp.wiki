<img width="600" alt="d" src="https://user-images.githubusercontent.com/111742726/189946226-61896e5d-d148-48e3-bd58-2e7c1839acf7.png">

[Website Docker](https://www.docker.com/)

# Cara kerja Docker 

<img width="600" alt="d" src="https://user-images.githubusercontent.com/111742726/189945938-9a28b02f-1493-4023-957a-aab53428ac84.png">

# Bash install Docker

* Buat file

       sudo nano docker.sh

![bash](https://user-images.githubusercontent.com/111742726/189715791-00df7cf0-04c6-471b-bb4d-87711aec59fb.png)

* Ubah mod menjadi execute

       sudo chmod +x docker.sh

* jalankan

       ./docker.sh

* Ubah user mod

        sudo usermod -aG docker user

     
# Setup Frontend and Backend

## Frontend

* Clone dan masuk ke repo

      git clone https://github.com/dumbwaysdev/housy-frontend.git
      cd housy-frontend/

* Baca ketentuan 

      cat README.md

![,l,](https://user-images.githubusercontent.com/111742726/189931520-5be8675e-99fc-48f0-928d-27a707cb2c53.png)

* Edit file api.js

      sudo nano /src/config/api.js

![12](https://user-images.githubusercontent.com/111742726/189721189-13ef587a-b952-4026-a9cb-e5ac73dbf436.png)

* Buat file Dockerfile

      sudo nano Dockerfile

![3](https://user-images.githubusercontent.com/111742726/189718516-55ae0c53-d7b3-46c9-b424-b0a4b128fc43.png)

## Backend

* Clone dan masuk ke repo

      git clone https://github.com/dumbwaysdev/housy-backend.git
      cd housy-backend/

* Baca ketentuan 

      cat Readme.md

![redme be](https://user-images.githubusercontent.com/111742726/189935795-fbe56234-0b33-41fa-b7d8-67f8dd46af71.png)

* Edit file config.json

      sudo nano config/config.json

![configjson](https://user-images.githubusercontent.com/111742726/189936166-3e64a565-5042-482e-aa30-c811cc9c2a17.png)

* Buat Dockerfile
 
      sudo nano Dockerfile

![df de](https://user-images.githubusercontent.com/111742726/189936646-24b4a2ce-ef08-4993-a250-6e7f63fc6b01.png)


# Docker Compose 

## MySql 

* Buat file docker-compose

      sudo nano mysql.yaml 

![mysql compose](https://user-images.githubusercontent.com/111742726/189932290-5364c79b-6205-4217-bbc2-1e3fb5f3537a.png)

* Jalankan dengan perintah

      docker compose -f mysql.yaml up -d

![buat jalanin mysql](https://user-images.githubusercontent.com/111742726/189932690-4e4118af-584c-4cbf-9035-35a6a6bccaae.png)

* Masuk ke mysql

      docker exec -it grup3-mysql-1 /bin/bash
      mysql -u housy -p

![masuk ke sql](https://user-images.githubusercontent.com/111742726/189934460-8ce0fb23-35a9-478f-81bf-87d44b15de2e.png)

* Cek database

      show databases;
      
![cek data base](https://user-images.githubusercontent.com/111742726/189934611-21423ff6-8317-4680-8d9d-fe819dc5f068.png)

## Frontend-Backend

* Buat file docker-compose

        sudo nano docker-compose.yaml

![fe be compose](https://user-images.githubusercontent.com/111742726/189938004-45cbc707-6610-4206-a232-449a063c46d5.png)

* Jalankan docker compose

        docker compose up -d

![dockercomposse2](https://user-images.githubusercontent.com/111742726/189719510-ab5f3262-b458-4e25-93a9-6cc953860836.png)

* Cek images dan Container Docker

        docker images
        docker ps -a

![cek n ricek](https://user-images.githubusercontent.com/111742726/189938537-cac50767-ad19-4946-95a1-ca5cb2ee8731.png)

# Reverse Proxy

* Masuk ke server dan install nginx 
 
        ssh user@ip-server
        sudo apt install nginx

![6](https://user-images.githubusercontent.com/111742726/189719997-bd0123c5-f404-4f09-ab55-7d2dccead18c.png)

* Masuk ke folder /etc/nginx

        cd /etc/nginx/

* buat folder dan buat file reverse proxy

        mkdir rp && cd rp
        sudo nano reverse1.conf

![8](https://user-images.githubusercontent.com/111742726/189720287-bfeeab8a-3599-41f5-ad5b-a8d6608fa179.png)

        sudo nano reverse2.conf

![10](https://user-images.githubusercontent.com/111742726/189720373-55ee981e-a250-4d82-80d0-ddee15a21337.png)

* include ke nginx.conf

        sudo nano nginx.conf

![11](https://user-images.githubusercontent.com/111742726/189720532-0f821b14-81d5-4358-a94b-e507a54c6ac3.png)

* Buka di browser dengan domain reverse proxy

### Backend 

![be](https://user-images.githubusercontent.com/111742726/189939526-de708e0c-f7bb-4189-b60c-3688f6cd6ed0.png)

### Frontend

![fe](https://user-images.githubusercontent.com/111742726/189942263-197fb133-88fb-4b99-a6f3-aba5d2f0401c.png)

## Coba lakukan Sign Up dan Sign In

* Sign up

![0](https://user-images.githubusercontent.com/111742726/189943278-86dc1a83-83e3-4162-a40c-5d17a9a8d28f.png)

![profile](https://user-images.githubusercontent.com/111742726/189943988-b9db860d-d257-4973-a37b-b81df33bc346.png)

* Sign In

![login](https://user-images.githubusercontent.com/111742726/189944120-f2f016db-44ae-4a7a-be75-dafdc57a4066.png)

![das](https://user-images.githubusercontent.com/111742726/189944164-ab911661-afe4-40c1-a30e-e92f3bb28c75.png)

# Push Docker images ke Docker HUB

* Masuk Atau Register Ke docker hub

![1](https://user-images.githubusercontent.com/111742726/190302660-126e2f23-4e8f-4761-9f04-2e9615f2e988.png)

* Login di server app yg akan kita push

      docker login

![2](https://user-images.githubusercontent.com/111742726/190302742-9d22284e-a90b-49ee-b57c-06582161e1e0.png)

* Rubah tag images untuk push ke akun kita

      docker tag <image> <user>/<image>    

![3](https://user-images.githubusercontent.com/111742726/190303882-b6136252-d9be-4b85-8257-c171c1323cd8.png)

* Push Ke registry

      docker push <user>/<images>

![4](https://user-images.githubusercontent.com/111742726/190304216-07512ab0-584c-475e-b4f1-be0d65759087.png)

* Cek pada dockerhub yg sudah kita hubungkan

![5](https://user-images.githubusercontent.com/111742726/190305324-fa212a93-caa7-4f83-98e4-6484ebc02bd6.png)
