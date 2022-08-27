# Aplikasi

![image](https://user-images.githubusercontent.com/111742726/187014118-dbda7ce0-fe8c-4603-927f-f8b3819fdbf2.png)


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

### 4. Konfig Localtunnel 

![7](https://user-images.githubusercontent.com/111742726/186723657-4176daba-b940-4920-beb5-c1e136855774.png)

* Buka dibrowser menggunakan url yg tersedia

![6](https://user-images.githubusercontent.com/111742726/186723800-0e59ecdb-f325-4a59-b2b3-312b8e7080d5.png)


***


## Python3

### 1. Instalasi pip python

         `python3 --version`

         `sudo apt install python3-pip`

![1](https://user-images.githubusercontent.com/111742726/186728298-6f71fe71-a1ca-48e8-8c1a-feea6beb07dd.png)
      
install Flask

          `pip install flask`
  
![2](https://user-images.githubusercontent.com/111742726/186728365-f86af492-ad87-4615-ab41-a4754272f8de.png)



### 2. Buat file Simple App

          `sudo nano app.py`

![3](https://user-images.githubusercontent.com/111742726/186728426-cbfb0669-7b72-411d-9fc5-42c53dbbe289.png)
    
Jalankan dengan perintah 

           `python3 app.py`

 * Buka di browser dengan port yg disediakan

![4](https://user-images.githubusercontent.com/111742726/186728503-40343d6f-5d7d-4688-a146-779f817a29c7.png)

### 3. Konfig PM2

           pm2 start app.py --name app --interpreter python3

![5](https://user-images.githubusercontent.com/111742726/186728586-df5eb976-a323-496b-affa-15cb217579d1.png)


### 4. Konfig Localtunnel

           lt --port 5000

![6](https://user-images.githubusercontent.com/111742726/186728638-748eb57e-1445-41da-834a-8b3e74e61887.png)

* BUka di browser dengan url yg di sediakan


![7](https://user-images.githubusercontent.com/111742726/186728727-4abca129-513a-43a0-b1a3-171fe5d8650f.png)

## Golang
### 1. Instalasi Golang.

           `wget https://golang.org/dl/go1.16.5.linux-amd64.tar.gz && sudo su`

           `rm -rf /usr/local/go && tar -C /usr/local -xzf go1.16.5.linux-amd64.tar.gz && exit`

![1](https://user-images.githubusercontent.com/111742726/186729844-d9cee624-3150-4bbf-baa8-5309626c55e5.png)

Masukan dan tambahkan path go pada bashrc

           `sudo nano .bashrc`
       
  "export PATH=$PATH:/usr/local/go/bin"
![2](https://user-images.githubusercontent.com/111742726/186730323-abed7711-f3d1-4803-8f01-1c746dd19270.png)


Cek version go

           `go version`
  
![3](https://user-images.githubusercontent.com/111742726/186730754-5868f2d9-cb25-468c-b7ba-f2b94669f009.png)
 

## 2. Buat file simple app

           `nano bolang.go`

![4](https://user-images.githubusercontent.com/111742726/186731097-15718ea9-7373-4d6f-85ce-5abfcfc7de27.png)

jalankan dengan perintah

           `go run bolang.go`

![5](https://user-images.githubusercontent.com/111742726/186731537-c317f10d-2f25-4cac-9374-f52faf262255.png)

atau build dengan perintah

           `go build bolang.go`
     
![6](https://user-images.githubusercontent.com/111742726/186731554-c8483a20-59b8-4661-9a8b-3c16a50e9125.png)

### 3. Konfigurasi PM2 

            pm2 start bolang.go

![7](https://user-images.githubusercontent.com/111742726/186731836-00aa323f-3e36-4fb6-8f0f-11340acecf67.png)




