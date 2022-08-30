# Terminal

![image](https://user-images.githubusercontent.com/111742726/187425144-7e3ad4f8-9c1c-45af-92a3-54079cdfe0f8.png)

<img src="https://user-images.githubusercontent.com/111742726/187425144-7e3ad4f8-9c1c-45af-92a3-54079cdfe0f8.png" width="48">


## Bash (Bourne Again Shell)

## Text Editor

1. Nano

![image](https://user-images.githubusercontent.com/111742726/187423325-cdc16f85-bde1-4003-89f0-39673969932c.png)

2. Vim

![image](https://user-images.githubusercontent.com/111742726/187417369-83a98a71-caa1-45d5-9b82-d39c944c263d.png)

## Text Manipulation

![image](https://user-images.githubusercontent.com/111742726/187424888-848038b6-1c69-4029-b581-d99209b75629.png)


1. cat

          cat (file-name)

          cat > (file-name)

          cat file1 file2 > file3

2. sed

          sed -i 's/Hello/Holla/g' file3

3. grep

          grep Dumbways file3

          grep -c Dumbways file3

          grep Dumbways *

4. sort

          sort file4

          sort -r file4

5. echo

          echo "Hello Dumbways!"

          echo "Hello Dumbways!" >> file3

          echo "Replace semua data" > file5

## Monitoring
       
1. htop
  
install
       
          sudo apt install htop -y

menjalankan

          htop


![htop](https://user-images.githubusercontent.com/111742726/187420342-cb793afa-1577-4d50-99eb-5bac4af7abef.png)


2. nmon

install

        sudo apt install nmon

menjalankan

        nmon

![nmon](https://user-images.githubusercontent.com/111742726/187421461-700ede73-8119-4659-8632-9d5d61e5e78c.png)

3. lsof

![lsof](https://user-images.githubusercontent.com/111742726/187421435-ea16ba09-fb57-43f5-b59c-e46164fd9436.png)

4. ps

menampilkan proses pada user 

         ps -f -u (your-user)

menampilkan proses lengkap

         ps -aux

![ps](https://user-images.githubusercontent.com/111742726/187422776-29fb43fa-40d6-4c5f-9341-4d35cfd0ec20.png)
![ps2](https://user-images.githubusercontent.com/111742726/187422791-987c5c56-bc84-4dcb-9b02-544ef1cf3185.png)

# Firewall

![image](https://user-images.githubusercontent.com/111742726/187425360-32dad0ce-c1ae-4c7c-a1fc-d830dd548189.png)

* UFW (uncomplicated Firewall)

# File Bash Sederhana

## Bash Update&Upgrade

* Buat file dan edit

          touch updt-upgd

          nano updt-upgd

![1](https://user-images.githubusercontent.com/111742726/187426723-eaabd310-519a-47b1-89aa-d47fed38d80a.png)
      
![2](https://user-images.githubusercontent.com/111742726/187427069-d95b76ee-d647-45fc-8dd0-8eab4c8e624d.png)
 
* Cek isi file 

          cat updt-upgd

* ubah permission menjadi executable

          sudo chmod +x updt-upgd

* jalankan 

          ./updt-upgd

![4](https://user-images.githubusercontent.com/111742726/187428004-ccc58030-3a21-486e-9e9c-33651ee55130.png)


## Bash Open Firewall

* Buat dan edit file bash

          touch openfirewall

          nano openfirewall

![5](https://user-images.githubusercontent.com/111742726/187428476-76f847ba-eb5b-47b8-a35e-5e215d853f95.png)

* Cek isi file 
 
          cat openfirewall

* Ubah permission menjadi executable

          sudo chmod +x openfirewall

![6](https://user-images.githubusercontent.com/111742726/187429022-3817420b-59cf-4d0b-87f5-df70cbbc7572.png)

* Jalankan

![7](https://user-images.githubusercontent.com/111742726/187429108-e8f18f0a-f491-47cd-b679-51341fb3e36a.png)


