# DevOps 

![image](https://user-images.githubusercontent.com/111742726/187012968-31394181-3ba7-4fb5-8ef6-be05a6827b49.png)


# INSTALL UBUNTU SERVER DI VIRTUAL BOX
## 1. Install VirtualBox di Linux (Ubuntu 20.04)
* Buka terminal dan update repository

   `sudo apt-get update` 
* Download dan install VirtualBox 

   `sudo apt-get install virtualbox`
* Install extension VirtualBox

   `sudo apt-get install virtualbox—ext–pack`
* Tunggu hingga instalasi Selesai.
## 2. Install Ubuntu Server di VirtualBox
* Download Ubuntu Server 22.04 [Di Sini](https://ubuntu.com/download/server)

![Screenshot from 2022-08-22 18-13-22](https://user-images.githubusercontent.com/111742726/186179048-da42a3a9-44c3-4f0d-b55b-7b116d675843.png)

* Buka Aplikasi VirtualBox dan Pilih icon New

![Screenshot from 2022-08-23 21-08-22](https://user-images.githubusercontent.com/111742726/186180314-a81f28fa-1c44-4990-ba14-5c7eb0c8d3ce.png)

* Beri Nama Server Beserta OSnya

![Screenshot from 2022-08-23 21-08-40](https://user-images.githubusercontent.com/111742726/186180963-402bd1b6-873b-4344-bcdf-067e434b44d3.png)

* Tentukan Memory Size (RAM) (**4Gb Recomended**)

![Screenshot from 2022-08-23 17-28-20](https://user-images.githubusercontent.com/111742726/186181598-37ef2160-d0ba-45e0-8905-aefccfa04645.png)

* Buat Penyimpanan dengan memilih **Create a virtual hard disk now**

![Screenshot from 2022-08-23 17-28-31](https://user-images.githubusercontent.com/111742726/186183855-a5974ec5-8a67-4597-877c-8ed7429120b9.png)

* Pilih tipe HardDisk (**VDI Recomended**)

![Screenshot from 2022-08-23 17-29-27](https://user-images.githubusercontent.com/111742726/186184770-15870103-c551-4bd1-8307-94ed530185dc.png)

* Kemudian Pilih **Dynamically Allocated**

![Screenshot from 2022-08-23 17-29-32](https://user-images.githubusercontent.com/111742726/186185077-c45f30c9-4837-45c2-83d9-d4e11878f174.png)

* Tentukan lokasi VDI dan ukuran Harddisk VM (**10GB Recomended**)

![Screenshot from 2022-08-23 17-29-41](https://user-images.githubusercontent.com/111742726/186185501-947f5e6d-3002-4b08-bf05-7e300aef54ad.png)

* Kemudian Klik "Create"

## 3. Instalasi Dan Setting Ubuntu Server 22.04

* Sebelum Start VM, Pastikan Network Setting pada **Bridge Adapter**

![Screenshot from 2022-08-23 17-33-39](https://user-images.githubusercontent.com/111742726/186186799-77e85121-5418-4575-9770-97411dcb8cbf.png)

* Klik Start Untuk melakukan instalasi

![Screenshot from 2022-08-23 21-39-44](https://user-images.githubusercontent.com/111742726/186187497-58d35684-9721-43e1-9d74-b98d5a322df8.png)

* Pilih Bahasa Beserta Keyboard Layout

![VirtualBox_ubuntu server_22_08_2022_22_34_56](https://user-images.githubusercontent.com/111742726/186187692-410d97bc-9b36-4120-8d77-b38b0754fb9e.png)

* Next Untuk pilih Ubuntu server

![VirtualBox_ubuntu server_22_08_2022_22_35_28](https://user-images.githubusercontent.com/111742726/186189660-3daafee0-c9fd-4944-8173-16351d795047.png)

* Pilih Network Connections dan edit IPv4 agar menjadi static. 

![VirtualBox_ubuntu server_22_08_2022_22_36_39](https://user-images.githubusercontent.com/111742726/186189746-f6f33944-a985-45c2-9081-641d744ff662.png)

* Ubah IPv4 Method menjadi manual

![VirtualBox_ubuntu server_22_08_2022_22_36_59](https://user-images.githubusercontent.com/111742726/186190374-726c6d63-6a40-4922-b764-39c70cce48f9.png)
  
  Isi kolom sesuai dengan IP address.
  **Contoh** Ip : 192.168.122.14 

     Subnet = 192.168.122.0/24
     Addres = 192.168.122.14
     Gateway = 192.168.122.1
     Name server = 8.8.8.8 
     Search domains = 

* Save Dan pastikan sudah berubah Static

![VirtualBox_ubuntu server_22_08_2022_22_38_46](https://user-images.githubusercontent.com/111742726/186192932-10a1c384-ad5f-40e1-9a31-43d8867cae40.png)

* Untuk Proxy Config lewati saja

![VirtualBox_ubuntu server_22_08_2022_22_39_02](https://user-images.githubusercontent.com/111742726/186193385-684c7ddc-f1cc-4bef-ab1c-3ffa90017034.png)

* Pilih Costum Storage layout pada Storage Configuration  

![VirtualBox_ubuntu server_22_08_2022_22_39_49](https://user-images.githubusercontent.com/111742726/186193686-6bed45fa-aeb7-46c5-968e-b19892b6c3df.png)

* Buat 2 partisi pada Freespace dengan cara berikut

![VirtualBox_ubuntu server_22_08_2022_22_40_55](https://user-images.githubusercontent.com/111742726/186193928-108ab100-38a4-485d-99a1-c6385af03030.png)
 
  ### Buat Partisi Swap 1G dan Root 8.99G (_untuk ukuran storage 10GB_)

![VirtualBox_ubuntu server_22_08_2022_22_41_48](https://user-images.githubusercontent.com/111742726/186194372-46251ef9-4524-4ed8-b9b6-d1caba988ddc.png)
![VirtualBox_ubuntu server_22_08_2022_22_42_35](https://user-images.githubusercontent.com/111742726/186194398-2cb5793f-5f35-4cea-b5c1-b93fcd36d16d.png)


* Setelah Terbagi 3 Partisi pilih Done untuk lanjut

![VirtualBox_ubuntu server_22_08_2022_22_43_29](https://user-images.githubusercontent.com/111742726/186194697-a1ba1c6b-7254-468a-8d67-75296afe6acb.png)

* Setup Username, Server name, Dan Password 

![VirtualBox_ubuntu server_22_08_2022_22_46_00](https://user-images.githubusercontent.com/111742726/186195030-3b25f6cc-ce0b-4cc5-b62b-2731f9a66a74.png)

* Checklist Install openSSH Server

![VirtualBox_ubuntu server_22_08_2022_22_46_47](https://user-images.githubusercontent.com/111742726/186195240-226f5fe9-0c12-4767-b823-59cdf2ca8806.png)

* Done untuk melanjutkan pada Featured Server 

![VirtualBox_ubuntu server_22_08_2022_22_47_46](https://user-images.githubusercontent.com/111742726/186195528-79161714-d144-43ef-ac85-a8b1a3453b56.png)

* tunggu sampai Instalasi selesai dan Reboot

![VirtualBox_ubuntu server_22_08_2022_23_10_52](https://user-images.githubusercontent.com/111742726/186195802-6eaf0036-e27c-4adf-9328-1c841b03abcb.png)

* Coba lakukan ping untuk cek koneksi pada server

![VirtualBox_ubuntu_23_08_2022_22_21_33](https://user-images.githubusercontent.com/111742726/186197601-04396cd3-f301-4509-b7f5-36089b0d8a62.png)

