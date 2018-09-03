## 事前準備 - 安裝
1. 開啟command line 視窗

2. 更新yum `sudo yum update`

3. 下載MySQL 5.7 RPM檔案 `wget https://dev.mysql.com/get/mysql57-community-release-el7-9.noarch.rpm`

4. 解壓縮MySQL 5.7 RMP檔案 `sudo rpm -ivh mysql57-community-release-el7-9.noarch.rpm`

5. 安裝MySQL 5.7 `sudo yum install mysql-server`

## 初次啟用MySQL
1. `sudo systemctl start mysqld`

2. 取得內建的root暫時密碼`sudo grep 'temporary password' /var/log/mysqld.log`

3. 修改root密碼`sudo mysql_secure_installation`
>注意，新密碼需要有大小寫英文，特殊符號及12位元

## 進入MySQL
1. `mysql -u root -p`

## 讓MySQL可以遠端登入
MySQL初始設定Root只能在localhost登入
如果有需要修改設定 請依照下面輸入

`mysql -u root -p`

Enter password:
 
`mysql> GRANT ALL ON *.* to root@'xxx.xxx.xxx.xxx' IDENTIFIED BY 'new-password';`

`mysql> FLUSH PRIVILEGES;`

`mysql> quit`