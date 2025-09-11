# 1.下载yaf代码
> YAF官方下载地址：[http://pecl.php.net/package/yaf](https://web.archive.org/web/20230214192508/http://pecl.php.net/package/yaf)

```wget -c http://pecl.php.net/get/yaf-3.0.4.tgz```

# 2.解压
```tar zxf yaf-3.0.4.tgz```

# 3.安装
```
cd yaf-3.0.4/ && phpize
./configure --with-php-config=/usr/local/php/bin/php-config
make && make install
```
# 4.配置php.ini
```
vi /usr/local/php/etc/php.ini
#添加如下内容：
extension=yaf.so
yaf.environ='product'
yaf.use_namespace=1
```
# 5.重起php服务
```lnmp php-fpm restart```