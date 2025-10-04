# 1.安装宝塔
> 参考：[https://www.bt.cn/new/download.html](https://www.bt.cn/new/download.html)

# 2.安装PHP、Mysql和Nginx

在宝塔面板->软件商店内搜索并安装

其中PHP选择7.0以上版本，Mysql选择 5.x，Nginx随意，推介1.18.0

# 3.添加网站

> 宝塔面板->网站->添加站点  
注意请正确填写域名，或者填写 **ip:端口** 形式的地址，然后数据库选择MySQL

![alt](https://image.uzhifu.net/images/1757635647025_7a82ae846a5add264d5f3035e29861c0.png)


# 4.下载代码到网站目录

> 解压后网站目录看起来应该是这样的

![alt](https://image.uzhifu.net/images/1757635941253_a7599d0f0c8692dc95fa6d4fb8abec10.png)

# 5.修改运行目录为public

![alt](https://image.uzhifu.net/images/1757636128576_adc2258cde9c12c07984e239cb759a4b.png)

# 6.添加伪静态规则

```
      location / {
                if (!-e $request_filename) {
                        rewrite ^/(.*)$ /index.php?$1 last;
                }
        }
```

![alt](https://image.uzhifu.net/images/1757636266376_c490ccced0e26065aa35c42f4603fbf6.png)

# 7.为PHP安装YAF扩展

在宝塔的软件商店里找到你使用的PHP，进入设置->安装扩展->找到YAF并安装

![alt](https://image.uzhifu.net/images/1757636621124_e7120aa7e1063f84882bbbef91c7fb3f.png)

# 8.YAF配置开启命名空间 yaf.use_namespace=1

在宝塔的软件商店里找到你使用的PHP，进入设置->配置文件，拉到底部添加一行

```yaf.use_namespace=1```

![alt](https://image.uzhifu.net/images/1757639021720_45997d6738a35491379fecabbf176e6c.png)

# 9.进入站点conf目录下，将application.ini.new文件名重命名为application.ini

完成后在PHP设置里点击重启按钮，重启PHP

# 10.访问网站，进入安装流程

> 安装过程中要求输入数据库名、数据库账号和密码时可在宝塔面板->数据库内查看

![alt](https://image.uzhifu.net/images/1757668115606_2e4fd394ee63a40182aaf8b23a5528c1.png)

环境检测

![alt](https://image.uzhifu.net/images/1757668591858_b610318c19ed0c7c7176e7b8e8be3a6e.png)

输入数据库配置

![alt](https://image.uzhifu.net/images/1757668635693_bdc52819090dc9ddabceabff921d3b28.png)

安装完成，请访问网站后台修改管理员账号和密码

默认管理员：demo@demo.com

默认密码：123456

![alt](https://image.uzhifu.net/images/1757668702208_788378bf6274e03fd2c6fe25f9f074d3.png)

# 11.若网站报错，可以尝试关闭PATH_INFO

编辑 /www/server/nginx/conf/enable-php-73.conf，这里用的是PHP7.3，如果你是其它版本则编辑对应版本的配置文件

在 ```include pathinfo.conf;``` 这一行前面加一个井号#

![alt](https://image.uzhifu.net/images/1757638222294_267635cdba6a789b23c425ad96af9f6e.png)

然后重启PHP，再重试