---
title: 红日靶场3 打靶日志
date: 2026-11-28 21:40:00
updated: 2026-11-28 21:40:00
categories:
  - 打靶日志
tags:
  - 内网渗透
  - 靶场
  - Joomla
  - MySQL
  - Godzilla
  - CrossC2
  - Linux上线
cover: /img/mhwgon-banner.svg
description: 红日靶场3：从 Joomla 备份文件泄露数据库口令，改管理员密码进后台写模板马，绕过 disable_functions 后经 CrossC2 让 Linux 主机上线 CS。
---

最近有点忙乎了，考试....（少壮不努力）  还有一些事情，终于有时间继续了

开启靶机

{% asset_img img1.jpg %}

进入看到好像没啥东西啊

{% asset_img img2.jpg %}

这里看到有Remember me 还以为有shiro呢，结果是没有，继续寻找i

{% asset_img img3.jpg %}

{% asset_img img4.jpg %}

目录扫描以下看看呢，发现了这个关键的文件，访问看看

{% asset_img img5.jpg %}

这里发现了数据库的账号密码

{% asset_img img6.jpg %}

对目标进行端口扫描，可以发现目标还开启了3306端口的mysql数据库，可以尝试登录连接

{% asset_img img7.jpg %}

这里我们用这个kali上下载的这个数据库管理工具进行连接

不懂怎么下载的可以百度以下，或者问一下ai

{% asset_img img8.jpg %}

{% asset_img img9.jpg %}

这时候的思路是什么？是不是应该寻找以下管理员的账号密码。篡改管理员账号密码

然后我们来插数据

根据Joomla官网描述，将administrator的密码更改为secret即：

```text
d2064d358136996bd22421584a7cb33e:trd7TvKHx6dMeoMmBVxYmg0vuXEA4199
```

{% asset_img img10.jpg %}

执行之后修改了管理员的密码

前往

```text
http://192.168.111.20/administrator/index.php
```

账号密码登录就好了

{% asset_img img11.jpg %}

首先就是先看看后台的各个功能点，看看能不能后台getshell

主要是找到能不能增加代码，修改代码执行的功能点去操作

{% asset_img img12.jpg %}

这里找到一个可以修改代码的地方，那不就是后台getshell的点吗

{% asset_img img13.jpg %}

写入一句话木马

{% asset_img img14.jpg %}

然后要找到他相对应的绝对路径去访问

就是这个/templates/beez3/index.php

拼接上去后就是

{% asset_img img15.jpg %}

Godzilla连接以下看看

{% asset_img img16.jpg %}

可以看到是无法执行命令的，可能是那个disable_functions这个限制了无法执行命令，那么我们就要绕过这个限制去执行命令

{% asset_img img17.jpg %}

找到这个插件添加

{% asset_img img18.jpg %}

bypass成功

可以看到该服务器是linux系统

{% asset_img img19.jpg %}

那么接下来就是上线CS了，原生的CS不支持生成linux的木马载荷，那么就可以利用CrossC2 插件去实现linux的上线

{% asset_img img20.jpg %}

下载好这些，scp传输过去

{% asset_img img21.jpg %}

然后赋予对应的权限，导入cs即可

详情可以参照这个https://blog.csdn.net/m0_61867082/article/details/131386931

## CrossC2只支持反向https和正向tcp

所以我们要建立一个https的监听

这样子就可以了

......这部分忘记保存了额，，，

反正这样做到这一步上线到CS之后就轻松了很多了，接下来就是打内网信息收集---》收集到足够的信息---》找到并控制域控拿到flag

其实还是跟老打法差不多的！！！