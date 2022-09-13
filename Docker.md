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

     
# Setup Frontend

* Clone dan masuk ke repo

      git clone https://github.com/dumbwaysdev/housy-frontend.git
      cd housy-frontend/

![2](https://user-images.githubusercontent.com/111742726/189718268-023d89b9-892e-4ae0-bde6-921b13aa4c25.png)

* Baca ketentuan 

      cat README.md

* Edit file api.js

      sudo nano /src/config/api.js

![12](https://user-images.githubusercontent.com/111742726/189721189-13ef587a-b952-4026-a9cb-e5ac73dbf436.png)

* Buat file Dockerfile

      sudo nano Dockerfile

![3](https://user-images.githubusercontent.com/111742726/189718516-55ae0c53-d7b3-46c9-b424-b0a4b128fc43.png)

* Build Docker images

       docker build -t grup3/housyfe:v1

* Cek Docker images

       docker images

 # Docker Compose Frontend-Backend

* Buat file docker-compose

        sudo nano docker-compose.yaml

![dockercomposse](https://user-images.githubusercontent.com/111742726/189719260-a9be3b77-d16a-4787-ba75-dffe8705c4bc.png)

* Jalankan docker compose

        docker compose up -d

![dockercomposse2](https://user-images.githubusercontent.com/111742726/189719510-ab5f3262-b458-4e25-93a9-6cc953860836.png)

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






