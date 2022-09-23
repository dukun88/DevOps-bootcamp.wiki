
<img width="600" alt="d" src="https://user-images.githubusercontent.com/111742726/191659584-9a2e26f8-4ea7-4dc7-a632-6f53093d5dbb.png">

# Cara Kerja

![image](https://user-images.githubusercontent.com/111742726/191659613-d1c961f2-9e09-4ee6-a0dd-4c1c63516dbc.png)

# Installasi

* Setup SSH key antar server 

       ssh user@ipmaster
       ssh-keygen 
       ssh-copy-id user@ipworker

![0](https://user-images.githubusercontent.com/111742726/191886991-59b4acfd-f48c-482f-ad0e-7850d12839ee.png)

* Tambah requirmen kubernetes

      sudo apt install apt-transport-https curl
      curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add
      echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" >> ~/kubernetes.list
      sudo mv ~/kubernetes.list /etc/apt/sources.list.d
      sudo apt update

![1](https://user-images.githubusercontent.com/111742726/191887028-8231c5bc-20e5-4d02-a672-e32fdcc9a110.png)

* Installing kubernetes tool

      sudo apt-get install -y kubelet kubeadm kubectl kubernetes-cni

![2](https://user-images.githubusercontent.com/111742726/191887047-d63694b6-f593-409c-ad23-262c37607448.png)

* Disable Swap Memory

      sudo swapoff -a

* Setting Unique Hostnames

      sudo hostnamectl set-hostname kubernetes-master(on matster)
      sudo hostnamectl set-hostname kubernetes-worker(on worker)

*  Setting Iptables, Bridged Traffic

       sudo modprobe overlay
       sudo modprobe br_netfilter
       sudo tee /etc/sysctl.d/kubernetes.conf<<EOF
       net.bridge.bridge-nf-call-ip6tables = 1
       net.bridge.bridge-nf-call-iptables = 1
       net.ipv4.ip_forward = 1
       EOF

       sudo sysctl --system

![3](https://user-images.githubusercontent.com/111742726/191887081-73a53b1e-b743-424c-9ce2-ea8aa5b21836.png)

* Ubah Docker Cgroup Driver

      sudo su -
      cat <<EOF | sudo tee /etc/docker/daemon.json
      { "exec-opts": ["native.cgroupdriver=systemd"],
      "log-driver": "json-file",
      "log-opts":
      { "max-size": "100m" },
      "storage-driver": "overlay2"
       }
      EOF

      mkdir -p /etc/systemd/system/docker.service.d
      sudo systemctl enable docker
      sudo systemctl daemon-reload
      sudo systemctl restart docker

* Pulling images

      sudo kubeadm config images pull 

![4](https://user-images.githubusercontent.com/111742726/191887164-415c44c7-3408-4cd5-b5a4-fb1bc413c89b.png)

# Inisialisasi

* Di server master

       sudo kubeadm init --pod-network-cidr=192.168.0.0/16 --ignore-preflight-errors=all --apiserver-advertise-address <ipmaster>

![5](https://user-images.githubusercontent.com/111742726/191901857-3d8ef363-4f90-4d1a-8759-67f114639b0b.png)

       mkdir -p $HOME/.kube
       sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
       sudo chown $(id -u):$(id -g) $HOME/.kube/config

* Deploy Network (flanel)

        sudo ufw allow 6443
        sudo ufw allow 6443/tcp

        kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.24.1/manifests/tigera-operator.yaml
        kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.24.1/manifests/custom-resources.yaml

![6](https://user-images.githubusercontent.com/111742726/191903491-bd7d2db9-d684-4b7a-a55a-ee20632f9e88.png)

        kubectl get pods --all-namespaces

![6 5](https://user-images.githubusercontent.com/111742726/191904043-6c406069-18b7-4df5-863b-028c5c0b2471.png)

*  View the health of the components

         kubectl get componentstatus 
         or
         kubectl get cs

![8](https://user-images.githubusercontent.com/111742726/191887392-6c48dfcf-5bdb-4871-8432-6e8d002ef936.png)

* Joining Worker Nodes (_lakukan tahap penginstallan terlebih dahulu_)

         sudo su
         kubeadm join <ipmaster>:6443 --token rbn1lw.sr0p25nl25g4p1nk \
        --discovery-token-ca-cert-hash sha256:fce55a1c7a35b20f894bbe6b68e59347aabb5e696f6aa92defbdd7102ecd92c6

         

         kubectl get nodes


# Deploy Application

## Nginx

* Kubernetes deployment

         kubectl create deployment nginx --image=nginx
         kubectl describe deployment nginx

* Buat nginx service 

         kubectl create service nodeport nginx --tcp=80:80
         kubectl get svc

* Buka dibrowser dengan port yg tersedia



