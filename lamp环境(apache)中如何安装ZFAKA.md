写在前面：这个教程是按照 **Ubuntu 20.04** 来写的，如果你是其它版本或者其它Linux发行版，一些步骤可能需要你自己随机应变  
## 1.更新Ubuntu软件源  
`sudo apt update && sudo apt upgrade -y`  
## 2.安装Apache2  
`sudo apt install apache2 -y`  
如果一切正常，用以下命令查看，Apache2应该是active(running)的状态  
`sudo systemctl status apache2`  
或者  
`sudo service apache2 status`  
## 3.安装 PHP 及必要扩展  
`sudo apt install php php-mysql php-curl php-gd php-mbstring php-xml php-zip php-json libapache2-mod-php -y`  

查看php版本：  
`php -v`  

以下步骤以php 7.4为例  
## 4.安装MySQL数据库  
`sudo apt install mysql-server`  

启动MySQL并设置开机自启：  
```
sudo systemctl start mysql  
sudo systemctl enable mysql
```  
初始化MySQL安全配置（设置root密码、移除匿名用户等）：  
`sudo mysql_secure_installation`  

然后按照提示操作：
* 启用密码验证（Y）
* 设置数据库root密码
* 移除匿名用户（Y）
* 禁止数据库root远程登录（Y）
* 删除test数据库（Y）
* 重新加载权限表（Y）  

如果你安装的MySQL没有提示你设置数据库root密码的步骤，可以用以下步骤设置：  

登录数据库（此时root密码应该是空白）：  
`sudo mysql -u root`  

进入 MySQL 命令行后，执行以下命令修改 root 密码：  
`ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '这里替换成你要的密码';`  

刷新：  
`FLUSH PRIVILEGES;`  

然后退出MySQL命令行  
## 5.配置MySQL数据库  
登录MySQL：  
`sudo mysql -u root -p`  
然后输入刚刚设置的密码  

创建 ZFAKA 专用数据库和用户，以下命令在 MySQL 命令行中执行：  

创建数据库（自己决定数据库名称，如zfaka_db）：  
`CREATE DATABASE zfaka_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;`  
创建用户（自己决定用户名和密码，如user_zfaka和Abc123456!）：  
`CREATE USER 'user_zfaka'@'localhost' IDENTIFIED BY 'Abc123456!';`  
授权用户访问数据库：  
`GRANT ALL PRIVILEGES ON zfake_db.* TO 'user_zfaka'@'localhost';`  
刷新权限：  
`FLUSH PRIVILEGES;`  
退出MySQL：  
`exit;`  
## 6.部署 ZFAKA 代码  
进入Apache网站根目录：  
`cd /var/www/html`  

下载ZFAKA（若无法访问github，可以从演示站下载）：  
`wget https://github.com/ZFAKA/ZFAKA/archive/refs/heads/main.zip -O zfaka.zip`  

解压并移动文件：  
```  
sudo unzip zfaka.zip
sudo mv ZFAKA-main/* .  # 将解压后的文件移动到当前目录（/var/www/html）
sudo rm -rf zfaka.zip ZFAKA-main  # 清理  
```  
调整文件权限：  
`sudo chown -R www-data:www-data /var/www/html`  

赋予目录写入权限：  
`sudo chmod -R 755 /var/www/html`  

配置 ZFAKA 核心文件：  
`sudo mv /var/www/html/conf/application.ini.new /var/www/html/conf/application.ini`

## 7.配置 Apache 服务器  

启用 Apache 重写模块（伪静态支持）：  
```
sudo a2enmod rewrite  # 启用mod_rewrite模块
sudo systemctl restart apache2  # 重启Apache
```  

配置虚拟主机：  
`sudo nano /etc/apache2/sites-available/zfaka.conf`  

粘贴以下内容（替换your_domain.com为你的域名或服务器 IP）：  
```
<VirtualHost *:80>
    ServerName your_domain.com
    DocumentRoot /var/www/html/public

    <Directory /var/www/html/public>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/zfaka_error.log
    CustomLog ${APACHE_LOG_DIR}/zfaka_access.log combined
</VirtualHost>
```  
保存退出  

启用虚拟主机并禁用默认站点：  
```
sudo a2ensite zfaka.conf  # 启用配置
sudo a2dissite 000-default.conf  # 禁用默认站点
sudo systemctl restart apache2  # 重启Apache
```  

如果启动Apache报错，可以用下面命令检查一下配置：  
`sudo apache2ctl configtest`  
## 8.安装PHP YAF扩展  
安装pecl（PHP扩展管理工具）：  
`sudo apt install php-pear php-dev -y`  

通过pecl安装YAF  
`sudo pecl install yaf`  

启用YAF扩展，注意这里的路径与你的php版本有关：  
```
sudo echo "extension=yaf.so" >> /etc/php/7.4/apache2/php.ini
sudo echo "yaf.use_namespace=1" >> /etc/php/7.4/apache2/php.ini
```  

然后重启Apache  
## 9.访问ZFAKA站点并完成剩余安装流程  

剩下的步骤就是在ZFAKA安装页面按照提示完成安装，可以参照宝塔环境教程内的内容