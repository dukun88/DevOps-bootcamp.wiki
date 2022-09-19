![image](https://user-images.githubusercontent.com/111742726/190313566-ca98159d-689f-4342-95b2-3559818499fd.png)

# Install Jenkins

## Install pada Linux/ Server

* Install Java
 
       sudo apt update
       sudo apt install openjdk-11-jre

* Install Jenkins 

        curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo tee \
        /usr/share/keyrings/jenkins-keyring.asc > /dev/null
        echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
        https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
        /etc/apt/sources.list.d/jenkins.list > /dev/null

        sudo apt-get update
        sudo apt-get install jenkins
       
## On Docker

### Install dengan Run

       docker run -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts-jdk11

* Lihat Log untuk mendapat admin password

       docker logs <idcontainersjenkins>

### Install dengan Compose

       sudo nano docker-compose.ymal

![1](https://user-images.githubusercontent.com/111742726/190335130-6042e139-6d5d-4673-9556-92fdefadb317.png)

* Lihat Log untuk mendapat admin password

       docker logs <idcontainersjenkins>

![image](https://user-images.githubusercontent.com/111742726/190450610-b2d6eea4-b298-4f87-ad54-eb5c46adb4ee.png)


# Setup Jenkins

* Buka jenkins pada browser dengan port 8080

* Masukan admin password

![image](https://user-images.githubusercontent.com/111742726/190450462-c6034f38-6c88-43b3-a7fd-e9d98caecd71.png)

* Pilih Costumize installisasi

![image](https://user-images.githubusercontent.com/111742726/190450811-15e12942-3a0d-44cd-b609-67f80d6f495d.png)

* Tunggu sampai Installasi selesai.

![image](https://user-images.githubusercontent.com/111742726/190451036-b9419306-49aa-4d07-8258-e4a14ce81835.png)

* Create admin user

![image](https://user-images.githubusercontent.com/111742726/190451186-e2ea6d33-d5b8-47d4-aa53-9f56de62a3ab.png)

* Masukan Ip

![image](https://user-images.githubusercontent.com/111742726/190451351-6069e0b0-f54a-48af-9c8f-3da3ced6313d.png)

* Dan proses setup berhasil dilakukan

## Install And manage Plug-in

* Masuk ke **Manage Jenkins >> Manage Plugin**

![01](https://user-images.githubusercontent.com/111742726/190454637-25e9c6e1-b3fa-4c45-a222-80aa4fd3cfd8.png)

* Cari Plugin Yg ingin kita install

![02](https://user-images.githubusercontent.com/111742726/190455022-5a2fe419-1666-42a6-b2bc-8642995950a0.png)

![03](https://user-images.githubusercontent.com/111742726/190455063-d023daa7-e67d-413f-88b1-f7993f8703cb.png)

## Setup SSH key Credentials

* Masuk ke **Manage Jenkins >> Manage Credentials**

![04](https://user-images.githubusercontent.com/111742726/190457110-e0e70417-ed91-40ac-84a0-5588e1a8eb92.png)

* **add credential**

* Isi dengan username dan key ssh private kalian

![045](https://user-images.githubusercontent.com/111742726/190460829-3751a70e-b034-4e6b-b16c-7877bca4ee02.png)

![05](https://user-images.githubusercontent.com/111742726/190460856-989721e7-c748-4f9f-ab75-2635927bdc02.png)

![046](https://user-images.githubusercontent.com/111742726/190460841-69311751-169a-47b1-826a-ccbd7cf6acd6.png)

# Membuat script

* Masuk Ke Server App

           ssh user@ip-serverapp

## Frontend
 
           cd <dirFrontend>
           sudo nano Jenkinsfile

![08](https://user-images.githubusercontent.com/111742726/190477548-2ab4c600-2566-4ed5-b3fa-d28834bb1cfd.png)

* Remote ke repo yg akan kita build dijenkins

           git remote set-url origin <url repo>
          
           git add .

           git commit -m "create jenkinsfile"

           git push origin master

![07](https://user-images.githubusercontent.com/111742726/190472939-62bf0567-bc2e-4473-9b7b-da272c252acf.png)

## Backend

           cd <dirBackend>
           sudo nano Jenkinsfile

![06](https://user-images.githubusercontent.com/111742726/190462201-1a2559d7-e57e-4c45-b724-eafffab4da92.png)

* Remote ke repo yg akan kita build dijenkins

           git remote set-url origin <url repo>
          
           git add .

           git commit -m "create jenkinsfile"

![07](https://user-images.githubusercontent.com/111742726/190472939-62bf0567-bc2e-4473-9b7b-da272c252acf.png)

# Buka Web jenkins 

 * Create a job **Masukan nama >> pilih Pipiline**

![2](https://user-images.githubusercontent.com/111742726/190477719-16b94692-a217-4620-86d4-44dde890c0cd.png)

 * Ceklist pada github hook

![3](https://user-images.githubusercontent.com/111742726/190478101-e56615fc-517d-4804-9bdd-33ead6fd78d6.png)

 * Definition pilih **pipeline script from SCM >> git**

![4](https://user-images.githubusercontent.com/111742726/190478552-f7372ad5-854b-429e-8a6d-ba1966452f07.png)

 * Save & Build now 

![6](https://user-images.githubusercontent.com/111742726/190478707-6496fe5f-10af-4a95-bc79-2278ac9dfde2.png)

 * Tunggu hingga proses build selesai

# Github Webhooks

 * Masuk kembali ke repo yg sudah dibuild pada jenkins

![10](https://user-images.githubusercontent.com/111742726/190949169-a85ed72d-b676-4c8e-8040-8eee9bf541f0.png)

 * Pergi ke **Setting > Webhooks > Add Webhooks**

![11](https://user-images.githubusercontent.com/111742726/190949305-66a928d2-3d67-4b94-8512-18e4a7c36f68.png)

 * Masukan url Jenkins Kalian pada Payload url

![12](https://user-images.githubusercontent.com/111742726/190949437-4e5bdc0c-8f21-449a-b0c0-22b2aa5b49de.png)

 * Add webhook dan coba Commit untuk memastikan webhook sudah berjalan 
        
    _Pastikan untuk reverse proxy domain terlebih dahulu_