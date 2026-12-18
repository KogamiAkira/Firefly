---
title: Cloudflare优选
image: "youxuancf/1.png"
published: 2026-12-17
description: Cloudflare优选
tags: [教程, 网络]
category: 教程, 网络
draft: false
---

### 以下为社区常用、目前仍在维护的优选 CNAME 域名，任选其一即可：
- `cf.090227.xyz`
- `cloudflare.182682.xyz`
- `cf.877774.xyz`
- `saas.sin.fan`

**一个域名也可以优选** 

## Workers优选

### 添加路由
### 区域选你要用的域名 路由直接写 你的域名 +/* 添加路由
![](youxuancf/2.png)
![](youxuancf/3.png)
**最后回到DNS里创建一条CNAME 代理关掉 保存**
![](youxuancf/4.png)
**搞定**
![](youxuancf/6.png)
![](youxuancf/27.png)
### 以上就是Workers优选教程了

~~Pages(摸索一下后面会加)~~

## R2存储桶优选
### 选择要优选的存储桶
![](youxuancf/7.png)
### 进去给存储桶绑定一个自定义域名（后面要拿它来写规则）
![](youxuancf/8.png)
### 回到给R2做解析的那个域名
 规则 -> Cloud Connector
### 选择R2
![](youxuancf/9.png)
### 选刚刚要优选的存储桶
![](youxuancf/10.png)
### 这里的Cloud Connector 名称 随便写

**字段**= `主机名`

**运算符**= `等于`

**值**= `优选的域名`
![](youxuancf/11.png)
### 部署
### 这里部署 会提示规则可能不适用于流量，这里忽略并继续部署规则即可。
![](youxuancf/12.png)
**最后回到DNS里创建一条CNAME 代理关掉 保存**
![](youxuancf/13.png)
**搞定**
![](youxuancf/14.png)
![](youxuancf/28.png)
### 以上就是R2的优选教程了

## Tunnels优选
### 需要的隧道
![](youxuancf/16.png)

### 创建两条隧道路由 一条做优选 写一条规则
![](youxuancf/18.png)
![](youxuancf/19.png)
![](youxuancf/17.png)
### 回到DNS把一条Tunnels路由记录删掉
![](youxuancf/20.png)
### 创建一条CNAME
![](youxuancf/21.png)
### 然后来到 SSL/TLS ->自定义主机名
![](youxuancf/22.png)

**回退源**= `写一个开小黄云的域名`
![](youxuancf/23.png)
### 添加主机
**自定义主机名**= `写刚刚做优选的那个`
最低TLS版本 = `保持默认` 证书 = `保持默认` 证书验证方式 =`选HTTP验证`
自定义源服务器 =`写另一条Tunnel的域名`
![](youxuancf/24.png)
**搞定**
![](youxuancf/25.png)
![](youxuancf/26.png)
### 以上就是Tunnels的优选教程了

## SaaS优选
选要优选的域名和创建一个优选的CNAME
![](youxuancf/29.png)
![](youxuancf/30.png)
### 然后来到 SSL/TLS ->自定义主机名(这里和上面Tunnels优选都一样的步骤)
![](youxuancf/32.png)
![](youxuancf/33.png)
![](youxuancf/34.png)
![](youxuancf/35.png)
:::caution
注意：如果源站是 HTTP（80 端口），到 **SSL/TLS -> 概述** 里把加密模式改为“灵活”；如果源站是 HTTPS（443 端口），改为“完全”或“完全（严格）”即可。
![](youxuancf/31.png)
如果是其它端口 则去 **规则 ->概述 -> Origin Rules -> 创建规则**
规则名称 = `随便写一个` 字段 = `主机名` 运算符 =`等于` 主机名 =`写那个CNAME的域名`  目标端口=`重写到你站点的端口`
![](youxuancf/36.png)
![](youxuancf/37.png)
:::
### 以上就是SaaS的优选教程了

