# Cloud Computing

![cloud-computing](https://user-images.githubusercontent.com/111742726/188683518-f8a27c27-0b80-4b63-b166-bec1631ad067.png)

* Amazon Web Services (AWS)
* Google Cloud Platform (Gcp)
* Microsoft Azure
* Teenable
* DigitalOcean

# ID Cloud Host 

![logo-idch-1-300x300](https://user-images.githubusercontent.com/111742726/188684527-d37a5b05-210e-4c01-8348-a36d9272045b.png)

# Deploy Applikasi Ke IDCH

## 1. Buat Server/ Vm 

![1](https://user-images.githubusercontent.com/111742726/188685112-95737392-cb23-4b94-889b-f546f6167bc3.png)
![2](https://user-images.githubusercontent.com/111742726/188685366-f9430408-cbc0-4705-b037-f4ac0eaa9338.png)

## 2. Siapkan SSH Key (optional)
        
         ssh-keygen

![3](https://user-images.githubusercontent.com/111742726/188685463-4a88e2e8-5d45-4639-83ae-9a1e10887e8e.png)

         cd .ssh
         cat id_rsa.pub

![4](https://user-images.githubusercontent.com/111742726/188685485-79759513-0cb7-4c4c-82f1-f8c2ecbc80a5.png)

   * Copy isi file tersebut

## 3. Masuk ke Server yg sudah selesai dibuat

![5](https://user-images.githubusercontent.com/111742726/188686680-e680590e-07de-4cf9-9830-dc08bcec7383.png)

         ssh username@ip-address

![6](https://user-images.githubusercontent.com/111742726/188686700-79ab1312-36bc-4953-830f-13f6856da71b.png)


## 4. Setting SSH key

         cd .ssh
         sudo nano authorized_keys

![7](https://user-images.githubusercontent.com/111742726/188687207-3c7a840b-ff6c-474e-b068-46c0af218012.png)

   * Paste SSH-key yg sudah kita Copy 

![8](https://user-images.githubusercontent.com/111742726/188687299-a9342313-db9a-496e-ac0e-74d4a0d2adb6.png)

   * Logout Dan Coba masuk kembali

          logout
          ssh username@ip-address

![9](https://user-images.githubusercontent.com/111742726/188687574-1d15ad10-3446-4966-824a-61363dd7c544.png)

## 5. install NVM dan Clone Repo

          nvm install 14
          git clone https://github.com/dumbwaysdev/dumbflix-frontend.git

![10](https://user-images.githubusercontent.com/111742726/188687804-e3528aa9-6c97-42eb-ae9a-b46705d6fb74.png)

   * Masuk ke folder kemudian install NPM

          cd dumbflix-frontend/
          npm install

# Menjalankan Applikasinya Dengan PM2

## 1. Install PM2

          npm install pm2 -g

![11](https://user-images.githubusercontent.com/111742726/188689214-0385d964-b4b7-484c-8c50-9d12cb5d181e.png)

## 2. Inisialisasi dan membuat Ecosystem

          pm2 init simple
          nano ecosystem.config.js

![12](https://user-images.githubusercontent.com/111742726/188689572-a1ed9ddc-2c9a-4acd-8c13-f4a165056ccc.png)

   * Ganti isi _script_ 

![13](https://user-images.githubusercontent.com/111742726/188689779-3bcff3dd-9310-41f6-b0b8-2e5fecd65359.png)

## 3. Menjalankan 

          pm2 start ecosystem.config.js

![14](https://user-images.githubusercontent.com/111742726/188690270-041377d6-ec90-4422-a6cc-95be6b8744d8.png)

## 4. Buka di browser menggunakan IP

![15](https://user-images.githubusercontent.com/111742726/188690536-979e46a5-ce18-46e0-b71c-6fc1054c3f9f.png)

# Reverse Proxy Cloudflare

## 1. Buat Kembali Server/ VM pada IDCH

![16](https://user-images.githubusercontent.com/111742726/188691161-41cc88f2-b22c-4d62-b62f-5dfc8bceabd7.png)

## 2. Masuk ke Dalam server 

          ssh username@ip-addres

![19](https://user-images.githubusercontent.com/111742726/188691658-c0e7596f-83c3-476a-a27e-f2ce718fe10d.png)

## 3. Kalian bisa juga terapkan SSH-key Seperti pada server sebelumnya 

![21](https://user-images.githubusercontent.com/111742726/188692176-e2b4bfdb-da10-4e25-9f21-ab62a9f3f175.png)
![20](https://user-images.githubusercontent.com/111742726/188692221-627c97e7-3b36-43c8-b586-8ee7d7b62cdb.png)
![22](https://user-images.githubusercontent.com/111742726/188692251-1fba0918-ab64-4083-a069-370c4f50091c.png)

## 4. Install dan Cek status Nginx

           sudo apt install nginx
           sudo systemctl status nginx

![23](https://user-images.githubusercontent.com/111742726/188693181-b27c0d51-6f98-40ba-b764-8ac5f81f964e.png)

## 5. Coba buka pada browser menggunakan IP

![24](https://user-images.githubusercontent.com/111742726/188693478-c09c1eca-b86f-4869-a384-b798c45a8ee4.png)

## 6. Login Dan buka dashboard Cloudflare

![25](https://user-images.githubusercontent.com/111742726/188695036-3f54e8d4-bcd7-42fc-9894-66e2b674ee53.png)

   * Pilih website yg tersedia

## 7. Membuat DNS

   * Klick bar DNS

   * pilih Add record

![v](https://user-images.githubusercontent.com/111742726/188695633-0ab02bd9-2572-48f7-8e93-bdf98484950f.png)

## 8. Setup Reverse Proxy

   * Masuk ke folder nginx

          cd /etc/nginx/

   * Buat Folder dan File Reverse Proxy

          sudo mkdir rp
          cd rp
          sudo nano reverse.conf

![26](https://user-images.githubusercontent.com/111742726/188696160-a5747717-dcbf-427d-945f-a9208a228b4a.png)

   * Isi file dengan Domain yg sudah kita buat Dan IP server App 

![27](https://user-images.githubusercontent.com/111742726/188696366-09c1993f-8687-4d54-90a8-1fbe6399cd2d.png)

   * Include ke Nginx

          cd ..
          sudo nano nginx.conf

![28](https://user-images.githubusercontent.com/111742726/188696556-604d0d82-f42e-42d7-bbd8-15c7220d9a71.png)

   * Cek syntax dan Restart nginx

          sudo nginx -t
          sudo systemctl restart nginx

![29](https://user-images.githubusercontent.com/111742726/188696713-42a7dfd2-4c88-4f57-9836-2899a11599ec.png)

## 9. Buka pada Browser Menggunakan Domain yang Sudah kita tentukan

![29 5](https://user-images.githubusercontent.com/111742726/188696843-c90c085d-cab9-40b5-9611-8d4ed393afbe.png)

        