![Docker-Swarm-Orchestration-2](https://user-images.githubusercontent.com/111742726/190306181-4b90cdfc-91dc-42a1-98db-bc66fdb9d38b.png)

# Cara Kerja Docker Swarm

![docker-swarm-introduction](https://user-images.githubusercontent.com/111742726/190306389-d8fb2d7d-7855-4715-ab16-ef7e24cd15b0.jpg)

# Konfigurasi 

## Konfigurasi Master

* Masuk ke server yg akan kita jadikan Master

            ssh user@ip-server

* inisialisasi docker swarm

             docker swarm init-advertise-addr ip-server

* Disini kita mendapat token join untuk server worker

## Konfigurasi Worker

* Masuk ke server yg akan kita jadikan Worker

            ssh user@ip-server

* Masukan token yg sudah kita dapatkan tadi 

            docker swarm join --token <token>

* Lakukan perintah yg sama di setiap server yg akan di jadikan Worker

# Membuat dan Memecah Sebuah service/ aplikasi

* Buat service

            docker service create --name <namaApp> --replicas=<jumlahContainer> -p <port> <images>

* Cek container

            docker service ls
            docker service ps <namaApp>

* Scalling / Memecah service

            docker service scale <namaApp>=<jumlahScale>

* Untuk mengahupus sebuah service

            docker service rm <namaApp>
