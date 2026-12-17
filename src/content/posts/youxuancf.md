---
title: Cloudflare优选
image: "youxuancf/6.png"
published: 2026-12-17
description: Cloudflare优选
tags: [教程, 网络]
category: 教程, 网络
draft: true
---

Cloudflare分配给我们的 IP，在国内访问时延迟往往比较高。有时候打开网页要转半天，图片加载慢，甚至直接访问不了。明明是同一个网站，换个网络或者换个时间，速度又完全不一样。这种“有时候快、有时候慢、有时候干脆打不开”的体验，就是大家常说的 Cloudflare 减速器。 在网上找了许多教程做一下优选教程，让Cloudflare不再是减速器。
![](youxuancf/1.png)
### 需要一个域名即可

## Workers优选

### 添加路由
### 区域选你想要的域名 路由直接写 你的域名 +/* 添加路由
![](youxuancf/2.png)
![](youxuancf/3.png)
**最后回到DNS里创建一条CNAME 代理关掉 保存**
![](youxuancf/4.png)
### 等待解析
**搞定**
![](youxuancf/6.png)
### 以上就是workers优选教程了
~~Pages(后面会加)~~

## R2存储桶优选
### 选择要优选的存储桶
![](youxuancf/7.png)
### 进去给它随便给一个域名(后面要拿它来写个规则)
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
### 等待解析
**搞定**
![](youxuancf/14.png)
### 以上就是R2的优选教程了


优选域名

