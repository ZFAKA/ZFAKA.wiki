# 1.安装lnmp套件

> **参考：[https://lnmp.org/install.html](https://web.archive.org/web/20230214192508/https://lnmp.org/install.html)**

# 2.添加vhost
![alt](https://image.uzhifu.net/images/1757622634745_ffd0c91c41b9d563130609f4eda7a094.png)

# 3.修改对应的nginx配置

> **修改 vhost 配置，并添加 rewrite 规则**

```nginx
location / {
    if (!-e $request_filename) {
        rewrite ^/(.*)$ /index.php?$1 last;
    }
}

```

![alt]# (https://image.uzhifu.net/images/1757624714328_9782b531899ffc3080203bca9050045b.png)
![alt](https://image.uzhifu.net/images/1757624536908_4b12fe7c87210b0b5ab02021c3d29c5f.png)

# 4.取消path_info

> 检查vhost配置，如果存在 include enable-php-pathinfo.conf，请替换成include enable-php.conf

# 5.取消防跨站攻击(open_basedir)

![alt](https://image.uzhifu.net/images/1757624972525_d49b00aec23b3eaaddb287fe687b3ce6.png)