# Computer network
* Client-Server
<img width="411" alt="image" src="https://user-images.githubusercontent.com/111742726/187013697-a38896c2-58e7-44ef-bc84-71058890a178.png">

* Peer-peer

<img width="294" alt="image" src="https://user-images.githubusercontent.com/111742726/187013700-ee41a9e0-1345-4077-a0c1-f062032b9645.png">

# Shell linux

[Linux Command Shell](https://www.javatpoint.com/linux-commands)

# Mengganti IP, Menginstal Web Server Aphace2 dan konfgurasi localtunnel.
## Mengganti IP
 * Masuk ke server yang sudah kita buat
   
 * Cek ip 

        `ip a`

![Ubuntu 64-bit (3)-2022-08-25-15-13-28](https://user-images.githubusercontent.com/111742726/186658441-1b821332-fbdd-46b4-84c4-834976e8ad6c.png)

 * Siapkan Ip yang Baru
  _Contoh:_

         `Ip Address : 192.168.100.21
          Netmask : 255.255.255.0
          Gateway : 192.168.100.1`

 * edit netplan config

          `sudo nano /etc/netplan/00-installer-config.ymal`

![Ubuntu 64-bit (3)-2022-08-25-15-17-20](https://user-images.githubusercontent.com/111742726/186659234-2101047b-5054-4b10-8f50-28b813a11931.png)
  
 exit dan save.

* Cek ping untuk cek koneksi

          `ping google.com`

![Ubuntu 64-bit (3)-2022-08-25-15-18-08](https://user-images.githubusercontent.com/111742726/186659664-43b7f9de-10f8-4c09-a7e0-1bb77078785d.png)
  
## Menginstall Web server Apache2

          `sudo apt install apache2`

![Ubuntu 64-bit (3)-2022-08-25-15-27-27](https://user-images.githubusercontent.com/111742726/186662482-22cb4588-59c8-4c58-a6ed-f1d55e0ea9e0.png)

 * Cek status Apache2

          `sudo systemctl status apache2`

![Ubuntu 64-bit (3)-2022-08-25-15-28-42](https://user-images.githubusercontent.com/111742726/186662859-4a79cec7-e498-4a34-8029-0bbd464a548a.png)

 * Buka dibrowser menggunakan IP server 
  _Contoh:_  http://192.168.100.21

![Screenshot 2022-08-25 153937](https://user-images.githubusercontent.com/111742726/186663259-cc9dc51b-dbe2-4095-896a-5b4e206b0ad1.png)

## Konfigurai Localtunnel pada Apache2

 * instalisasi localtunnel

          `sudo apt install curl`

![Ubuntu 64-bit (3)-2022-08-25-15-19-43](https://user-images.githubusercontent.com/111742726/186664288-00e16d50-ae7d-4217-a960-d2e7310d4cb4.png)

          `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash`

![Ubuntu 64-bit (3)-2022-08-25-15-22-14](https://user-images.githubusercontent.com/111742726/186664542-be63f4c9-1781-4aaf-a471-6dfd25c2a952.png)

          `exec bash`
          
          `nvm install 14`

![Ubuntu 64-bit (3)-2022-08-25-15-22-47](https://user-images.githubusercontent.com/111742726/186665386-63d96120-31e5-4d7e-982c-cda99866d2ab.png)

          `npm install -g localtunnel`

![Ubuntu 64-bit (3)-2022-08-25-15-23-41](https://user-images.githubusercontent.com/111742726/186665632-07f40ccf-0163-4c06-8bee-3f8562116d4b.png)

 * Konfigurasi ke port apache2 

![Ubuntu 64-bit (3)-2022-08-25-15-44-14](https://user-images.githubusercontent.com/111742726/186665962-b74d7c6d-4492-4432-8110-a1ce4fda4879.png)

 * Buka dibrowser menggunakan alamat web yg disediakan

![Screenshot 2022-08-25 154445](https://user-images.githubusercontent.com/111742726/186666585-66bc2eb7-2aae-4ee4-8c11-6a71e1dc3805.png)
  
   "clik to continue"

![Screenshot 2022-08-25 154530](https://user-images.githubusercontent.com/111742726/186666743-052b2684-d0ff-4ace-8d64-f69e51f1c6db.png)

 
