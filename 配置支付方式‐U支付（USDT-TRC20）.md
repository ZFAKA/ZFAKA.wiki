**接入U支付之后可以用USDT收款，收款直达你的收款钱包地址，零手续费，下面是配置教程**

# 1.注册U支付账号
**U支付可免费注册和使用，不要轻信其它需要付费才能开通的平台**

**U支付官网：[U支付](https://uzhifu.net)**

注册账号，然后登录进用户主页

![jc1](https://github.com/user-attachments/assets/f0b773ba-3266-4cf0-9fdf-9343765c17f0)

# 2.配置U支付

前往 **我的店铺** → **支付设置** → **USDT(TRC20)** 配置你的参数，首先填写 **收款地址** 并 **启用支付方式**

> 填写收款地址时确保是有效的TRC20地址

![jc9](https://github.com/user-attachments/assets/16d6f335-9141-47d4-b802-d4b146141735)

接着拉到页面底部，可以看到还有 **开发者配置**

![jc16](https://github.com/user-attachments/assets/7521f05b-73fd-44f1-9814-94be15840314)

这里的 **通讯密钥** 和 **通知地址** 是需要填写的

其中 **通知地址** 这样填写：https://<你的ZFAKA网站域名>/product/notify/?paymethod=uzhifu 如：

`https://zk-cash.com/product/notify/?paymethod=uzhifu`

**通讯密钥** 需要跟你的ZFAKA后台支付设置里的密钥保持一致

**你自己生成一串密钥，注意密钥只由数字和字母组成，作为通讯密钥，然后保存配置**

# 3.激活U支付

前往 **我的店铺** → **店铺总览** ，点击 **激活商店**

激活成功后在主页可以看到你的店铺地址，这里的店铺地址为 `https://uzhifu.net/store/store-0211ec`

<img width="682" alt="uzhifu" src="https://github.com/user-attachments/assets/b57eca4b-095b-436a-92e5-7b43b2370fe4" />

# 4.配置ZFAKA
接下来配置你自己的ZFAKA网站

进入你的ZFAKA后台里的 **设置中心** → **支付设置** → **U支付** ，如果你的ZFAKA没有U支付请确保你的ZFAKA版本为1.4.6或以上

**密钥**填写第二步里你自己生成的密钥，注意要跟第二步里的 **通讯密钥** 一致

**支付网关**填写你的U支付店铺地址，如`https://uzhifu.net/store/store-0211ec`

**是否激活**选激活，然后确认修改

![jc17](https://github.com/user-attachments/assets/75f416cb-f962-4852-9d33-48998d8388af)

进入你的ZFAKA后台里的 **设置中心** → **配置中心**，翻到最后一页，将weburl的值正确设置为你的ZFAKA网站网址  

这样你的ZFAKA就成功对接U支付了，收款将直接到达你的收款钱包地址