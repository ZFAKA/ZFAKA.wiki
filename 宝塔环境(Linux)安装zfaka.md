# 1.安装宝塔
> 参考：[https://www.bt.cn/new/download.html](https://www.bt.cn/new/download.html)

选择Linux面板->安装免费版，复制页面内提供的安装代码在服务器中执行，安装完成后记住面板的外网ipv4面板地址和账号密码

# 2.访问宝塔面板并安装PHP、MySQL、phpMyAdmin和Nginx

在宝塔面板->软件商店内搜索并安装

其中PHP选择7.0以上版本，Mysql选择 5.x，Nginx随意，推荐1.18.0

# 3.添加网站

> 宝塔面板->网站->添加站点

注意请正确填写域名，或者填写 **ip:端口** 形式的地址，然后**数据库选择MySQL**

<img width="800" alt="377ad2e3bb9446849efa7cbe7449c874" src="https://github.com/user-attachments/assets/d2714551-69d1-40e4-85c1-ef3503c998d5" />

# 4.解压安装包到网站目录（可在宝塔面板内操作）

> 解压安装包，然后将**ZFAKA-main**目录下所有内容都移动到网站目录下

> 最后网站目录看起来应该是这样的

<img width="800" alt="428b7d674ecf499bb520f3e011600ba2" src="https://github.com/user-attachments/assets/31698c2c-edb5-47ef-ac48-7c64d0fd7f23" />

# 5.修改运行目录为public

> 宝塔面板->网站->设置->网站目录

<img width="800" alt="5700ef7fc9ab4f7eb58484d438a52a65" src="https://github.com/user-attachments/assets/cc724809-d300-4eab-8b40-ff15382d6b54" />

# 6.添加伪静态规则

> 宝塔面板->网站->设置->伪静态

```
      location / {
                if (!-e $request_filename) {
                        rewrite ^/(.*)$ /index.php?$1 last;
                }
        }
```

<img width="800" alt="c5e94a9508044ff791801ee646247ec0" src="https://github.com/user-attachments/assets/5537fa20-69e7-4f57-98da-4ad5b908efc9" />

# 7.为PHP安装YAF扩展

在宝塔的软件商店里找到你使用的PHP，进入设置->安装扩展->找到YAF并安装

<img width="800" alt="64b10ef821874e7db418bdb591660a13" src="https://github.com/user-attachments/assets/c0e4e7ff-4c64-4ad1-bf5c-64ca198455ea" />

# 8.YAF配置开启命名空间 yaf.use_namespace=1

在宝塔的软件商店里找到你使用的PHP，进入设置->配置文件，拉到底部添加一行

```yaf.use_namespace=1```

<img width="800" alt="bd8f98838ebe4c8784e6315d72ebb9bf" src="https://github.com/user-attachments/assets/f2a69211-4796-4032-84a8-0dd1754aa455" />

# 9.进入站点conf目录下，将application.ini.new文件名重命名为application.ini

完成后在PHP设置里点击重启按钮，重启PHP

# 10.访问网站，进入安装流程

> 安装过程中要求输入数据库名、数据库账号和密码时可在宝塔面板->数据库内查看

<img width="800" alt="14768d576e3a48108c2e69d7aff1365d" src="https://github.com/user-attachments/assets/1d13bc9f-5a22-4590-aec9-54a292da4554" />

环境检测

<img width="800" alt="187cb0010daa480d88c4e563119f917f" src="https://github.com/user-attachments/assets/e851b007-5f0f-4628-b9bc-db62fd23c6b8" />

输入数据库配置

<img width="800" alt="f78b68cdc9f749f3a5c1b9fa11d7bf84" src="https://github.com/user-attachments/assets/fa34fc48-99ec-46f2-9875-7ac4fd117eac" />

安装完成，请访问网站后台修改管理员账号和密码

默认后台路径：Goadmin

默认管理员：demo@demo.com

默认密码：123456

<img width="800" alt="a340dd794fa74560956791f152637883" src="https://github.com/user-attachments/assets/ea9acb49-1768-4c88-98dc-fe9b81f631ad" />

# 11.若网站报错，可以尝试关闭PATH_INFO

编辑 /www/server/nginx/conf/enable-php-73.conf，这里用的是PHP7.3，如果你是其它版本则编辑对应版本的配置文件

在 ```include pathinfo.conf;``` 这一行前面加一个井号#

<img width="800" alt="034bbfafbe9149cdb4027374b615eb3f" src="https://github.com/user-attachments/assets/2748ab8d-8ccf-4cf2-b18f-9a0db097cf1f" />

然后重启PHP和Nginx，再重试