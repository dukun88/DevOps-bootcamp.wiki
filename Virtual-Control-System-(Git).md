# Node.js On Github


* Buat Repo baru di [Github](github.com)

* Buat folder untuk Nodejs projects

            mkdir simple-app-nodejs-dw && cd
         
* Buat file app.js

            sudo nano app.js

* Masuk ke gitbash shell
 
            ssh git@accountname.beanstalkapp.com

* Konfigurasi Github

            git config --global user.name "username"
            git config --global user.email "your_email@youremail.com"

* Inisialisasi Github

            git init

* Tambahkan Note ke dalam README.md

            echo "Nodejs simple app" >> README.md

* Stage semua file 
   
            git add .

* Commit dengan pesan 
 
            git commit -m "File Development" 

* Remote ke akun github

            git remote add origin 


## Development

* Buat dan masuk brach development

            git branch -m development

* Push ke branch development

            git push origin development 

* Cek status git

            git status

## Staging

* Buat branch Staging