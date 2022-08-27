# Version Control System

![image](https://user-images.githubusercontent.com/111742726/187014844-e9d02a19-7696-413b-abfb-50ac01e0b9e9.png)

* Git
* SVN
* Mercurial

# Git

![image](https://user-images.githubusercontent.com/111742726/187014906-0d2961ea-9099-4b95-9f2e-6232f65a0153.png)

[Dokumentasi git](https://devdocs.io/git/)




# Node.js On Github

* Buat Repo baru di [Github](github.com)

![1](https://user-images.githubusercontent.com/111742726/186885878-9cb0b12a-f7ab-4502-9581-cae2f49b1198.png)

* Buat folder untuk Nodejs projects

            mkdir app-nodejs

            cd app-nodejs
    
![2](https://user-images.githubusercontent.com/111742726/186886241-97f5f196-58c8-4632-81f3-601f27a0cd8b.png)
    
* Instal nodejs

            npm init -y

![0](https://user-images.githubusercontent.com/111742726/186886301-04b5655e-6920-473b-84b4-8627d787a570.png)

* install ExpressJs

            npm install express --save

![00](https://user-images.githubusercontent.com/111742726/186886722-48e2c555-75d7-421d-b95d-8f94a381f550.png)

* Buat file app.js

            sudo nano app.js

![3](https://user-images.githubusercontent.com/111742726/186887050-11a07b85-fd2e-420d-b942-d3661fd83b3b.png)

* Konfigurasi Github

            git config --global user.name "dukun88"
            git config --global user.email "dimasalfredo68@gmail.com"
![4](https://user-images.githubusercontent.com/111742726/186887629-08c0f554-9a86-448f-b931-edf8e11fd571.png)

* Inisialisasi Github

           git init

![5](https://user-images.githubusercontent.com/111742726/186887764-06881c53-edf1-43eb-b8b5-f4adbdb6c657.png)

* Tambahkan Note ke dalam README.md

            echo "Nodejs simple app" >> README.md

* Stage semua file 
   
            git add .

* Commit dengan pesan 
 
            git commit -m "File Development" 

![6](https://user-images.githubusercontent.com/111742726/186887831-4456c717-bc85-4848-b9fe-4d31c1f8d943.png)

* Remote ke akun github

            git remote add origin git@github.com:dukun88/app-nodejs.git

![7](https://user-images.githubusercontent.com/111742726/186888542-bc7e3e8a-4697-4779-9632-ec165ad37cd1.png)

## Development

* Buat dan masuk brach development

            git branch -m development

* Push ke branch development

            git push origin development 

* Cek status git

            git status

![8](https://user-images.githubusercontent.com/111742726/186888641-7dc67da9-d87b-4730-b9b6-5217ff29046f.png)

![2022-08-26_14-32](https://user-images.githubusercontent.com/111742726/186928558-f59131fd-003d-4e5f-9cc8-672b250c716a.png)







## Staging

* Edit file app.js

          sudo nano app.js

![1](https://user-images.githubusercontent.com/111742726/186889916-fefa01d8-e77b-4abb-be80-5c9ea1cc6f40.png)

* Buat branch Staging

          git branch staging

* Stage semua file

          git add .

* Commit dengan pesan

          git commit -m "File staging"

* push ke branch staging

          git push origin staging

* cek status git

          git status

![10](https://user-images.githubusercontent.com/111742726/186890601-c82dfbac-5cd2-42c0-a74f-9ecc9084f3a9.png)

* lihat list branch

          git branch -a

![11](https://user-images.githubusercontent.com/111742726/186890942-fa0a1879-5383-48ff-9546-2c1c601b8605.png)
![12](https://user-images.githubusercontent.com/111742726/186891125-b0639b04-df3c-4372-aef5-8d66dca5d6e5.png)



## Production

* Edit file app.js

          sudo nano app.js

![1](https://user-images.githubusercontent.com/111742726/186891793-3ea11d26-03fc-47be-9e16-804285119d5c.png)

* Buat branch production

          git branch production

* Stage semua file

          git add .
  
* Commit dengan pesan

          git commit -m "File production"

* push ke branch production

          git push origin production

* cek status git

          git status
 
![2](https://user-images.githubusercontent.com/111742726/186892134-8f4ab573-63f6-48ab-9bd1-23bc0da0f833.png)

* lihat list branch

         git branch -a

![3](https://user-images.githubusercontent.com/111742726/186892238-67afa31b-0ada-46c3-9dfe-c535471b9cd1.png)

![4](https://user-images.githubusercontent.com/111742726/186892402-632ef087-07e6-434b-af6b-597d305bcf99.png)

* masuk ke branch production

         git chekout production

![5](https://user-images.githubusercontent.com/111742726/186892848-0a7e7aad-e8b0-463e-af18-e1ba77d01a97.png)





# Python On Github

* Buat Repo baru di [Github](github.com)

![1](https://user-images.githubusercontent.com/111742726/186903854-8590e5aa-53bd-4fdb-b2a9-56321db15d99.png)


* Buat folder untuk PythonApp projects

            mkdir pythonApp

            cd pythonApp

![2](https://user-images.githubusercontent.com/111742726/186904117-871a9343-8613-4d4d-aa9d-b0de8e9f5992.png)
    
* Instal pip python 3

            sudo apt install python3-pip

![3](https://user-images.githubusercontent.com/111742726/186904332-dc54c193-3165-4780-bc0a-dffd1a377f2a.png)

* install Flask

            pip install flask

![4](https://user-images.githubusercontent.com/111742726/186904553-12854594-4934-4a8a-863c-d386ca1ed28f.png)

* Buat file app.py

            sudo nano app.py

![5](https://user-images.githubusercontent.com/111742726/186905345-e627752b-3ec2-4a1f-bc9c-3b84eb166fb0.png)

* Konfigurasi Github

            git config --global user.name "dukun88"
            git config --global user.email "dimasalfredo68@gmail.com"

![6](https://user-images.githubusercontent.com/111742726/186905686-c9de7046-9044-4775-a589-99e67fa11064.png)

* Inisialisasi Github

           git init

![7](https://user-images.githubusercontent.com/111742726/186905804-02732b57-c34e-46b4-ba28-bd133b5c15d7.png)

* Tambahkan Note ke dalam README.md

            echo "Python simple app" >> README.md

* Stage semua file 
   
            git add .

* Commit dengan pesan 
 
            git commit -m "File Development" 

![8](https://user-images.githubusercontent.com/111742726/186906203-4ba64d3f-86ed-47d8-aa4c-e9704dbfea1e.png)

* Remote ke akun github

            git remote add origin git@github.com:dukun88/pythonApp.git

## Development

* Buat dan masuk brach development

            git branch development

* Push ke branch development

            git push origin development 

* Cek status git

            git status
![9](https://user-images.githubusercontent.com/111742726/186906840-bfe6f518-0576-4ca1-9423-fe5c729d088f.png)

![10](https://user-images.githubusercontent.com/111742726/186907092-e3c76633-2ea8-48d3-ae2a-c66c9cc63cca.png)

## Staging

* Edit file app.py

          sudo nano app.py

![11](https://user-images.githubusercontent.com/111742726/186907406-cf91fd96-6ae2-4b70-be1a-34987181f14a.png)

* Buat branch Staging

         git branch staging

* Stage semua file

         git add .

* Commit dengan pesan

         git commit -m "File Staging"

* push ke branch staging

         git push origin staging

* cek status git

         git status

![12](https://user-images.githubusercontent.com/111742726/186908074-1387bc93-7d8f-47e2-be11-098df8594c6b.png)

* lihat list branch

         git branch -a

![13](https://user-images.githubusercontent.com/111742726/186908394-6f33559a-3d5a-4a01-b595-522f54d4dc36.png)

![14](https://user-images.githubusercontent.com/111742726/186908418-30614f25-0302-4335-b910-8724e3539de5.png)

## Production

* Edit file app.py

          sudo nano app.py

![1](https://user-images.githubusercontent.com/111742726/186910702-3e13c58e-e295-41a6-8c61-d7303da98ca6.png)

* Buat branch production

          git branch production

* Stage semua file

          git add .

* Commit dengan pesan 

          git commit -m "File Production"

* push ke branch production

          git push origin production

* cek status git

          git status

![2](https://user-images.githubusercontent.com/111742726/186909329-7ba4977a-fe7a-4644-b6ae-dbf756ff962c.png)

* lihat list branch

        git branch -a

* masuk ke branch production

        git chekout production

![3](https://user-images.githubusercontent.com/111742726/186909580-ff1f27a9-4c82-47b4-9f72-f727eb7046a5.png)

![4](https://user-images.githubusercontent.com/111742726/186909675-1152a618-c6b1-436a-b0f5-fb5a19f2ce3c.png)


# Golang On Github

* Buat Repo baru di [Github](github.com)

![1](https://user-images.githubusercontent.com/111742726/186930814-645d9f3c-b3bd-4a15-990a-b2d5879ffe7e.png)

* Buat folder untuk golang projects

            mkdir golangku

            cd golangku

* Instal Golang

            wget https://golang.org/dl/go1.16.5.linux-amd64.tar.gz && sudo su

            rm -rf /usr/local/go && tar -C /usr/local -xzf go1.16.5.linux-amd64.tar.gz && exit

![2](https://user-images.githubusercontent.com/111742726/186931459-ac290453-9e3a-4dd1-aeb8-a856fb848d37.png)

* Masukan path go

            sudo nano .bashrc

            export PATH=$PATH:/usr/local/go/bin

![3](https://user-images.githubusercontent.com/111742726/186931807-a12beabf-ce02-4ed0-9ca1-03de283f11d8.png)

* Buat file app.go

            sudo nano app.go

![4](https://user-images.githubusercontent.com/111742726/186932061-987f94bd-1fc0-46ad-b24d-04919948bd47.png)

* Konfigurasi Github

            git config --global user.name "dukun88"
            git config --global user.email "dimasalfredo68@gmail.com"

* Inisialisasi Github

           git init

![5](https://user-images.githubusercontent.com/111742726/186932288-0f7d8eb2-1867-41b5-869a-80730957fe87.png)

* Tambahkan Note ke dalam README.md

            echo "Python simple app" >> README.md

* Stage semua file 

            git add .

* Commit dengan pesan 

            git commit -m "File Development" 

![6](https://user-images.githubusercontent.com/111742726/186932589-fe13d49e-a17a-4eea-9ee7-bb1d92c66fc9.png)

* Remote ke akun github

            git remote add origin git@github.com:dukun88/pythonApp.git
 
* install lfs untuk push file besar

           sudo apt install git-lfs

![m](https://user-images.githubusercontent.com/111742726/186934305-2b29dad6-30c7-4aac-819d-cdf610022899.png)

## Development

* Buat dan masuk brach development

            git branch development

* Track file besar

            git lfs migrate info

            git lfs migrate import --include="*.gz"


![m](https://user-images.githubusercontent.com/111742726/186935719-f466772f-ce9a-4445-a77b-d966867a2a29.png)


* Push ke branch development

            git push origin development 

* Cek status git

            git status

![c](https://user-images.githubusercontent.com/111742726/186936790-62cf5237-4a30-4102-a1d7-229c787681a7.png)

![c](https://user-images.githubusercontent.com/111742726/186937999-4b71ce28-4112-4021-be9a-e7c59a06b64a.png)

## Staging

* Edit file app.go

          sudo nano app.go

![m](https://user-images.githubusercontent.com/111742726/186938614-174c8328-408d-4bc9-9ac6-96c4985fdf76.png)

* Buat branch Staging

          git branch staging

* Stage semua file

         git add .

* Commit dengan pesan 

         git commit -m "File Staging"

* push ke branch staging

         git push origin staging

* cek status git

         git status
  
![g](https://user-images.githubusercontent.com/111742726/186939429-7249cf24-cc2e-4ec6-8baf-2e30052205a0.png)

* lihat list branch

         git branch -a

![x](https://user-images.githubusercontent.com/111742726/186939670-b2d5cd23-31df-4e5e-a784-8efa93226f40.png)

![cc](https://user-images.githubusercontent.com/111742726/186940165-7e7bdeb9-297c-4e3a-931b-1eccc507eb22.png)

## Production

* Edit file app.go

         sudo nano app.go

![h](https://user-images.githubusercontent.com/111742726/186940542-238762a0-457d-4621-8838-60820a1b870d.png)

* Buat branch production

         git branch production

* Stage semua file

         git add .

* Commit dengan pesan 

         git commit -m "File Production"

* push ke branch production

         git push origin production

* cek status git

         git status

![z](https://user-images.githubusercontent.com/111742726/186941631-55c72f31-e97e-4ea4-8127-5a4224d4216f.png)

* lihat list branch

     git branch -a

![e](https://user-images.githubusercontent.com/111742726/186942107-8401e441-d358-46d2-8d50-9c8afb5b5d1e.png)


![d](https://user-images.githubusercontent.com/111742726/186942243-34dae1b0-847d-4b6e-92ae-4da55e410f05.png)


