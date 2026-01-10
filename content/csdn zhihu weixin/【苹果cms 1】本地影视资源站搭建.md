linux 上宝塔 和 1panel 搭建的教程很多，这是 win 本地搭建 maccms 的教程
## maccms
https://github.com/magicblack/maccms10
https://www.maccms.la/guide/getting-started
## phpstudy
https://www.xp.cn/php-study

### 启动 mysql apache

![](https://raw.githubusercontent.com/LesslsMore/blog-img/master/picgo/20250409191122.png)
### 创建网站

将 maccms 源码放入图中根目录
 
![](https://raw.githubusercontent.com/LesslsMore/blog-img/master/picgo/20250409191243.png)

## 安装
http://localhost/install.php
配置数据库，

```js
./application/database.php 
存放配置数据库的信息

return [
    // 数据库类型
    'type'            => 'mysql',
    // 服务器地址
    'hostname'        => '127.0.0.1',
    // 数据库名
    'database'        => 'maccms10',
    // 用户名
    'username'        => 'root',
    // 密码
    'password'        => 'root',
    // 端口
    'hostport'        => '3306',
```
## 模板
### mytheme
https://github.com/LesslsMore/template
完全破解，无需 SG Loaders(SG11)解密组件
放入 ./template 文件夹
### admin.php
重命名后，打开对应网址
http://localhost/admin.php

图中修改网站模板和手机模板

![](https://raw.githubusercontent.com/LesslsMore/blog-img/master/picgo/20250409192534.png)

### 主页
http://localhost/
图中数据为视频采集后的
![](https://raw.githubusercontent.com/LesslsMore/blog-img/master/picgo/20250409192748.png)
## 赞赏

如果觉得有价值，赞赏当然最好了，转发分享也不错

![](https://raw.githubusercontent.com/LesslsMore/blog-img/master/picgo/%E8%B5%9E%E8%B5%8F.png)

