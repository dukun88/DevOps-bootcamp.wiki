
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

## Kubernets setup

* Install kubernetes

      sudo su

      swapoff -a; sed -i '/swap/d' /etc/fstab

      cat >>/etc/sysctl.d/kubernetes.conf<<EOF

      net.bridge.bridge-nf-call-ip6tables = 1

      net.bridge.bridge-nf-call-iptables = 1

      EOF

      sysctl --system

* Setup docker 

      sudo usermod -aG docker <user>
  
      cat <<EOF | sudo tee /etc/docker/daemon.json
      {
      "exec-opts": ["native.cgroupdriver=systemd"],
      "log-driver": "json-file",
      "log-opts": {
      "max-size": "100m"
        },
      "storage-driver": "overlay2"
       }
       EOF

       sudo systemctl enable docker
       sudo systemctl daemon-reload
       sudo systemctl restart docker

* Install kubelet, kubeadm, kubectl

       sudo apt update

       sudo apt -y install curl apt-transport-https
       curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
       echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list
       sudo apt update -y; sudo apt -y install kubelet kubeadm kubectl

       kubelet --version && kubeadm --version


# Inisialisasi 

* Masuk ke Server Master

       sudo kubeadm init --pod-network-cidr=172.18.0.0/16 \
       --apiserver-advertise-address=<ipmaster> 

* Start cluster dengan user non root

       mkdir -p $HOME/.kube
       sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
       sudo chown $(id -u):$(id -g) $HOME/.kube/config

* Install Weave net

       kubectl apply -f "https://cloud.weave.works/k8s/net?k8s-version= \
       $(kubectl version | base64 | tr -d '\n' }"

* Cek Nodes

       kubectl get nodes

