## วิธีการทำการ deploy ในระบบ EC2 
คำสั่งที่ใช้ใน command line
1. เชื่อมต่อ shell server แบบเข้ารหัสความปลอดภัยของ ec2
2. sudo yum update -y
3. sudo amazon-linux-extras install epel -y
4. sudo yum -y --enablerepo=epel install nodejs npm
5. sudo yum install git
6. git clone https://github.com/pare-png/cantdoitbutmustdoit.git
7. ls
8. cd cantdoitbutmustdoit
9. node -v
10. npm -v
11. curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.34.0/install.sh | bash
12. . ~/.nvm/nvm.sh
13. nvm install node
14. npm -v
15. npm i จากนั้นดูที่ => **วิธีการตั้งค่า port ของเราเองใน EC2** - ข้อ 1
16. npm run lint
17. npm run dev => **วิธีการตั้งค่า port ของเราเองใน EC2** - ข้อ 2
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
  