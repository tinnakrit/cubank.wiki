# CU BANK Project
Code: https://github.com/tinnakrit/cubank
### ขั้นตอนการติดตั้งโปรแกรม
1. ติดตั้ง Visual Studio Code [(download)](https://code.visualstudio.com/)
2. ติดตั้ง Docker Desktop [(download)](https://www.docker.com/products/docker-desktop)
3. เรียกโปรแกรม Docker Desktop จากนั้นเปิดหน้า **Dev Environments**
4. กดปุ่ม Create Environment จากนั้นกดปุุ่ม Get Started
5. ในส่วน Choose source ให้เลือกข้อ Existing Git Repo
6. ในส่วน Enter the Git Repository ให้กรอก https://github.com/tinnakrit/cubank จากนั้นกด Continue
7. Docker Desktop จะทำการสร้าง Container ติดตั้งโปรแกรมที่จำเป็น รวมถึง Pull source code มาจาก Repository เมื่อขั้นตอนเสร็จสิ้น ให้กด Continue
8. Docker Desktop จะสร้าง Container ทั้งหมด 3 Instance คือ database (mariadb) phpmyadmin และโปรแกรม CU BANK จากนั้นให้กด Done
9. กด OPEN IN VSCODE ที่ Container cubank เพื่อเปิดดู Source Code ของโปรเจค
10. คลิกขวา เลือก Open in Integrated Terminal
12. พิมพ์คำสั่ง `service apache2 start` ใน Terminal เพื่อสั่ง Run โปรแกรม


