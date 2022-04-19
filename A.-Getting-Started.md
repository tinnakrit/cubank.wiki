# ขั้นตอนการติดตั้งโปรแกรม
1. ติดตั้ง Visual Studio Code [(download)](https://code.visualstudio.com/)
2. ติดตั้ง Docker Desktop [(download)](https://www.docker.com/products/docker-desktop)
3. เรียกโปรแกรม Docker Desktop จากนั้นเปิดหน้า **Dev Environments**
![Tutorial Step 3](https://user-images.githubusercontent.com/34805952/164030008-8643a782-0d70-48ac-9dd2-5d42f96f9fe2.png)
4. กดปุ่ม Create Environment จากนั้นกดปุ่ม Get Started
![Tutorial Step 4](https://drive.google.com/uc?id=1iwxUIXrhd25ebzVjXjaKxP0X06y6-zcZ)
5. ในส่วน Choose source ให้เลือกข้อ Existing Git Repo
6. ในส่วน Enter the Git Repository ให้กรอก https://github.com/tinnakrit/cubank จากนั้นกด Continue
![Tutorial Step 5-6](https://drive.google.com/uc?id=12p9_08oLdGf34RC7etWqzP5FkOc4nVZd)
7. Docker Desktop จะทำการสร้าง Container ติดตั้งโปรแกรมที่จำเป็น รวมถึง Pull source code มาจาก Repository เมื่อขั้นตอนเสร็จสิ้น ให้กด Continue
![Tutorial Step 7](https://drive.google.com/uc?id=1Sw5Gz5_haCfaQU57-E_VBsRDogXSjTMU)
8. Docker Desktop จะสร้าง Container ทั้งหมด 3 Instance คือ database (mariadb) phpmyadmin และโปรแกรม CU BANK จากนั้นให้กด Done
![Tutorial Step 8](https://drive.google.com/uc?id=1reWpJkn47ZJXa2USOPOQZpRDjKQ34Dzd)
9. กด OPEN IN VSCODE ที่ Container cubank เพื่อเปิดดู Source Code ของ Project
![Tutorial Step 9](https://drive.google.com/uc?id=1C292ReG589FvJtS1W6OvSybJbgjBiter)
10. คลิกขวา เลือก Open in Integrated Terminal
![Tutorial Step 10](https://drive.google.com/uc?id=1kqofyIRxCrwMSNEgHnOcqUs5cuMkcLIL)
11. พิมพ์คำสั่ง `service apache2 start` ใน Terminal เพื่อสั่ง Run โปรแกรม
![Tutorial Step 11](https://drive.google.com/uc?id=1lSdrI3l9iIjZGg-EHwEF_UrthsB1yoWV)
12. เปิด http://localhost:3000 ใน Browser
![Tutorial Step 12](https://drive.google.com/uc?id=1Kik-ak209T7o-f48RoyxbQK4u6YUzmXd)

# การเชื่อมต่อฐานข้อมูล

```sql
CREATE TABLE `integration`.`ACCOUNT` ( `no` CHAR(10) NOT NULL , `pin` CHAR(4) NOT NULL , `name` CHAR(50) NOT NULL , `balance` INT NOT NULL DEFAULT '0' , `waterCharge` INT NOT NULL DEFAULT '0' , `electricCharge` INT NOT NULL DEFAULT '0' , `phoneCharge` INT NOT NULL DEFAULT '0' , UNIQUE `account no` (`no`)) ENGINE = InnoDB;
INSERT INTO `ACCOUNT` (`no`, `pin`, `name`, `balance`, `waterCharge`, `electricCharge`, `phoneCharge`) VALUES ('1234567890', '1234', 'Tester', '0', '0', '0', '0');
```