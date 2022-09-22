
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

* Installing Container runtime (CRI-O)

        sudo su -
        OS="xUbuntu_20.04"
        VERSION=1.23
        echo "deb https://download.opensuse.org/repositories/devel:/kubic:/libcontainers:/stable/$OS/ /" > 
        /etc/apt/sources.list.d/devel:kubic:libcontainers:stable.list
        echo "deb http://download.opensuse.org/repositories/devel:/kubic:/libcontainers:/stable:/cri-o:/$VERSION/$OS/ /" > 
        /etc/apt/sources.list.d/devel:kubic:libcontainers:stable:cri-o:$VERSION.list
        curl -L https://download.opensuse.org/repositories/devel:kubic:libcontainers:stable:cri-o:$VERSION/$OS/Release.key | apt-key add -
        curl -L https://download.opensuse.org/repositories/devel:/kubic:/libcontainers:/stable/$OS/Release.key | apt-key add -

        sudo apt update
        sudo apt install cri-o cri-o-runc

        sudo sed -i 's/10.85.0.0/192.168.0.0/g' /etc/cni/net.d/100-crio-bridge.conf
        sudo systemctl daemon-reload
        sudo systemctl restart crio
        sudo systemctl enable crio
        sudo systemctl status crio

* Ubah Docker Cgroup Driver

      sudo mkdir /etc/docker
      cat <<EOF | sudo tee /etc/docker/daemon.json
      { "exec-opts": ["native.cgroupdriver=systemd"],
      "log-driver": "json-file",
      "log-opts":
      { "max-size": "100m" },
      "storage-driver": "overlay2"
       }
      EOF

      sudo systemctl enable docker
      sudo systemctl daemon-reload
      sudo systemctl restart docker

# Inisialisasi

* Pulling images

      sudo kubeadm config images pull --cri-socket unix:///var/run/crio/crio.sock

* Di server master

       sudo kubeadm init --pod-network-cidr=172.18.0.0/16 --ignore-preflight-errors=all \
       --cri-socket unix:///var/run/crio/crio.sock --apiserver-advertise-address <ipmaster>

       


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



