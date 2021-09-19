Welcome to the cantdoitbutmustdoit wiki!
วิธีการทำการ deploy ในระบบ EC2 
การที่ใช้คำสั่ง
1. เข้า ec2
2. sudo yum update -y
3. sudo amazon-linux-extras install epel -y
4. sudo yum -y --enablerepo=epel install nodejs npm
5. sudo yum instll git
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
วิธีการตั้งค่า post ของเรสเองใน EC2
![](file:///D:/year%203_1/cs360/jspaint/LINE_ALBUM_jspaint%20deploy%20(ec2)_210919_0.jpg)
