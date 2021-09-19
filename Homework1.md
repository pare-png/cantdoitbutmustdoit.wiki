## วิธีการทำการ deploy ในระบบ EC2 
คำสั่งที่ใช้ใน command line
1. เข้า ec2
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
15. npm i
16. npm run lint
17. npm run dev
## วิธีการตั้งค่า post ของเราเองใน EC2
-Instances-> Security -> Security groups ->Edit inbound rules -> Add rule ->Type : customTCP -> save
                                                                            post range :8080
                                                                            Source : custom
-เปิดแท็บบน google + copy PublicIPv4 address:8080 

![](https://github.com/pare-png/cantdoitbutmustdoit/commit/fcf8fd53dd96dcb592508dfd0924319b56a91e73)

