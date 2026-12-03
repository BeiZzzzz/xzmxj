---
title: 红日靶场5 打靶日志
date: 2026-12-03 20:15:00
updated: 2026-12-03 20:15:00
categories:
  - 打靶日志
tags:
  - 内网渗透
  - 靶场
  - ThinkPHP
  - MS14-058
  - Cobalt Strike
  - 域渗透
  - 黄金票据
  - 权限维持
cover: /img/mhwgon-banner.svg
description: 红日靶场5：ThinkPHP 历史 RCE 拿到 WebShell，CS 上线后 MS14-058 提权、抓取凭证，PsExec 拿下 445 开放的域控，最后做黄金票据、域账号维持并清理日志。
---

{% asset_img img1.jpg %}

开局一个thinkphp，这个有很多历史nday，利用工具扫描一波

{% asset_img img2.jpg %}

利用历史RCE getshell

{% asset_img img3.jpg %}

用哥斯拉连接，还是老三样

{% asset_img img4.jpg %}

上线cs

{% asset_img img5.jpg %}

成功上线cs，然后就是常规的内网信息收集了，一般来说要根据各种站点不同去进行相对应的信息收集

{% asset_img img6.jpg %}

{% asset_img img7.jpg %}

上传fscan文件落地，利用这些内网扫描工具去进行信息收集

{% asset_img img8.jpg %}

{% asset_img img9.jpg %}

192.168.138.136   ---》 192.168.138.138

192.168.111.150

抓取哈希需要提权，尝试其他方法去提权

{% asset_img img10.jpg %}

{% asset_img img11.jpg %}

失败了

Shell systeminfo查看一下被控主机信息，寻找可提权的漏洞

{% asset_img img12.jpg %}

找到这个MS14-058的提权漏洞

{% asset_img img13.jpg %}

成功提权

{% asset_img img14.jpg %}

利用提权后的会话进行凭证抓取

{% asset_img img15.jpg %}

进行端口扫描

发现DC

192.168.138.138且445端口开放

{% asset_img img16.jpg %}

抓取到的凭证

{% asset_img img17.jpg %}

接下来进入到横向移动拿下域控DC

之前端口扫描出，发现域控的445端口开放，而且也抓取到相关密码，可以试一下psexec横向

创建smb监听器

填写相对应的信息，进行横向移动

{% asset_img img18.jpg %}

成功拿下域控

{% asset_img img19.jpg %}

接下来做权限维持

### 黄金票据

从DC中hashdump​出krbtgt​的hash值，krbtgt​用户是域中用来管理发放票据的用户，拥有了该用户的权限，就可以伪造系统中的任意用户

{% asset_img img20.jpg %}

查找sid

{% asset_img img21.jpg %}

S-1-5-21-3388020223-1982701712-4030140183

生成黄金票据

{% asset_img img22.jpg %}

填好相对应的信息，生成成功

{% asset_img img23.jpg %}

### 添加域控账号

执行以下命令生成域用户

```text
shell net user hack 123qwe!@# /add /domain
shell net user /domain
shell net group "Domain Admins" hack /add /domain
```

## 痕迹清理

使用wevtutil进行清除

```text
wevtutil cl security//清理安全日志
wevtutil cl system//清理系统日志
wevtutil cl application//清理应用程序日志
wevtutil cl "windows powershell"//清除power shell日志
wevtutil cl Setup
```

完结！