---
categories: OS
cnblogs_id: '23569865'
date: 2026-11-06 09:13:22
tags: Debian
title: Debian关闭默认GUI
---

## 前言
今天早晨我一看前几天装的Debian系统，发现Hyper-V平台给它分配了10G的系统！！！10G啊，一个Linux而已哦。。。


然后我就看了一下，发现GUI还开着，那就关掉呗，反正也不用。

## 操作
1. 登录Debian系统

2. 查看默认启动模式
```shell
sudo systemctl get-default
```

如果出来的是graphical.target，那就说明目前默认启动模式是GUI

3. 修改为命令行模式
```shell
sudo systemctl set-default multi-user.target
```

然后就会出现 Created symlink /etc/systemd/system/default.target → ... 的提示，表示修改成功。


4. 重启虚拟机，生效配置
```shell
sudo reboot
```

5. 重新验证，发现已经变成multi.target了,改完之后内存占用下降到6G..
```shell
root@debian109:~# sudo systemctl get-default
multi-user.target
```


## 如果要改回去怎么办
如果你以后需要再次使用图形界面，只需要反向操作，将默认目标改回去即可：
```shell
sudo systemctl set-default graphical.target
sudo reboot
```