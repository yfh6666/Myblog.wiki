# 创建pytorch 专属环境

创建名为pytorch的环境

`conda create -n pytorch python=3.7`

每次进入，都需要使用以下命令

```
(base) fanjh@917-02:~$ conda activate pytorch
```

如果出现
 Your shell has not been properly configured to use 'conda activate'  



输入:

```
source activate
```

之后，我们需要进行安装pytorch。
进入[Pytorch官网](https://pytorch.org/)

**注意，这个时候需要确保是在当前环境里的安装pytorch的。**


![](https://github.com/yfh6666/Myblog/blob/main/2.png?raw=true)

`conda install pytorch torchvision torchaudio cudatoolkit=11.3 -c pytorch`  

速度还行




# 验证是否安装成功

首先，**必须先进入已经创建的环境内**。

然后

```
python

import torch  如果没有报错，意味着 PyTorch 已经顺利安装了

torch.cuda.is_available()  如果是 True，意味着你可以使用 GPU，如果是 False，意味着只能使用CPU。

```

# 参考文献

[Linux安装配置pytorch教程](https://blog.csdn.net/qq_34419607/article/details/110248122)
