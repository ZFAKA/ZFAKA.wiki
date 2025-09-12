# 友情提示：1.3.8以后的版本新增了后台配置选项，邮箱发送方式：系统自动/定时计划；如果选了系统自动，就不需要配置计划任务了

> 注意：如果当前环境中安装了多个PHP版本，请把计划任务脚本中的 php 替换成当前项目运行php版本的路径

待安装完毕后，在计划任务，手工添加添加计划任务

# 单一php版本环境下(以下代码仅供参考)：

> 以下代码中/alidata/wwwroot/faka.zlkb.net/部分请替换成自己的真实项目路径

```
*/5 * * * * php -q /alidata/wwwroot/faka.zlkb.net/public/cli.php request_uri="/crontab/sendemail/index"
```

# 多php版本环境下(以下代码仅供参考)：

> 以下代码中/alidata/wwwroot/faka.zlkb.net/部分请替换成自己的真实项目路径

> /www/server/php/71/bin/php请替换成当前项目所依赖的php版本绝对路径

```
*/5 * * * * /www/server/php/71/bin/php -q /alidata/wwwroot/faka.zlkb.net/public/cli.php request_uri="/crontab/sendemail/index"
```