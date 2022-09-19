![image](https://user-images.githubusercontent.com/111742726/190962765-d5214b6a-4a55-416b-8ac0-c21c5f7013f2.png)

# Tools Monitoring

* Sematext Monitoring
* Prometheus And Grafana
* Dynatrace
* Elastic

# Installation

## On machine/Linux

* Install node_exporter

       wget https://github.com/prometheus/node_exporter/releases/download/v0.15.2/node_exporter-0.15.2.linux-amd64.tar.gz

       tar -xf node_exporter-0.15.2.linux-amd64.tar.gz

       sudo mv node_exporter-0.15.2.linux-amd64/node_exporter /usr/local/bin

       rm -r node_exporter-0.15.2.linux-amd64*
  
       sudo useradd -rs /bin/false node_exporter

* Buat File unit Systemd

       sudo nano /etc/systemd/system/node_exporter.service

       [Unit]
       Description=Node Exporter
       After=network.target

       [Service]
       User=node_exporter
       Group=node_exporter
       Type=simple
       ExecStart=/usr/local/bin/node_exporter

       [Install]
       WantedBy=multi-user.target 

       sudo systemctl daemon-reload
       sudo systemctl enable node_exporter
       sudo systemctl start node_exporter

* Install Promotheus

       wget https://github.com/prometheus/prometheus/releases/download/v2.1.0/prometheus-2.1.0.linux-amd64.tar.gz

       tar -xf prometheus-2.1.0.linux-amd64.tar.gz

       sudo mv prometheus-2.1.0.linux-amd64/prometheus prometheus-2.1.0.linux-amd64/promtool /usr/local/bin

* Buat Folder untuk File Config

       sudo mkdir /etc/prometheus /var/lib/prometheus

       sudo mv prometheus-2.1.0.linux-amd64/consoles prometheus-2.1.0.linux-amd64/console_libraries /etc/prometheus

       rm -r prometheus-2.1.0.linux-amd64*

* Configurasi Promotheus

       sudo nano /etc/hosts/

   _Ubah x.x.x.x menjadi ip tujuan kita_

* Buat File yaml untuk Config

      sudo nano /etc/prometheus/prometheus.yaml

 
       global:
         scrape_interval: 10s
  
       scrape_configs:
         - job_name: 'prometheus_metrics'
       scrape_interval: 5s
       static_configs:
         - targets: ['localhost:9090']
         - job_name: 'node_exporter_metrics'
       scrape_interval: 5s
       static_configs:
         - targets: ['localhost:9100','prometheus-target-1:9100','prometheus-target-2:9100']

* Ubah Ownership pada file tersebut 

      sudo useradd -rs /bin/false prometheus
      sudo chown -R prometheus: /etc/prometheus /var/lib/prometheus
 
* Buat file unit systemd

      sudo nano /etc/systemd/system/prometheus.service

      [Unit]
       Description=Prometheus
       After=network.target

      [Service]
       User=prometheus
       Group=prometheus
       Type=simple
       ExecStart=/usr/local/bin/prometheus \
        --config.file /etc/prometheus/prometheus.yml \
        --storage.tsdb.path /var/lib/prometheus/ \
        --web.console.templates=/etc/prometheus/consoles \
        --web.console.libraries=/etc/prometheus/console_libraries

      [Install]
       WantedBy=multi-user.target


       sudo systemctl daemon-reload
       sudo systemctl enable prometheus
       sudo systemctl start prometheus

* Buka pada browser dengan Port Premetheus(9090)

* Setting up Grafana untuk Premetheus

       wget https://s3-us-west-2.amazonaws.com/grafana-releases/release/grafana_5.0.4_amd64.deb   
       sudo apt-get install -y adduser libfontconfig
       sudo dpkg -i grafana_5.0.4_amd64.deb

       sudo systemctl daemon-reload && sudo systemctl enable grafana-server && sudo systemctl start grafana-server.service

* Buka pada browser dengan port Grafana(3000)

   _Default password admin:admin_

