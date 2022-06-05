# 开始安装Nvida驱动

1. bios禁用secure boot 
设置为disable。

2. 禁用nouveau驱动。

   - 先检测是否有nouveau驱动

    `lsmod | grep nouveau`

    有输出，就是还有驱动

操作为：


` sudo vim /etc/modprobe.d/blacklist.conf`

在最后一行，添加：

```
blacklist nouveau
options nouveau modeset=0
```

执行以下命令：

`sudo update-initramfs -u`

然后机器重启

`sudo reboot now`

最后，查看下，nouveau是否运行

`lsmod | grep nouveau  # 没输出代表禁用生效 `


3. 下载Nvidia驱动

在官网上下载[驱动官网](https://www.nvidia.cn/Download/index.aspx?lang=cn)

注意下载下来的是.run文件



4. 停止可视化桌面

`sudo telinit 3`

5. 开始安装驱动。


注意，首先先到Download文件夹内：

`cd ./Downloads`



```
sudo chmod a+x NVIDIA-Linux-x86_64-440.82.run
sudo sh ./NVIDIA-Linux-x86_64-440.82.run --no-opengl-files
```

如果此处，设置了bash或者zsh的语法自动补全，会更加的方便

一路安装下去。

然后再执行

`cat /var/log/nvidia-install.log`

然后再输入

`vidia-smi`

如果顺利的话会有
![nvidia驱动信息](https://img-blog.csdnimg.cn/2021042112501664.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzQ0OTYxODY5,size_16,color_FFFFFF,t_70)

从这里是可以看到Cuda的版本信息的。


用回原来的图形化界面

`sudo telinit 5`



# 安装Cuda

1. 官网下载cuda本地可执行run文件

安装指定版本的Cuda。文件比较大，需要一段时间下载。








# 参考文献：

[Linux安装NVIDIA显卡驱动的正确姿势](https://blog.csdn.net/wf19930209/article/details/81877822)


