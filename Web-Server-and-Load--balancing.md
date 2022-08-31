# Web Server

![image](https://user-images.githubusercontent.com/111742726/187667190-65da2061-79f7-40da-9a17-a841f573aabb.png)

# Service Management
 
      systemctl

# Reserve Proxy

![image](https://user-images.githubusercontent.com/111742726/187667580-6ac4dc1d-da8b-4d05-8024-7a574d276d64.png)

# Load Balancing 

![image](https://user-images.githubusercontent.com/111742726/187667852-67bac65f-5da7-4f79-9624-f90c2acc812d.png)

# Contoh Project

1. Siapkan Kedua Server untuk Aplikasi & WebServer

![1](https://user-images.githubusercontent.com/111742726/187683095-426fda14-e900-4fa1-b1d5-87baf37a0779.png)

2. Buka kedua Server tersebut 

         multipass shell barong

         multipass shell reog

![1 5](https://user-images.githubusercontent.com/111742726/187683610-39416f63-56f3-40f3-8967-1f7a12b098d0.png)

3. install web server pada salah satu server

         sudo apt install nginx

![2](https://user-images.githubusercontent.com/111742726/187684010-f175c47f-bd38-40b6-b164-a2eb4dd9b492.png)

4. Buat folder dan file untuk config Reserve Proxy & Load Balancing

         mkdir rProxy

         cd rProxy

         sudo nano rproxy

![4](https://user-images.githubusercontent.com/111742726/187684884-f6486335-4b7a-4d89-adf7-09e8d6879d9d.png)

5. Keluar dan Edit file nginx.conf

         cd ..

         sudo nano nginx.conf

![5](https://user-images.githubusercontent.com/111742726/187685619-88d8a778-b0c0-45b3-99cc-e3c33548e044.png)

6. Test script dan restart nginx

         sudo nginx -t

         sudo systemctl restart nginx

![er](https://user-images.githubusercontent.com/111742726/187686596-6e5df618-9e91-4432-b9c6-7dc5c7e530cd.png)

7. Buat virtual host pada local 

         sudo nano /etc/hosts

![9](https://user-images.githubusercontent.com/111742726/187686834-81c9ca50-9603-4a67-8ad8-86d8ace3a956.png)

8. Ambil/Clone Repo aplikasi 

         git clone https://github.com/dumbwaysdev/dumbflix-frontend.git

9. Masuk ke folder aplikasi dan Instal nvm
 
         cd dumbflix-frontend

         curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh | bash

         exec bash

         nvm install 16

![10](https://user-images.githubusercontent.com/111742726/187688181-8d422085-16e6-4446-b4c2-d57a0125a5df.png)

10. Install framework react

         npm install 

![11](https://user-images.githubusercontent.com/111742726/187688384-691aa792-3f42-4194-87f7-a61babe80891.png)


11. Install dan Config Pm2

         npm install pm2 -g

         pm2 start "npm start"

![12](https://user-images.githubusercontent.com/111742726/187688723-f20ca113-aeec-44f6-94d0-cfd41327f6fa.png)

12. Jalankan aplikasi

         npm start

![13](https://user-images.githubusercontent.com/111742726/187689240-3d93b55b-cc02-455c-b31e-12f208e9fc00.png)

13. Buka dibrowser dengan domain yg sudah kita buat

![14](https://user-images.githubusercontent.com/111742726/187688972-63013321-803d-4c04-bc29-5873c96cc4e1.png)

14. Masuk dan edit file config yg kita buat

         sudo nano rproxy

![15](https://user-images.githubusercontent.com/111742726/187690202-6302b149-51ec-4680-b26a-201406e61915.png)

15. Tambahkan Script Loadbalancing

![16](https://user-images.githubusercontent.com/111742726/187690081-269e3c68-50d1-4ddf-bbb3-5bcc28965ce7.png)

16. Cek script dan restart nginx

        sudo nginx -t

        sudo systemctl restart nginx

![17](https://user-images.githubusercontent.com/111742726/187690503-866bff58-f314-406b-b7ab-18fc86564820.png)

17. Jalankan Kembali aplikasi

        npm start

18. Buka dibrowser menggunakan domain yg kita buat

![18](https://user-images.githubusercontent.com/111742726/187691225-b709357d-4c63-43bc-a8dd-64c63ff40552.png)

19. Matikan aplikasi pada server 

**ctrl+c**

20. Reload page pada browser

**_Note:_**_jika tidak berubah berarti kita berhasil menerapkan load balancing_


 





