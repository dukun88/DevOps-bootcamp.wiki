
![image](https://user-images.githubusercontent.com/111742726/191659584-9a2e26f8-4ea7-4dc7-a632-6f53093d5dbb.png)

# Cara Kerja

![image](https://user-images.githubusercontent.com/111742726/191659613-d1c961f2-9e09-4ee6-a0dd-4c1c63516dbc.png)

# Installasi

* Tambah requirmen kubernetes

      sudo apt install apt-transport-https curl
      curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add
      echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" >> ~/kubernetes.list
      sudo mv ~/kubernetes.list /etc/apt/sources.list.d
      sudo apt update

* Installing kubernetes tool

      sudo apt-get install -y kubelet kubeadm kubectl kubernetes-cni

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

# Inisialisasi

* Pulling images

      sudo kubeadm config images pull 

* Di server master

       sudo kubeadm init --pod-network-cidr=172.18.0.0/16 --ignore-preflight-errors=all --apiserver-advertise-address <ipmaster>

       


       mkdir -p $HOME/.kube
       sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
       sudo chown $(id -u):$(id -g) $HOME/.kube/config

* Deploy Network (flanel)

        sudo ufw allow 6443
        sudo ufw allow 6443/tcp

        kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml
        kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/k8s-manifests/kube-flannel-rbac.yml

        kubectl get pods --all-namespaces

*  View the health of the components

         kubectl get componentstatus 
         or
         kubectl get cs

* Joining Worker Nodes

         sudo kubeadm join

         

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



