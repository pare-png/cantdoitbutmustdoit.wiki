## วิธีการทำการ deploy ในระบบ EC2 
การที่ใช้คำสั่ง
1. เข้า ec2
2. sudo yum update -y
3. sudo amazon-linux-extras install epel -y
4. sudo yum -y --enablerepo=epel install nodejs npm
5. sudo yum install git
6. git clone 
6. ls
7. cd cantdoitbutmustdoit
8. node -v
9. npm -v
10. curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.34.0/install.sh | bash
11. . ~/.nvm/nvm.sh
12. nvm install node
13. npm -v
14. npm i
15. npm run lint
16. npm run dev
## วิธีการตั้งค่า post ของเราเองใน EC2
-Instances-> Security -> Security groups ->Edit inbound rules -> Add rule ->Type : customTCP -> save
                                                                            post range :8080
                                                                            Source : custom
-เปิดแท็บบน google + copy PublicIPv4 address
