
![image](https://user-images.githubusercontent.com/111742726/191659584-9a2e26f8-4ea7-4dc7-a632-6f53093d5dbb.png)

# Cara Kerja

![image](https://user-images.githubusercontent.com/111742726/191659613-d1c961f2-9e09-4ee6-a0dd-4c1c63516dbc.png)

# Installasi

* Masuk ke server master & set SSH juga cek server agar dapat saling ping

      ssh-keygen
      ssh-copy-id user@ip_worker

![1](https://user-images.githubusercontent.com/111742726/191663159-e0dd862a-e059-47cd-b5d8-8f9646ed3453.png)
![2](https://user-images.githubusercontent.com/111742726/191663163-ec509119-c9cc-49ef-b641-9134843a5641.png)

* Disable Firewall, Disable swap, Update sysctl

      sudo su -
 
      ufw disable

      swapoff -a; sed -i '/swap/d' /etc/fstab

      cat >>/etc/sysctl.d/kubernetes.conf<<EOF
      net.bridge.bridge-nf-call-ip6tables = 1
      net.bridge.bridge-nf-call-iptables = 1 
      EOF

      sysctl --system

![3](https://user-images.githubusercontent.com/111742726/191678057-f7f2b46b-edd0-494e-955c-25b371a23ed8.png)

## Kubernetes setup

* Add Apt repository

      {
        curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | apt-key add -
        echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" > /etc/apt/sources.list.d/kubernetes.list
       }

* Install kubeadm kubelet kubectl


        apt update && apt install -y kubeadm=1.18.5-00 kubelet=1.18.5-00 kubectl=1.18.5-00

       {
        mknod /dev/kmsg c 1 11
        echo '#!/bin/sh -e' >> /etc/rc.local
        echo 'mknod /dev/kmsg c 1 11' >> /etc/rc.local
        chmod +x /etc/rc.local
       }

# Inisialisasi 

* Master Server

       sudo su -

       kubeadm init --apiserver-advertise-address=<your ip> --pod-network-cidr=192.168.0.0/16  --ignore-preflight-errors=all