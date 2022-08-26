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

![9](https://user-images.githubusercontent.com/111742726/186888657-5b69c263-bd05-4aae-b981-bc305775fc60.png)






## Staging

* Buat branch Staging