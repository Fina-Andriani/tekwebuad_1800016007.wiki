1.	Buatlah halaman baru pada Angular
2.	Buat navigasi untuk mengarahkan ke halaman baru tersebut, dan kembali ke halaman semula
Jawab :
a.Pertama membuat halam utama dengan script seperti gambar dibawah ini.
![1](https://user-images.githubusercontent.com/62319630/77945583-12696700-72eb-11ea-9288-a6d96449c3a9.PNG)
![10](https://user-images.githubusercontent.com/62319630/77945982-c3700180-72eb-11ea-9db0-54133e864214.PNG)

b. Mengetikan script pada file app.componet.html seperti gambar dibawah ini
![2](https://user-images.githubusercontent.com/62319630/77945588-1301fd80-72eb-11ea-8569-6b19792b9bdb.PNG)
c.Membuat halaman baru dengan nama home dengan mengetikan ng generate component pages/home
![3](https://user-images.githubusercontent.com/62319630/77945593-14cbc100-72eb-11ea-836c-1838776d8087.PNG)
d.Mengatur app.routing.module.ts dengan script seperti dibawah ini
![4](https://user-images.githubusercontent.com/62319630/77945598-15fcee00-72eb-11ea-8e67-5fc8cd6237e9.PNG)
e.Membuat halaman baru pada folder tekweb1800016007 dengan nama home.student dan teacher seperti gambar dibawah ini
![5](https://user-images.githubusercontent.com/62319630/77945563-0bdaef80-72eb-11ea-8e41-6515a7bb9622.PNG)
f. pada cmd ketikan perintah ng generate componen pages/student dan ng generate component pages/teacher, seperti gambar dibawah ini
![5a](https://user-images.githubusercontent.com/62319630/77945569-0da4b300-72eb-11ea-8c83-d06a437586ba.PNG)
g. dan juga menambahkan pada file app.routing.module.ts dengan perintah seperti gamabr dibawah ini
![6](https://user-images.githubusercontent.com/62319630/77945571-0ed5e000-72eb-11ea-8ff3-2ad2569d4bab.PNG)
h.Menambahkan juga halaman Student dan teacher pada file app.component.html
![7](https://user-images.githubusercontent.com/62319630/77945575-0f6e7680-72eb-11ea-8990-f74c59d382b4.PNG)
i. dan juga mengimpor halaman pada file app.module.ts dengan mengetikan perintah : import { HomeComponent } from './pages/home/home.component';
import { StudentComponent } from './pages/student/student.component';
import { TeacherComponent } from './pages/teacher/teacher.component';
![8](https://user-images.githubusercontent.com/62319630/77945577-109fa380-72eb-11ea-995b-b0197bfb7e4f.PNG)
j. maka untuk melihat hasil nya dengan mengecek localhost:4200 pada google seperti gambar dibawah ini
![9](https://user-images.githubusercontent.com/62319630/77945580-11383a00-72eb-11ea-93c0-d9af31197905.PNG)

Cara untuk mengupload file project pada github
![12](https://user-images.githubusercontent.com/62319630/77976799-267f8980-7328-11ea-87c0-7ff9c536e7bc.PNG)
![13](https://user-images.githubusercontent.com/62319630/77976775-18316d80-7328-11ea-9cf9-58edd557d537.PNG)
![14](https://user-images.githubusercontent.com/62319630/77976789-23849900-7328-11ea-8956-655fda8d82cc.PNG)
![15](https://user-images.githubusercontent.com/62319630/77976796-25e6f300-7328-11ea-9c0f-44003263846d.PNG)
