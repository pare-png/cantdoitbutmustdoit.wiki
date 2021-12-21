## วิธีการทำการ Deploy แบบ Manual ในระบบ EC2 
คำสั่งที่ใช้ใน command line
1. ssh เชื่อมต่อ shell server แบบเข้ารหัสความปลอดภัยของ ec2
2. sudo yum update -y คือ การ update ระบบ
3. sudo amazon-linux-extras install epel -y คือ การติดตั้งระบบปฏิบัติการ Linux จาก Amazon Web Services (AWS) และ Extra Packages สำหรับ Enterprise Linux
4. sudo yum -y --enablerepo=epel install nodejs npm คือ การติดตั้ง node.js บน EC2
5. sudo yum install git คือ การติดตั้ง git
6. git clone https://github.com/pare-png/cantdoitbutmustdoit.git คือ git clone เป็นการก้อปปี้โปรเจคจำลอง เรียกว่า local repository มาจากโปรเจคหลักที่เรียกว่า remote repository โดยเราจะสามารถเปลี่ยนแปลงไฟล์ในโปรเจคจำลองนี้ได้โดยที่ไม่กระทบโปรเจคหลัก 
7. ls คือ คำสั่งที่เเสดงข้อมูลภายใน Directory
8. cd cantdoitbutmustdoit คือ ถ้าพิมพ์ cd ตามด้วย path ก็คือจะเปลี่ยนจาก directory ปัจจุบันไปยัง path นั้น ๆ
9. node -v คือ การเช็ค version ของ  node
10. npm -v คือ การเช็ค version ของ npm หรือ Node Package Manager เป็นเครื่องมือในการจัดการกับ package ของ Node.js โปรเจค ซึ่งถูกเขียนด้วยภาษา JavaScript
11. curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.34.0/install.sh | bash คือ curl เป็นเครื่องมือแบบไม่ต้องมีหน้า Graphic User Interface ที่เอาไว้รับ/ส่งข้อมูลจาก Server ผ่านโปรโตคอลต่างๆ
12. . ~/.nvm/nvm.sh คือ เรียกรัน bash script เพื่อทำการติดตั้ง nvm หรือ อัปเดต
13. nvm install node คือ การติดตั้ง node.js (nvm ย่อมาจาก Node Version Manager)
14. npm -v คือ การเช็ค version ของ npm หรือ Node Package Manager เป็นเครื่องมือในการจัดการกับ package ของ Node.js โปรเจค ซึ่งถูกเขียนด้วยภาษา JavaScript
15. npm i คือ การติดตั้ง npm หรือ Node Package Manager เป็นตัวที่ใช้ในการ ติดตั้ง อัปเดต ลบ หรือจัดการแพ็กเกจ หรือโมดูลต่าง ๆ ที่เกี่ยวข้องกับ Node.js (i ย่อมาจาก install)
    จากนั้นดูที่ **วิธีการตั้งค่า port ของเราเองใน EC2** - ข้อ 1
16. npm run lint คือ การรัน ตัว eslint ที่เป็นเครื่องมือที่ช่วยการวิเคราะห์โครงสร้างของ Code ซึ่งมักใช้เพื่อค้นหารูปแบบของปัญหาที่อาจะเกิดขึ้น
17. npm run dev คือ การเรียกคำสั่งรัน เพื่อ build web application อย่างคร่าวๆ ที่ยังไม่เป็น product
    จากนั้นดูที่ **วิธีการตั้งค่า port ของเราเองใน EC2** - ข้อ 2
## วิธีการตั้งค่า port ของเราเองใน EC2
1. Instances -> Security -> Security groups ->Edit inbound rules -> Add rule ->Type : custom TCP                                                                 , port range : 8080, Source : Anywhere-IPv4, CIDR blocks : 0.0.0.0/0 -> save
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/d1cb765971679887e457437322fe0b6670fa0d0c/wiki_images/21.jpg)
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/d1cb765971679887e457437322fe0b6670fa0d0c/wiki_images/22.jpg)
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/d1cb765971679887e457437322fe0b6670fa0d0c/wiki_images/23.jpg)
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/d1cb765971679887e457437322fe0b6670fa0d0c/wiki_images/24.jpg)
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/d1cb765971679887e457437322fe0b6670fa0d0c/wiki_images/25.jpg)
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/d1cb765971679887e457437322fe0b6670fa0d0c/wiki_images/26.jpg)
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/54eeb1331d5cd63db35ca2a74c8e0e9b54d26037/wiki_images/27.jpg)
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/d1cb765971679887e457437322fe0b6670fa0d0c/wiki_images/28.jpg)
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/d1cb765971679887e457437322fe0b6670fa0d0c/wiki_images/29.jpg)
  
  
2. Instance ID -> copy PublicIPv4 address + เปิดแท็บบน google จากนั้นวาง PublicIPv4 address ต่อด้วย :8080
   
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/d1cb765971679887e457437322fe0b6670fa0d0c/wiki_images/30.jpg)
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/d1cb765971679887e457437322fe0b6670fa0d0c/wiki_images/31.jpg)
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/d1cb765971679887e457437322fe0b6670fa0d0c/wiki_images/32.jpg)
  
  
## Deploy and Result
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/main/wiki_images/1.jpeg)
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/main/wiki_images/2.jpeg)
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/main/wiki_images/3.jpeg)
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/main/wiki_images/4.jpeg)
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/main/wiki_images/5.jpeg)
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/main/wiki_images/6.jpeg)
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/main/wiki_images/7.jpeg)
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/main/wiki_images/8.jpeg)
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/main/wiki_images/9.jpeg)
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/main/wiki_images/10.jpeg)
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/main/wiki_images/11.jpeg)
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/main/wiki_images/12.jpeg)
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/main/wiki_images/13.jpeg)
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/main/wiki_images/14.jpeg)
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/main/wiki_images/15.jpeg)
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/main/wiki_images/16.jpeg)
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/main/wiki_images/17.jpeg)
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/main/wiki_images/18.jpeg)
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/main/wiki_images/19.jpeg)
  
![](https://github.com/pare-png/cantdoitbutmustdoit/blob/main/wiki_images/20.jpeg)
  