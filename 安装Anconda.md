# 安装Anconda

1. 官网下载

2. 使用bash（zsh）命令安装

进入到下载目录，然后bash（zsh同理的，bash改为zsh即可）

`bash Anaconda3-2020.07-Linux-x86_64.sh`

一直操作下去就行了

3. 配置环境变量

我们打开.bashrc(.zshrc)文件：

` sudo vim ~/.bashrc`

最下面加入：


` export PATH="/home/xxx/anaconda3/bin:$PATH"`

这里的xxx就是用户名，这个可以直接利用
`cd /home`
去查看用户名。

然后重启

4. 验证安装

`conda --version`
如果出现了版本号，就说明安装成功了。

