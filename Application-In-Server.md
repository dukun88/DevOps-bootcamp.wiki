# Instalasi simple Application
## NodeJS
### 1. Instalasi NodeJS & ExpressJS

         `nvm install 16`

![Ubuntu 64-bit (3)-2022-08-25-15-49-57](https://user-images.githubusercontent.com/111742726/186670992-ca06c921-106c-4575-af75-b334a8de6c18.png)

         `npm init -y`

![Ubuntu 64-bit (3)-2022-08-25-15-52-08](https://user-images.githubusercontent.com/111742726/186671199-154dfc03-a76e-4aa4-b86d-be82934c6e45.png)

        `npm install express --save`

![Ubuntu 64-bit (3)-2022-08-25-15-52-43](https://user-images.githubusercontent.com/111742726/186671845-7ebe14a1-495d-40ba-971e-62c78f33e3bd.png)

### 2. Buat File Simple App

       `sudo nano index.js`

![Ubuntu 64-bit (3)-2022-08-25-15-58-48](https://user-images.githubusercontent.com/111742726/186672349-ae754150-45b7-4914-bbef-44964d60c9ca.png)

Jalankan dengan perintah

        `node index.js`

* buka di Browser dengan port yg disediakan 
       
![Screenshot 2022-08-25 160048](https://user-images.githubusercontent.com/111742726/186673123-12b3a8ae-3293-4880-ab24-bdc6f2ba2cf2.png)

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







