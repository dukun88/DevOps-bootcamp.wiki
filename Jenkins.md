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
       
## Install di Docker

       docker run -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts-jdk11

* Lihat Log untuk mendapat admin password

       docker logs <idcontainersjenkins>

# Setup Jenkins

* Buka jenkins pada browser dengan port 50000

