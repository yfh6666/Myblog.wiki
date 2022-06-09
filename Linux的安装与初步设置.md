# 安装linux
**！！ 所有安装以及配置过程中，一定要耐心**


[Windows 和 Ubuntu 双系统从安装到卸载](https://www.bilibili.com/video/BV1554y1n7zv?p=4)  这里能完成linux安装的所有事情。

不过要注意：
- 如果双系统不是安装在固态硬盘上的，安装以及开机时间都会比较长，不要随意的关机。
- 注意给ubuntu的空间尽量大一点。最好有50G。尤其是在/home目录下。
- 注意，最好将系统语言设置为英语，不过，中文输入法仍需要设置

安装完Ubuntu后，需要先进行一些前置工作。
## 更新源

[Ubuntu 22.04 更换国内源 清华源 阿里源 中科大源 163源](https://www.linuxmi.com/ubuntu-22-04-apt-sources-list.html)
这里，还是注意，多换个源
**更换源是首要做的。**

## 安装下一些工具
``` 
sudo apt-get update 
sudo apt-get upgrade
sudo apt install git vim 
```



遇到需要安装中文输入法时，直接搜索安装搜狗输入法的教程。
[Ubuntu 安装中文输入法](https://blog.csdn.net/Chamico/article/details/89788324)
[解决ubuntu不能打出中文](https://blog.csdn.net/yyxyuxueYang/article/details/87938875)

# 解决Github连接速度问题

1. 使用https协议替换ssh协议

` git config --global url.“https://”.insteadOf git://`

2. 增大http buffer大小

` git config --global http.postBuffer 524288000`

3. 解决域名限制
终端输入以下命令：

```
nslookup github.global.ssl.fastly.net
nslookup github.com
```

结果示例

```
Server:		127.0.1.1
Address:	127.0.1.1#53
Non-authoritative answer:
Name:	github.global.ssl.fastly.net
Address: 173.252.110.21
```

```
Server:		127.0.1.1
Address:	127.0.1.1#53
Non-authoritative answer:
Name:	github.com
Address: 52.74.223.119
```
将IP->域名映射追加写入hosts文件：

`sudo vim /etc/hosts`

并在最后写入

```
173.252.110.21 github.global-ssl.fastly.net
52.74.223.119 github.com
```
可以参考[github下的git clone速度很慢问题](https://www.codeleading.com/article/22562482583/)

[解决Ubuntu访问github速度慢的问题](https://blog.csdn.net/yehe111/article/details/106757644)
