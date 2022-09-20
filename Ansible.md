![image](https://user-images.githubusercontent.com/111742726/191179512-b8c78e68-75fc-49f8-8183-68fb1cde92ee.png)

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
        
![16](https://user-images.githubusercontent.com/111742726/191280678-a58abf47-7386-42e9-a0b5-43859e6fd790.png)
![16 1](https://user-images.githubusercontent.com/111742726/191280697-37c06eed-5b53-4c1b-a9ed-c062a48d1971.png)

* Buat folder dan file config promotheus

         mkdir promotheus
         cd promotheus && touch promotheus.yml

![prometheus](https://user-images.githubusercontent.com/111742726/191305076-24f4ae4e-bee2-42a2-881e-626e0bac25dd.png)

* Buat folder dan file env grafana

         mkdir grafana
         cd grafana && touch config.monitoring
   
![grafana](https://user-images.githubusercontent.com/111742726/191303076-85a2ae05-833e-4707-9a77-06876984a7d7.png)

* Buat File ansible-playbook untuk menjalankan docker compose 

          touch prometheus-grafana.yaml

![17](https://user-images.githubusercontent.com/111742726/191281049-77d33839-905e-4011-9ab5-ebf55139654a.png)
![17 1](https://user-images.githubusercontent.com/111742726/191281082-b24c277d-0ddc-4666-b6f6-8c19d8cfc870.png)

* Jalankan mengguanakan ansible-playbook

          ansible-playbook prometheus-grafana.yaml

![18](https://user-images.githubusercontent.com/111742726/191281517-07dd2d98-7ae7-418d-a50b-0b7351031abf.png)

* Coba buka di browser

  _nodeexporter= ip:9100_
  _prometheus= ip:9090_
  _grafana= ip:3000_

