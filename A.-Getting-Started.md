# ขั้นตอนการติดตั้งโปรแกรม
1. ติดตั้ง Visual Studio Code [(download)](https://code.visualstudio.com/)
2. ติดตั้ง Docker Desktop [(download)](https://www.docker.com/products/docker-desktop)
3. เรียกโปรแกรม Docker Desktop จากนั้นเปิดหน้า **Dev Environments**
![Tutorial Step 3](https://user-images.githubusercontent.com/34805952/164030395-1e4a76fa-5d08-4c01-aec8-1163a22f728a.png)
4. กดปุ่ม Create Environment จากนั้นกดปุ่ม Get Started
![Tutorial Step 4](https://user-images.githubusercontent.com/34805952/164030543-2a3cd4f5-a533-4e6d-ac62-8a78b8f8c116.png)
5. ในส่วน Choose source ให้เลือกข้อ Existing Git Repo
6. ในส่วน Enter the Git Repository ให้กรอก https://github.com/tinnakrit/cubank จากนั้นกด Continue
![Tutorial Step 5-6](https://user-images.githubusercontent.com/34805952/164030717-f604ee33-66ed-4ea6-9abc-75647e0965cc.png)
7. Docker Desktop จะทำการสร้าง Container ติดตั้งโปรแกรมที่จำเป็น รวมถึง Pull source code มาจาก Repository เมื่อขั้นตอนเสร็จสิ้น ให้กด Continue
![Tutorial Step 7](https://user-images.githubusercontent.com/34805952/164049328-ea8d78b2-f152-401c-ad02-76e87144742c.png)
8. Docker Desktop จะสร้าง Container ทั้งหมด 3 Instance คือ database (mariadb) phpmyadmin และโปรแกรม CU BANK จากนั้นให้กด Done
![Tutorial Step 8](https://user-images.githubusercontent.com/34805952/164049514-0453fa3c-0aab-4975-8eb0-afb295a09caf.png)
9. กด OPEN IN VSCODE ที่ Container cubank เพื่อเปิดดู Source Code ของ Project
![Tutorial Step 9](https://user-images.githubusercontent.com/34805952/164049609-d2995a39-8abe-4105-86a7-b4f33bb72754.png)
10. คลิกขวา เลือก Open in Integrated Terminal
![Tutorial Step 10](https://user-images.githubusercontent.com/34805952/164049952-1e497b82-8a4b-4504-bd53-379b7e689184.png)
11. พิมพ์คำสั่ง `service apache2 start` ใน Terminal เพื่อสั่ง Run โปรแกรม
![Tutorial Step 11](https://user-images.githubusercontent.com/34805952/164050066-0fab6e89-309c-42ac-af69-9325e942e821.png)
12. เปิด http://localhost:3000 ใน Browser
![Tutorial Step 12](https://user-images.githubusercontent.com/34805952/164050168-f0691a9c-3480-4672-b903-e47e42fff500.png)

# การเชื่อมต่อฐานข้อมูล
```sql
CREATE TABLE `integration`.`ACCOUNT` ( `no` CHAR(10) NOT NULL , `pin` CHAR(4) NOT NULL , `name` CHAR(50) NOT NULL , `balance` INT NOT NULL DEFAULT '0' , `waterCharge` INT NOT NULL DEFAULT '0' , `electricCharge` INT NOT NULL DEFAULT '0' , `phoneCharge` INT NOT NULL DEFAULT '0' , UNIQUE `account no` (`no`)) ENGINE = InnoDB;
INSERT INTO `ACCOUNT` (`no`, `pin`, `name`, `balance`, `waterCharge`, `electricCharge`, `phoneCharge`) VALUES ('1234567890', '1234', 'Tester', '0', '0', '0', '0');
```