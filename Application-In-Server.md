# Instalasi simple Application
## NodeJS
### 1. Instalasi NodeJS & ExpressJS

         `nvm install 16`

![Ubuntu 64-bit (3)-2022-08-25-15-49-57](https://user-images.githubusercontent.com/111742726/186670992-ca06c921-106c-4575-af75-b334a8de6c18.png)

        `npm init -y`

        `npm install express --save`

![1](https://user-images.githubusercontent.com/111742726/186721828-832b4a92-0c1b-45d1-9fb2-1c6686beb2a4.png)

### 2. Buat File Simple App

       `sudo nano index.js`

![2](https://user-images.githubusercontent.com/111742726/186721915-76a55f2f-405a-42e6-b813-e195261da3ba.png)

Jalankan dengan perintah

        `node index.js`

* buka di Browser dengan port yg disediakan 

![3](https://user-images.githubusercontent.com/111742726/186722012-a97f356e-2afe-4d13-b9b1-f96938a9fd2f.png)
       
### 3. Konfigurasi PM2
      
install PM2
        
         npm install pm2@latest -g

![4](https://user-images.githubusercontent.com/111742726/186722672-b0e6648c-82b5-4615-89d4-9a8a6a75472a.png)

Start PM2

         pm2 start index.js

![5](https://user-images.githubusercontent.com/111742726/186723104-1d48cd7e-835b-4462-977e-c82b893568a1.png)

## 4. Konfig Localtunnel 

![7](https://user-images.githubusercontent.com/111742726/186723657-4176daba-b940-4920-beb5-c1e136855774.png)

* Buka dibrowser menggunakan url yg tersedia

![6](https://user-images.githubusercontent.com/111742726/186723800-0e59ecdb-f325-4a59-b2b3-312b8e7080d5.png)


***


## Python3

### 1. Instalasi pip python

         `python3 --version`

         `sudo apt install python3-pip`

![Ubuntu 64-bit (3)-2022-08-25-16-20-34](https://user-images.githubusercontent.com/111742726/186674676-c7912777-2a84-4150-a1ad-5e795e55735f.png)
      
install Flask

          `pip install flask`
  
![Ubuntu 64-bit (3)-2022-08-25-16-23-04](https://user-images.githubusercontent.com/111742726/186675251-f92cd6f9-136c-4fbd-ac38-28ae83b91ebd.png)

### 2. Buat file Simple App

          `sudo nano index.py`

![Ubuntu 64-bit (3)-2022-08-25-16-27-29](https://user-images.githubusercontent.com/111742726/186675720-498e1101-c35e-4767-872a-cafa399d0a74.png)
    
Jalankan dengan perintah 

           `python3 index.py`

![Ubuntu 64-bit (3)-2022-08-25-16-28-26](https://user-images.githubusercontent.com/111742726/186676068-f73077af-cdd4-461b-95a5-ae275421f431.png)

 * Buka di browser dengan port yg disediakan

## Golang
### 1. Instalasi Golang.

           `wget https://golang.org/dl/go1.16.5.linux-amd64.tar.gz && sudo su`

![Ubuntu 64-bit (3)-2022-08-25-16-06-12](https://user-images.githubusercontent.com/111742726/186677333-b290bd82-0de4-4a73-88c4-6ae9a1fd1e10.png)

           `rm -rf /usr/local/go && tar -C /usr/local -xzf go1.16.5.linux-amd64.tar.gz && exit`

![Ubuntu 64-bit (3)-2022-08-25-16-06-12](https://user-images.githubusercontent.com/111742726/186676979-2e65d93a-ae86-4507-8a68-1a51e6e4ea82.png)

Masukan dan tambahkan path go pada bashrc

           `sudo nano bashrc`
       
  "export PATH=$PATH:/usr/local/go/bin"

![Ubuntu 64-bit (3)-2022-08-25-16-07-57](https://user-images.githubusercontent.com/111742726/186678407-b1e1f709-ce51-44bf-9882-d8a7738e1141.png)

Cek version go

           `go version`
   
![Ubuntu 64-bit (3)-2022-08-25-16-11-11](https://user-images.githubusercontent.com/111742726/186678847-1430c9a9-56f6-43a5-9590-9a48d36ae614.png)

## 2. Buat file simple app

           `nano index.go`

![Ubuntu 64-bit (3)-2022-08-25-16-14-26](https://user-images.githubusercontent.com/111742726/186679072-035052cd-6578-42d3-b8a1-e61d652f647c.png)

jalankan dengan perintah

           `go run index.go`

![Ubuntu 64-bit (3)-2022-08-25-16-14-50](https://user-images.githubusercontent.com/111742726/186679388-4c2637ac-0d64-4088-b3d9-bd1356e8ed72.png)

atau build dengan perintah

           `go build index.go`     

![Ubuntu 64-bit (3)-2022-08-25-16-16-01](https://user-images.githubusercontent.com/111742726/186679685-285c2e5f-a639-4a78-9c9a-13fd971b6039.png)







