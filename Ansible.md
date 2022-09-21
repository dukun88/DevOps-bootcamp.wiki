<img width="600" alt="d" src="https://user-images.githubusercontent.com/111742726/191179512-b8c78e68-75fc-49f8-8183-68fb1cde92ee.png">

# Cara Kerja

![image](https://user-images.githubusercontent.com/111742726/191179551-472bb71a-0149-4d3f-9d70-412b11766f31.png)

# Installasi

## Python3

* Cek pip python 3

      python3 -m pip -V

* Jika respon **/usr/bin/python3: No module named pip** Maka lakukan perintah

      curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
      python3 get-pip.py --user

![1](https://user-images.githubusercontent.com/111742726/191180641-f4feea37-195c-41ec-a3d7-f088af523e9f.png)

* Install ansible

      python3 -m pip install --user ansible

![2](https://user-images.githubusercontent.com/111742726/191181830-03c4ed87-48fa-4f50-b500-fa5a91817cf6.png)

* Cek dengan perintah

      python3 -m pip show ansible

![3](https://user-images.githubusercontent.com/111742726/191181876-a4912363-c290-4a19-9a7e-b7512feea2a3.png)

## Ubuntu OS

* Install Software Property

      sudo apt update
      sudo apt install software-properties-common

![4](https://user-images.githubusercontent.com/111742726/191182773-6d623cc3-3a38-4d08-b4f8-6499f0158d0d.png)

* Add Repo and install Ansible 
      
      sudo add-apt-repository --yes --update ppa:ansible/ansible
      sudo apt install ansible

![5](https://user-images.githubusercontent.com/111742726/191183133-6298efa6-02cc-418d-8702-c89ae03b8506.png)
 
* Cek version

      ansible --version

![6](https://user-images.githubusercontent.com/111742726/191183668-19e34c10-9809-4e05-8940-b1214290c1fc.png)

# Project Ansible

* Buat folder project

       mkdir OhAnsible
       cd OhAnsible

* Buat file config dan Inventory untuk Ansible

       touch ansible.cfg
       touch Tampungan

* Masukan Ip pada File inventory dan include dalam ansible.cfg

![7](https://user-images.githubusercontent.com/111742726/191194608-850af59d-2468-4e26-87e3-48fd380b6e64.png)

* Setting SSH dan Coba Ping

       ssh-copy-id user@ipApp

       ansible all -m ping

![8](https://user-images.githubusercontent.com/111742726/191195632-545d0025-1840-439f-9445-79bd421c5774.png)

## Membuat user 

* Buat file User.yaml

![9](https://user-images.githubusercontent.com/111742726/191204357-26844340-6350-4d6b-9f1a-87912e42ca51.png)

* Jalankan dengan Playbook

          ansible-playbook user.yaml

![10](https://user-images.githubusercontent.com/111742726/191204718-71905536-700c-463c-af68-2f320aadad37.png)

* Coba Masuk dengan user tersebut

![11](https://user-images.githubusercontent.com/111742726/191205207-84d4ce1f-018f-4253-8eb9-814a2cc00e1c.png)

* Tambahkan User Tersebut pada file inventory kita

![12](https://user-images.githubusercontent.com/111742726/191216540-41de0245-e3b1-4462-a077-7083adca1286.png)

## install nginx and Docker

* Buat file yaml

        touch nginx-docker.yaml

![13](https://user-images.githubusercontent.com/111742726/191280345-f7ec568c-1ff2-4667-8990-87237520c22b.png)
![13 2](https://user-images.githubusercontent.com/111742726/191280390-3bbc8b90-f2a1-440b-9489-1a6d75c2d998.png)


* Jalankan dengan ansible playbook

        ansible-playbook nginx-docker.yaml

![14](https://user-images.githubusercontent.com/111742726/191216680-2ae95671-27bc-4935-b005-bf8c9aee9c95.png)

* Coba cek versi nginx dan docker pada server 

        nginx -v
        docker -v

![15](https://user-images.githubusercontent.com/111742726/191226030-ab19fa99-5b25-4519-9d1d-bdcd6eafba47.png)

# Monitoring on top docker

## Install tool monitoring 

* Buat File Docker compose

         touch monitoring-compose.yaml

![16](https://user-images.githubusercontent.com/111742726/191340453-42843ec1-7eb0-46ce-b731-c44f1bd5658e.png)

* Buat folder dan file config promotheus

         mkdir promotheus
         cd promotheus && touch promotheus.yml

![17 1](https://user-images.githubusercontent.com/111742726/191341809-77ad1fbc-2c31-4b8f-a60a-dda31c735b26.png)

* Buat folder dan file datasource grafana

         mkdir grafana
         cd grafana && mkdir provosioning
         cd provosioning && touch datasource

![17](https://user-images.githubusercontent.com/111742726/191341417-83c6d933-4a14-4da1-aea3-6809e7ef24d0.png)

* Buat File ansible-playbook untuk menjalankan docker compose 

          touch prometheus-grafana.yaml

![18](https://user-images.githubusercontent.com/111742726/191342187-6cb22ce4-e2a8-44ad-aae1-f8045fb6d58a.png)

* Jalankan mengguanakan ansible-playbook

          ansible-playbook prometheus-grafana.yaml

![19](https://user-images.githubusercontent.com/111742726/191342311-04f5b323-439d-410c-9e5c-b5fc834a4d97.png)

* Coba buka di browser

  _nodeexporter= ip:9100_
  _prometheus= ip:9000_
  _grafana= ip:3000_

![112](https://user-images.githubusercontent.com/111742726/191342413-44af4833-7111-4964-83d3-e868817b9d5f.png)
![111](https://user-images.githubusercontent.com/111742726/191342427-6ae88c43-bc3c-418c-b45f-8b0ed060a28e.png)
![113](https://user-images.githubusercontent.com/111742726/191342436-e0d5c54e-ef90-4c9e-99d4-c3f7f0f42696.png)

## Monitoring Container 

* tambah kan data source **configuration > add data source > prometheus**

![20](https://user-images.githubusercontent.com/111742726/191343399-7083095b-72e2-44ea-9293-64978d362430.png)

* Masukan ip dari prometheus > Create

* Buat file untuk get metric

       sudo nano /etc/docker/daemon.json

![2](https://user-images.githubusercontent.com/111742726/191555929-6aec3514-2594-4f6a-8eb1-2d923d8c4616.png)

* Masukan Port docker ke prometheus.yaml

       sudo nano /prometheus/prometheus.yaml

![3](https://user-images.githubusercontent.com/111742726/191556116-12bed884-e6fb-480d-9375-5e9864499a2a.png)

* Cek pada halaman prometheus

    **Status > Targets**

![4](https://user-images.githubusercontent.com/111742726/191556338-8fe84d21-9751-4005-b71e-9af37e73c6df.png)
![5](https://user-images.githubusercontent.com/111742726/191556406-ed864213-d5f3-441b-9b8d-ca908bb36d63.png)

* Masuk ke halaman grafana dan buat dashboard

    **Dashboard > + New Dashboarg**

![6](https://user-images.githubusercontent.com/111742726/191556754-25173504-e3a9-4d94-84eb-8374ea84b1b4.png)

* Tambah beberapa panel yg di butuhkan

    **Add new panel**

![7](https://user-images.githubusercontent.com/111742726/191556936-375b8d97-4620-45d5-8564-192575899963.png)
![8](https://user-images.githubusercontent.com/111742726/191556949-dbe9baee-6d79-4092-85c3-37fc4429b1e4.png)

# Reverse proxy 

* buat file reverse proxy

        touch reverse-proxy.yaml

![9](https://user-images.githubusercontent.com/111742726/191564180-9d1d26f9-6487-4dfd-b8d0-5cc4d23523bf.png)
![10](https://user-images.githubusercontent.com/111742726/191562326-7b7901d6-a481-4264-b736-5a5c5fdd1277.png)

* Jalankan dengan ansible-playbook

        ansible-playbook reverse-proxy.yaml

![11](https://user-images.githubusercontent.com/111742726/191562676-44d2fd66-193d-4f49-8c71-c0e71cafc3a7.png)

* Buka dibrowser dengan domain 

    - exportter.alfredo.studentdumbways.my.id (node exporter)
    - prom.alfredo.studentdumbways.my.id (promehteus)
    - dashboard.alfredo.studentdumbways.my.id  (grafana)

<img width="800" alt="d" src="https://user-images.githubusercontent.com/111742726/191563529-d1bc63a2-d6a4-4713-8b71-3e51aab73482.png">
<img width="800" alt="d" src="https://user-images.githubusercontent.com/111742726/191563548-deb31688-d251-4eb9-9cbe-42e995394629.png">
<img width="800" alt="d" src="https://user-images.githubusercontent.com/111742726/191563560-95d591f9-da6e-4d8e-b4aa-9f491ba09b1f.png">




