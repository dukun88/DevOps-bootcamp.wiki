# 1. SSH key And USER

### Create SSH key
  
     ssh-keygen -C "name"

![1](https://user-images.githubusercontent.com/111742726/192947622-c0c564ef-cc14-4954-b1b5-392f401d0e0c.png)

### Create User and Copy SSH key to Server (Using Ansible)

* Create file

      touch user.yaml

* Edit

      - hosts : all
        vars:
          - username : masedo
          - katasandi : $1$OLwEnwVH$hawP0mAalHbrlqOWlT/gU1
        become: true
        tasks: 
           - name : "Create User"
             user :
                 name: "{{ username }}"
                 password: "{{ katasandi }}"
                 groups: sudo
                 shell: /bin/bash
                 system: no
                 createhome: yes
                 home: /home/masedo
           - name: Deploy SSH Key
             authorized_key: user={{username}}
                           key="{{ lookup('file', '/home/alfredo/Final_task/id_rsa.pub') }}"
                           state=present
           - name : Copy File key
             copy:
                src: /home/alfredo/Final_task/{{item}}
                dest: /home/{{username}}/.ssh/
             loop:
               - id_rsa.pub
               - id_rsa

           - name : "Remove Pass Authentication"
             lineinfile : 
               path : /etc/ssh/sshd_config
               regexp : '^PasswordAuthentication no'
               line : PasswordAuthentication yes

           - name : "sshd Reload"
             systemd :
               name: sshd
             state : reloaded

![2](https://user-images.githubusercontent.com/111742726/192948421-19ed7196-e827-4027-b683-fbf2b38fd752.png)

* Run ansible

          ansible-playbook user.yaml

## Installing Docker all server

* Buat file docker.yaml

          touch docker.yaml

* Edit 

          - hosts : all
            become : true
            tasks :
  
              - name: "install depedencies"
                apt: 
                  name: "{{ item }}"
                  state: latest
                  update_cache: yes
                loop:
                  - ca-certificates 
                  - curl 
                  - gnupg-agent
                  - lsb-release
  
              - name: "Add GPG key"
                apt_key:
                  url: https://download.docker.com/linux/ubuntu/gpg
                  state: present
  
              - name: "Add repo docker"
                apt_repository: 
                  repo: deb https://download.docker.com/linux/ubuntu focal stable
                  state: present

              - name: "install docker"
                apt: 
                  name: "{{ item }}"
                  state: latest
                  update_cache: yes
                loop:
                  - docker-ce 
                  - docker-ce-cli 
                  - containerd.io 
                  - docker-compose-plugin

             - name: Install Python Module
               apt:
                 name: python3-pip
  
             - name: Install Python Docker-Compose
               pip:
                 name: docker-compose 

             - name: "Create user grupmode"
               shell: usermod -aG docker masedo
               args:
                 executable: /bin/bash

             - name: "start docker service"
               service:
                 name: docker
                 state: started
                 enabled: yes
  
![1](https://user-images.githubusercontent.com/111742726/192955012-45a3b449-95a1-4ab7-8343-fa9c6b4676b8.png)

* Run with ansible

           ansible-playbook docker.yaml


# 2. Clone , Setup Database and Deploy App

### Clone, Remote, and Push 3 branch

           ssh user@ip_app
           git clone https://github.com/.....(frontend)
           git clone https://github.com/.....(Backend)
           git config --global user.name "username"
           git config --global user.email "email@ex.com"

![4](https://user-images.githubusercontent.com/111742726/192949439-1b461ac0-b045-4827-bafc-864e65bb411e.png)
           
           cd frontend 
           git remote set-url origin git@github.com/.....(frontend)
           git add .
           git commit -m "Development"
           git push origin Development

![5](https://user-images.githubusercontent.com/111742726/192950478-b6fd63c9-81dd-42cf-a085-5bf456b7b9b1.png)

           nano README.md

![6](https://user-images.githubusercontent.com/111742726/192950596-ddcaf8e5-2d4e-45dc-9b3a-727851093c88.png)

            git add .
            git commit -m "edit readme"
            git branch -M Stagging
            git push origin Stagging

![7](https://user-images.githubusercontent.com/111742726/192950830-8a2542b4-0120-48b8-ad11-4fe413ee087b.png)

            nano /config/config.js 

![8](https://user-images.githubusercontent.com/111742726/192953387-92fafd9e-f32d-41bd-95a8-aa8d604d134d.png)

            git add .
            git commit -m "edit Backend URL"
            git branch -M Production
            git push origin Production

![9](https://user-images.githubusercontent.com/111742726/192953541-764363b9-5e92-4dba-84d4-c43e9f956f18.png)

**Lakukan hal yg sama pada backend repo**

### Deploying Frontend

* Build App

             cd frontend
             curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash
             exec bash
             nvm install 14

![16 5](https://user-images.githubusercontent.com/111742726/192955834-ef0b1fa8-6e3f-4189-a7aa-88852298329f.png)

             npm install 
     
![16 55](https://user-images.githubusercontent.com/111742726/192955966-e5a80b1f-ea4a-47dd-9877-219661507ffa.png)

             npm run build

![16 555](https://user-images.githubusercontent.com/111742726/192956037-fad4988b-4769-4cbb-b952-3f506bdff048.png)

* Create Dockerfile
 
             nano Dockerfile

![16 5555](https://user-images.githubusercontent.com/111742726/192956299-3a8faa26-81e5-4b18-b578-55d348332de2.png)

* Create Dokcercompose 

             sudo nano fe.yml

![16 53](https://user-images.githubusercontent.com/111742726/192956503-b6481fbb-8054-499c-9393-7ad7ef32e774.png)

* Run Docker compose

             docker compose -f fe.yml up -d

![16 533](https://user-images.githubusercontent.com/111742726/192956800-0b3fbdb2-efe8-4288-a30b-00f13a662298.png)

### Setup Database And Deploy Backend (Using ansible)

* Create Docker compose for Backend

             touch docker-compose.yaml

* Edit docker-compose

             version : '3.8'

             services:

               backend:
                  build: ./literature-backend
                  container_name : backend
                  restart: always
                  stdin_open : true
                  ports:
                   - 5000:5000

![4](https://user-images.githubusercontent.com/111742726/192958308-96ecb725-8960-42e3-aed7-c090a652bacf.png)

* Create Docker compose for database

             touch database.yml

* Edit database

              version : '3.8'

              services :

                postgres:
                  image: postgres:14.1-alpine
                  container_name: postgres
                  restart: always
                  ports:
                    - 5432:5432
                  volumes:
                    - ./postgres:/var/lib/postgresql/data
                  environment:
                    POSTGRES_USER: masedo
                    POSTGRES_PASSWORD: admin123
                    POSTGRES_DB: literature

![3](https://user-images.githubusercontent.com/111742726/192958296-a0a84678-d5c5-43ca-ae97-3df1548961b1.png)

* Create file Ansible

              touch deploy.yaml

* Edit deploy.yaml

              - hosts : app
                vars :
                  username : masedo
                  compfile : docker-compose.yaml
                  database : database.yml
                become : true
                tasks :
   
                  - name: Create Dockerfile Backend
                    file:
                      path: /home/{{username}}/literature-backend/Dockerfile
                      state: touch

                  - name : Edit Dockerfile Backend
                    blockinfile :
                      path : /home/{{username}}/literature-backend/Dockerfile
                      block : |
                        FROM node:10-alpine
                        WORKDIR /home/root/
                        ENV NODE_ENV=production
                        ENV DATABASE_URL=postgres://masedo:admin123@103.181.142.234:5432/literature
                        COPY . .
                        RUN npm install && npm install -g nodemon
                        RUN npm install sequelize-cli -g
                        RUN npx sequelize db:migrate
                        EXPOSE 5000
                        CMD ["nodemon", "server.js"]

                 - name : Copy Compose File
                   copy :
                     src: ~/Final_task/{{item}}
                     dest: /home/{{username}}/
                   loop:
                     - "{{database}}"
                     - "{{compfile}}"

                 - name: Building Database
                   docker_compose :
                      project_src: /home/{{username}}/
                      files: "{{database}}"
                      state: present 
         
                 - name: Building Backend
                   docker_compose :
                     project_src: /home/{{username}}/
                     files: "{{compfile}}"
                     state: present 

              handlers:
                 - name: restart Docker 
                   service:
                     name: Docker
                     state: restarted
                    enabled: yes

![5](https://user-images.githubusercontent.com/111742726/192959357-f7ab55f4-cf97-4fae-ac1f-05ce21dee6a1.png)

* Run Ansible

              ansible-playbook deploy.yaml

* Check Container on server

              ssh user@ip_app
              docker ps

![21](https://user-images.githubusercontent.com/111742726/192959831-f2d6d2f2-8865-4080-a3ab-ae30be420aaa.png)


* Lets Try open on browser

  _**Frontend**: ip:3000_
  _**Backend**: ip:5000_

![22](https://user-images.githubusercontent.com/111742726/192960140-58520934-e5ef-4a49-9cf1-9dd73132d3ee.png)
![23](https://user-images.githubusercontent.com/111742726/192960151-35c2dea8-2f87-4655-9512-6fbf0230f6e7.png)


# 3. Installing Jenkins and Monitoring (Using Ansible)

* **Create Docker composer**

          touch jenmon-compose.yaml

* Edit Jenmon-compose

          version: '3.8'

          volumes: 
             prometheus-data: {}
             grafana-data: {}

          services:

            jenkins:
              image: jenkins/jenkins:lts-jdk11
              restart: unless-stopped
              privileged: true
              user: root
              ports:
                - 8080:8080
              container_name: jenkins
              volumes:
                - ./jenkins:/var/jenkins_home
        
             prometheus:
               image: prom/prometheus:latest
               ports:
                - 9090:9090
               restart: unless-stopped
               volumes:
                - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
                - ./web.yml:/etc/prometheus/web.yml
               command:  --config.file=/etc/prometheus/prometheus.yml --web.config.file=/etc/prometheus/web.yml

             grafana:
               image: grafana/grafana:latest
               ports:
                - 3000:3000
               restart: unless-stopped
               volumes:
                - grafana-data:/var/lib/grafana

![6](https://user-images.githubusercontent.com/111742726/192962321-6f60f1e2-bb18-488e-ac25-d2ff76fc29f3.png)

### Creating file config prometheus**

          touch prometheus.yml

* Edit prometheus

           global:
             scrape_interval: 15s
             scrape_timeout: 10s

            scrape_configs:
             - job_name: Server CICD
               scrape_interval: 15s
               scrape_timeout: 10s
               static_configs:
                - targets: ['103.186.0.159:9100', '103.186.0.159:8000']

             - job_name: Server App
               scrape_interval: 15s
               scrape_timeout: 10s
               static_configs:
                - targets: ['103.181.142.234:9100', '103.181.142.234:8000']

             - job_name: Web Server
               scrape_interval: 15s
               scrape_timeout: 10s 
               static_configs:
                - targets: ['103.63.25.119:9100', '103.63.25.119:8000']

![7](https://user-images.githubusercontent.com/111742726/192963611-3e7a136a-1908-4662-8da9-d05f239d9841.png)

### Create Prometheus Auth Config**

          sudo apt install python3-bcrypt -y
          touch gen-pass.py
            
* Edit gen-pass

          import getpass
          import bcrypt

          password = getpass.getpass("password: ")
          hashed_password = bcrypt.hashpw(password.encode("utf-8"), bcrypt.gensalt())
          print(hashed_password.decode())

* Run python bcrypt, enter password and copy

          python3 gen-pass.py
 
* Create Auth config file

          touch web.yml 

* Edit file web

          basic_auth_users:
            admin: <encrypt_pass>

![8](https://user-images.githubusercontent.com/111742726/192966513-c541a87c-dc06-49f8-a826-c2710f78dc25.png)

* **Create Ansible file**

          touch jenmon.yaml

* Edit jenmon

          - hosts: cicd
            become: true
            vars: 
              - compfile: jenmon-compose.yaml
              - username: masedo
            tasks: 
             - name: "Copy File Compose"
               copy:
                 src: ~/Final_task/{{compfile}}
                 dest: /home/{{username}}/{{compfile}}

             - name: "Copy Config Prometheus"
               copy:
                 src: ~/Final_task/{{item}}
                 dest: /home/{{username}}/
               loop:
                 - prometheus.yml
                 - web.yml

             - name: "Build Monitoring app"
               docker_compose:
                 project_src: /home/{{username}}/
                 files: "{{compfile}}"
                 state: present 
           
           handlers:
             - name: "restart docker"
               service:
                 name: docker
                 state: restarted 

![9](https://user-images.githubusercontent.com/111742726/192967831-683d9d84-77a5-4972-aed7-52199a4dd6e5.png)
   
* Run Ansible playbook

          ansible-playbook jenmon.yaml

### Installing Exporter to all server

* Create compose file

          touch exporter.yml

* Edit exporter

          version: '3.8'

          services:

             node-exporter:
               image: prom/node-exporter:latest
               container_name: node_exporter
               restart: unless-stopped
               ports:
                - 9100:9100
        
             cadvisor:
               image: gcr.io/cadvisor/cadvisor:latest
               container_name: cadvisor
               ports:
                - 8000:8080
               volumes:
                - /:/rootfs:ro
                - /var/run:/var/run:rw
                - /sys:/sys:ro
                - /var/lib/docker/:/var/lib/docker:ro

![10](https://user-images.githubusercontent.com/111742726/192969081-4c5f6ade-eedb-4dc0-8d6d-ab72dcef8518.png)

* Create Ansible file

         touch export.yml

* Edit export
      
         - hosts: all
           become: true
           vars: 
             - compfile: exporter.yml
             - username: masedo
           tasks: 
             - name: "Copy File Compose"
               copy:
                 src: ~/Final_task/{{compfile}}
                 dest: /home/{{username}}/{{compfile}}
 
             - name: "Build Exporter"
               docker_compose:
                 project_src: /home/{{username}}/
                 files: "{{compfile}}"
                 state: present 
           
           handlers:
             - name: "restart docker"
               service:
                 name: docker
                 state: restarted 

![Uploading 11.png…]()

* Run Ansible

          ansible-playbook export.yml

# 4. Reverse Proxy and SSL Certificate (Using ansible)

* Set up Domain for Reverse Proxy

![12](https://user-images.githubusercontent.com/111742726/192974917-ed00d2ca-b697-4e45-9af1-2d0b67ac40dd.png)

* Create Ansible file
 
         touch nginx.yaml

* Edit nginx

          - hosts: webserver
            become: true
            vars:
              - ipapp: 103.181.142.234
              - ipapp2: 103.186.0.159
           tasks:
             - name: "apt-get update"
               apt:
                 update_cache: yes

             - name: "install nginx"
               apt:
                  name: ['nginx']
                  state: latest

             - name: "start nginx service"
               service:
                 name: nginx
                 state: started
                 enabled: yes

             - name: Create file Conf
               file:
                 path: /etc/nginx/sites-enabled/{{item}}.conf
                 state: touch
               loop:
                 - prometheus
                 - grafana
                 - frontend
                 - backend
                 - jenkins

             - name: Edit File conf 
               blockinfile:
                 path: /etc/nginx/sites-enabled/{{item.name}}.conf
                 marker: ""
                 block: |
                   server {
                            server_name {{item.dom}};          
            
                            location / {
                                   proxy_pass http://{{ipapp}}:{{item.port}};
                            }
                   } 
               loop:
                 - { name: frontend, dom: alfredo.studentdumbways.my.id , port: 3000 }
                 - { name: backend , dom: api.alfredo.studentdumbways.my.id , port: 5000 }

             - name: Edit File conf 
               blockinfile:
                 path: /etc/nginx/sites-enabled/{{item.name}}.conf
                 marker: ""
                 block: |
                   server {
                           server_name {{item.dom}};          
          
                            location / {
                                     proxy_pass http://{{ipapp2}}:{{item.port}};
                            }
                    } 
                 loop:
                   - { name: prometheus , dom: prom.alfredo.studentdumbways.my.id , port: 9090 }
                   - { name: grafana , dom: dashboard.alfredo.studentdumbways.my.id , port: 3000 }
                   - { name: jenkins , dom: cicd.alfredo.studentdumbways.my.id , port: 8080 }
    
                - name: Restarting nginx 
                  service:
                    name: nginx
                    state: restarted
                    enabled: yes
    
                - name: Install Python Module
                  apt:
                    name: python3-pip
    
                - name: install certbot
                  pip: 
                    name:
                     - certbot
                     - certbot-nginx
                    executable: pip3

               - name: Register certbot
                 shell: |
                    certbot -n register --agree-tos --email obloalfredo88@gmail.com
                    touch /etc/letsencrypt/.registered
                 args:
                    creates: /etc/letsencrypt/.registered

               - name: Generate Certificate 
                 command: '/usr/local/bin/certbot -n --nginx -d {{item}}'
                 args:
                    creates: '/etc/letsencrypt/live/{{item}}'
                 loop:
                   - alfredo.studentdumbways.my.id
                   - api.alfredo.studentdumbways.my.id
                   - prom.alfredo.studentdumbways.my.id 
                   - dashboard.alfredo.studentdumbways.my.id

                - name: Restarting nginx 
                  service:
                    name: nginx
                    state: restarted
                    enabled: yes

![13](https://user-images.githubusercontent.com/111742726/192977157-be94c6ba-5db8-4754-928b-316d5da0011b.png)

* Run Ansible

          ansibli-playbook nginx.yaml

### SSL Certificate with DNS plugin

* Set up Global API key

  **Appearance > API Tokens > Global API key _view_**
 
![43](https://user-images.githubusercontent.com/111742726/192979079-0b9c48f0-38a8-4d74-aa06-96c2b0e691ae.png)

_copy api key_

* Install certbot plugin

          ssh user@ip_webserver
          sudo snap install certbot-dns-cloudflare
          mkdir .secrets
          cd .secrets/
          sudo nano cloudflare.ini

* Paste in File cloudflare.ini

          dns_cloudflare_email = "emai@exa.com"
          dns_cloudflare_api_key = "<pasteapikey>"

![44](https://user-images.githubusercontent.com/111742726/192979902-d0d01de8-5a64-4fa5-a636-460d3266087d.png)

* Get Certificate

          sudo certbot certonly --dns-cloudflare --dns-cloudflare-credentials ~/.secrets/cloudflare.ini -d example.com 

![45](https://user-images.githubusercontent.com/111742726/192980443-75cee436-55f3-44c7-98d6-10ff9629ab56.png)

* Install Certificate

           sudo certbot 

![46](https://user-images.githubusercontent.com/111742726/192980871-0beb57b6-4476-49cd-af1b-aaff8839d799.png)

_Choose 1 to use the certificate_

## Loadbalancing Frontend & Backend

* Edit nginx conf For frontend

            sudo nano /etc/nginx/sites-enabled/frontend.conf

![41](https://user-images.githubusercontent.com/111742726/192981864-029c863c-ad4a-4568-aec7-0653b664f088.png)

* Edit nginx conf For backend

            sudo nano /etc/nginx/sites-enabled/frontend.conf

![42](https://user-images.githubusercontent.com/111742726/192982025-4e62d191-acc2-4740-a3c4-7b1790400841.png)

_Use different name upstream_

* Check sintax and restart Nginx

             sudo nginx -t
             sudo systemctl restart nginx
             sudo systemctl status nginx

* Try to Open Website in Browser

  [Frontend](alfredo.studentdumbways.my.id)
  [Backend](api.alfredo.studentdumbways.my.id)
  [Prometeus](prom.alfredo.studentdumbways.my.id)
  [Grafana](dashboard.alfredo.studentdumbways.my.id)
  [Jenkins](cicd.alfredo.studentdumbways.my.id)

# 5. UFW for all Server (Using Ansible)

* Create file ansible 

             touch ufw.yml

* Edif file ufw

             - hosts: webserver
               become: true
               tasks:

                 - name: "UFW port Webserver"
                   ufw:
                     rule: allow
                     port: "{{item}}"
                   loop: 
                     - 80
                     - 443
                     - 9100
                     - 8080
                 - name: Reload UFW
                   ufw:
                     state: reloaded

            - hosts: app
              become: true
              tasks:

                - name: UFW port Appserver
                  ufw:
                    rule: allow
                    port: "{{item}}"
                    proto: tcp
                  loop: 
                    - 443
                    - 3000
                    - 5000
                    - 5432
                    - 9100
                    - 8080
 
                 - name: Reload UFW
                   ufw:
                   state: reloaded

              - hosts: cicd
                become: true
                tasks:    
                  - name: UFW port CICD
                    ufw:
                      rule: allow
                      port: "{{item}}"
                      loop: 
                        - 3000
                        - 8080
                        - 9090
                        - 9100
                        - 8000
 
                  - name: Reload UFW
                    ufw:
                     state: reloaded

![14](https://user-images.githubusercontent.com/111742726/192993675-f1086db3-5946-480b-8efc-49c5381551fa.png)

* Run Ansible playbook

             ansible-playbook ufw.yml

# 6.Setup Jenkins

* Open Jenkins on browser

![15](https://user-images.githubusercontent.com/111742726/192995681-0a6aff30-3bc5-47e2-a128-82fa14f447ec.png)

_Copy administrator password_

* Select installation mode

![27](https://user-images.githubusercontent.com/111742726/192996914-8835a948-9b19-48d3-b3ce-ee62f5f1aa19.png)

* Wait for the installation

![28](https://user-images.githubusercontent.com/111742726/192997200-f503472f-a208-4a9a-8ae1-ec647815dae2.png)

* Create user admin

![29](https://user-images.githubusercontent.com/111742726/192997446-f5feb143-0854-415f-a34f-792b7f8a9e68.png)

* Set URL jenkins

![30](https://user-images.githubusercontent.com/111742726/192997749-a6f54ae4-a01b-4646-bdc6-fd2a8dc2024f.png)

### Manage Plugin

* **Manage Jenkins > Manage Plugins**

![31](https://user-images.githubusercontent.com/111742726/192998232-2db0dafe-9a62-48a8-bbb0-afcdfc315896.png)

* Choose plugin

![32](https://user-images.githubusercontent.com/111742726/192998479-8bba2eab-90d4-470d-af51-11d330e354a6.png)

* Wait process plugin installation

![33](https://user-images.githubusercontent.com/111742726/192998704-9c6581e3-8af4-4ec2-90bf-c39db5afb6c5.png)

### Add Credentials

* **Manage Jenkins > Credentials**

![34](https://user-images.githubusercontent.com/111742726/192999190-ef1f6509-e71c-44f7-a836-c8052956cba8.png)

* Copy private key 

![35](https://user-images.githubusercontent.com/111742726/192999312-90a8eda8-7268-4038-94e3-a4d9ec6995ab.png)

* Enter user data

![36](https://user-images.githubusercontent.com/111742726/192999779-b8436fa8-18fa-4410-be6d-a7fefc98543c.png)

### Deployment Backend app Using pipeline

* Login to docker

         docker login

* Create jenkinsfile
           
          cd backendo
          nano Jenkinsfile

![47](https://user-images.githubusercontent.com/111742726/193000363-5ccda9dd-d145-4184-b493-a55472c3d5ac.png)

* Commit and Push to repository

          git add .
          git commit -m "Add Jenkisfile"
          git push origin Production

![48](https://user-images.githubusercontent.com/111742726/193000672-e184858a-0c59-4c67-9ba5-0bf8fc00e02a.png)

* Add job/ Add item in Jenkins app
  
![50](https://user-images.githubusercontent.com/111742726/193000843-ebd5fd60-4066-47d3-8f36-0c0e16658c0b.png)

* Config pipeline 

![51](https://user-images.githubusercontent.com/111742726/193000969-0e15775d-dfa6-44ae-bc48-f32a3722332f.png)

* Click Build now

![53](https://user-images.githubusercontent.com/111742726/193001747-42d71d29-3a27-483a-8b6d-96877fb166e0.png)

* Add Webhook **Setting > webhook > Add webhook**

![52](https://user-images.githubusercontent.com/111742726/193002078-25f629e8-acac-458d-ae9c-d4eb9f033d9c.png)

### Deployment Frontend App Using Publish Over SSH

* Install plugin Publish Over SSH

![54](https://user-images.githubusercontent.com/111742726/193022026-8220647c-1c5f-4e5a-bf83-522d059ec793.png)

* Wait until plugin installed

![55](https://user-images.githubusercontent.com/111742726/193022083-f379ca46-9d97-43f5-b79d-4424a4b7767d.png)

* Config Plugin **Manage Jenkins > Configure System**

![53 1](https://user-images.githubusercontent.com/111742726/193023534-4ef0f8ce-9778-494c-95b0-5e90c10ad0a2.png)
![53 11](https://user-images.githubusercontent.com/111742726/193023794-be51a0c7-561d-4ab6-8073-63c4c248a908.png)

* **New item** Select Freestyle Project
 
![16](https://user-images.githubusercontent.com/111742726/193022341-2b631c0f-6e15-415c-b8c1-d2fdb28b9469.png)

* Select git on Source Code Management and add Url Repo

![17](https://user-images.githubusercontent.com/111742726/193023934-03c1bd95-2ee9-427e-91c2-c8555c6d9fe5.png)

* Select Send build artifacts over SSH on Post-Build Actions

![57](https://user-images.githubusercontent.com/111742726/193030977-ce8f21a4-423d-4b76-99c6-94db45b319ea.png)

* Click Build now 

* Add Webhook on Github

![20](https://user-images.githubusercontent.com/111742726/193034356-28766f4e-e127-4a1e-ba21-1e0ca0fc791b.png)

# 7. Setup Monitoring

* Check Metrics on Promotheus

![21](https://user-images.githubusercontent.com/111742726/193035031-3d8f9d1f-3421-4471-97c2-a44ca7e432a5.png)

* Open Dashboard Grafana and Config data source

    **Configuration > Add Data source > Prometheus**

![22](https://user-images.githubusercontent.com/111742726/193036044-628eb9fe-588a-4489-a852-31277122246d.png)

* Config with URL and Auth

![23](https://user-images.githubusercontent.com/111742726/193036015-c03e84a6-4805-4594-92cd-bc5ec3813774.png)

_Save and test_
