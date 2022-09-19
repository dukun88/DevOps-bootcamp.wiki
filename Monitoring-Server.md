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

* Buat File untuk Config

      sudo nano /etc/prometheus/prometheus.yml

 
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


## On docker

### Manual Image

* Install dan run node extporter

       docker run -d \
        --net="host" \
        --pid="host" \
        -v "/:/host:ro,rslave" \
        quay.io/prometheus/node-exporter:latest \
        --path.rootfs=/host

* Install Promotheus

       docker pull prom/prometheus

* Buat File config

       sudo nano /etc/prometheus/prometheus.yml

       global:
        scrape_interval:     15s 
        evaluation_interval: 15s 
    
       scrape_configs:
         - job_name: 'prometheus'
           static_configs:
           - targets: ['127.0.0.1:9090']

         - job_name: 'spring-actuator'
           metrics_path: '/actuator/prometheus'
           scrape_interval: 5s
           static_configs:
           - targets: ['HOST_IP:8080']

* Jalanakan Image Promotheus

        docker run -d --name prometheus -p 9090:9090 -v <PATH_TO_prometheus.yml_FILE>:/etc/prometheus/prometheus.yml prom/prometheus --config.file=/etc/prometheus/prometheus.yml


* Buka Dibrowser dengan Port Premetheus(9090)

* Setup Grafana

       docker run -d --name grafana -p 3000:3000 grafana/grafana

* Buka Dibrowser dengan Port Grafana(3000)

* Integrasi Dengan Promotheus

    **Klik Add Data Source dan Pilih Prometheus**

    **Tambah HTTP URL Yang telah didefinisikan di prometheus.yml**

### Docker Composer

* Buat file docker-compose.yml


        sudo nano docker-compose.yaml


        version: '3.8'


           volumes:
             prometheus_data: {}
             grafana_data: {}

           services:
             node-exporter:
               image: prom/node-exporter:latest
               container_name: node-exporter
               restart: unless-stopped
               volumes:
                  - /proc:/host/proc:ro
                  - /sys:/host/sys:ro
                  - /:/rootfs:ro
               command:
                  - '--path.procfs=/host/proc'
                  - '--path.rootfs=/rootfs'
                  - '--path.sysfs=/host/sys'
                  - '--collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)'
               expose:
                  - 9100
       
             prometheus:
               image: prom/prometheus:latest
               container_name: prometheus
               restart: unless-stopped
               volumes:
                - ./prometheus.yml:/etc/prometheus/prometheus.yml
                - prometheus_data:/prometheus
               command:
                - '--config.file=/etc/prometheus/prometheus.yml'
                - '--storage.tsdb.path=/prometheus'
                - '--web.console.libraries=/etc/prometheus/console_libraries'
                - '--web.console.templates=/etc/prometheus/consoles'
                - '--web.enable-lifecycle'
               expose:
                - 9090
               networks:
                - monitoring
  
             grafana:
               image: grafana/grafana
               container_name: grafana
               restart: unless-stopped
               volumes:
                - grafana_data:/var/lib/grafana
                - ./grafana/provisioning/:/etc/grafana/provisioning/
               env_file:
                - ./grafana/config.monitoring
               ports:
                - 3000:3000
               depends_on:
                - prometheus



* Buat File config Prometheus

         Sudo nano prometheus.yml



         global:
            scrape_interval: 1m

         rule_files:
            # - "first.rules"
            # - "second.rules"

         scrape_configs:
            - job_name: "prometheus"
              scrape_interval: 1m
              static_configs:
              - targets: ["localhost:9090"]

            - job_name: "node"
              static_configs:
              - targets: ["node-exporter:9100"]

* Buat file Env untuk Grafana

          sudo nano /grafana/config.monitoring

          GF_SECURITY_ADMIN_USER=<user>
          GF_SECURITY_ADMIN_PASSWORD=<YourPass>
          GF_USERS_ALLOW_SIGN_UP=false

* Jalankan dengan perintah docker compose


          docker compose up -d

          docker ps -a

* Buka pada browser 

   _Promotheus(9090)_
   _Grafana(3000)_


