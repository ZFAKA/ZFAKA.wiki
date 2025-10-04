# 1.安装宝塔
> 参考：[https://www.bt.cn/new/download.html](https://www.bt.cn/new/download.html)

选择Windows面板下载，然后将安装包复制到Windows Server服务器上进行安装，安装完成后记住面板的外网ipv4面板地址和账号密码

# 2.访问宝塔面板并安装PHP、MySQL、phpMyAdmin和Nginx

初次访问宝塔面板时，宝塔会提供三个选项，请选**Nginx套件**，如果想后面再安装可在宝塔面板里的**软件商店**里搜索安装  
PHP请选择7.2以上的版本，MySQL选择5.x的版本

<img width="800" alt="zfaka-win-install1" src="https://github.com/user-attachments/assets/e6be7d54-68ca-4b64-a8b9-0631efaf57aa" />

# 3.添加网站

> 宝塔面板->网站->添加站点

注意请正确填写域名，或者填写 **ip:端口** 形式的地址，然后**数据库选择MySQL**

<img width="800" alt="zfaka-win-install2" src="https://github.com/user-attachments/assets/48c05190-0799-452e-91ba-8abc36f7d1c0" />

# 4.解压安装包到网站目录

> 解压安装包，然后将**ZFAKA-main**目录下所有内容都移动到网站目录下

<img width="800" alt="zfaka-win-install5" src="https://github.com/user-attachments/assets/71a0451e-ca5c-45e8-b4db-fbc3faf3b6e6" />

> 最后网站目录看起来应该是这样的

<img width="800" alt="zfaka-win-install6" src="https://github.com/user-attachments/assets/d6caea3b-203c-40c7-b694-b459044cab0f" />

# 5.修改运行目录为public

> 宝塔面板->网站->设置->网站目录

<img width="800" alt="zfaka-win-install7" src="https://github.com/user-attachments/assets/28c43b05-f600-41a6-85e3-708fd7e40ba7" />

# 6.添加伪静态规则

> 宝塔面板->网站->设置->伪静态

```
      location / {
                if (!-e $request_filename) {
                        rewrite ^/(.*)$ /index.php?$1 last;
                }
        }
```

<img width="800" alt="c5e94a9508044ff791801ee646247ec0" src="https://github.com/user-attachments/assets/621af0fa-69ff-4eb9-8aa9-21d62f17ced5" />

# 7.为PHP安装YAF扩展

在宝塔的软件商店里找到你使用的PHP，进入设置->安装扩展->找到YAF并安装

<img width="800" alt="zfaka-win-install8" src="https://github.com/user-attachments/assets/e2178ff9-3e3d-4a7d-8189-a2f1158c72a1" />

# 8.YAF配置开启命名空间 yaf.use_namespace=1

在宝塔的软件商店里找到你使用的PHP，进入设置->配置文件，拉到底部添加一行

```yaf.use_namespace=1```

<img width="800" alt="zfaka-win-install9" src="https://github.com/user-attachments/assets/69cc0cb9-a71f-4465-865c-a157658fca23" />

# 9.重命名application.ini.new为application.ini

进入站点conf目录下，将application.ini.new文件名重命名为application.ini

# 10.关闭PATH_INFO

进入宝塔软件安装目录下的nginx\conf\php，找到并编辑对应php版本的.conf文件，例如这里我用的是php7.3，那么就用记事本打开73.conf

<img width="800" alt="zfaka-win-install10" src="https://github.com/user-attachments/assets/31ec76f5-1d26-4aaa-88c5-8443f9003fb1" />

然后在```fastcgi_param PATH_INFO $fastcgi_path_info;``` 这一行前面加个#号，然后保存更改

# 11.重启nginx和PHP

在宝塔面板内的软件商店内打开已安装的nginx和PHP，然后点击重启按钮重启它们

# 12.访问网站，进入安装流程

> 安装过程中要求输入数据库名、数据库账号和密码时可在宝塔面板->数据库内查看

<img width="800" alt="14768d576e3a48108c2e69d7aff1365d" src="https://github.com/user-attachments/assets/0bac496e-701c-43c9-b766-7ed4bbf128a4" />

环境检测

<img width="800" alt="zfaka-win-install11" src="https://github.com/user-attachments/assets/8ef01d01-c2a2-477f-9ec4-3dbc541b8a75" />

输入数据库配置

<img width="800" alt="f78b68cdc9f749f3a5c1b9fa11d7bf84" src="https://github.com/user-attachments/assets/22bbf0d9-8b8f-4a7f-9ed6-7003e13aa4b0" />

安装完成，请访问网站后台修改管理员账号和密码

默认管理员：demo@demo.com

默认密码：123456


