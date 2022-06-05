# 开始安装Nvida驱动

## bios禁用secure boot 
设置为disable。

## 禁用nouveau驱动。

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


## 下载Nvidia驱动

在官网上下载[驱动官网](https://www.nvidia.cn/Download/index.aspx?lang=cn)

注意下载下来的是.run文件



## 停止可视化桌面

`sudo telinit 3`

## 开始安装驱动。


注意，首先先到Download文件夹内：

`cd ./Downloads`



```
sudo chmod a+x NVIDIA-Linux-x86_64-440.82.run
sudo sh ./NVIDIA-Linux-x86_64-440.82.run --no-opengl-files
```

如果此处，设置了bash或者zsh的语法自动补全，会更加的方便

一路安装下去。



然后再输入

`nvidia-smi`

如果顺利的话会有
![nvidia驱动信息](https://img-blog.csdnimg.cn/2021042112501664.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzQ0OTYxODY5,size_16,color_FFFFFF,t_70)

从这里是可以看到Cuda的版本信息的。


用回原来的图形化界面

`sudo telinit 5`



# 安装Cuda

## 官网下载cuda本地可执行run文件

安装指定版本的Cuda。文件比较大，需要一段时间下载。

## 安装cuda

`sudo sh cuda_10.1.243_418.87.00_linux.run `

注意，这段时间比较长，要等等。

会出现一系列的安装包，其中，驱动（driver）不用装了，其他的都装上。就是将driver前面的x给取消掉。

## 配置环境变量

首先，先搞清楚cuda的文件位置。

`cd /usr/local`

并在当前文件夹中找到cuda版本。我这里写的是cuda-11.7



这时我们打开.bashrc(.zshrc)文件：

` sudo vim ~/.bashrc`

![](https://github.com/yfh6666/Myblog/blob/main/20F5C67C4386B5A4DB0F3BD851B9BB0E.jpg?raw=true)

注意，是找到bashrc文件夹，然后进去修改



在末尾添加如下：

```
export PATH=$PATH:/usr/local/cuda-11.7/bin
# add cuBLAS, cuSPARSE, cuRAND, cuSOLVER, cuFFT to path
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/cuda-11.7/lib64:/usr/lib/x86_64-linux-gnu
```

## 安装验证：

首先测试cuda，nvcc命令是否可用

`cuda （按两下tab键）`

会出现：

```
cudafe                       cuda-gdb                     cuda-install-samples-9.0.sh
cudafe++                     cuda-gdbserver               cuda-memcheck
```

其次，可以在目录：

`/usr/local/cuda-10.1/extras/demo_suite`

找到一些示例程序

直接执行

`./deviceQuery`

就会得到

```
CUDA Device Query (Runtime API) version (CUDART static linking)
Detected 1 CUDA Capable device(s)
Device 0: "Tesla K80"
  CUDA Driver Version / Runtime Version          10.1 / 10.1
  CUDA Capability Major/Minor version number:    3.7
  Total amount of global memory:                 11441 MBytes (11996954624 bytes)
  (13) Multiprocessors, (192) CUDA Cores/MP:     2496 CUDA Cores
  GPU Max Clock rate:                            824 MHz (0.82 GHz)
  Memory Clock rate:                             2505 Mhz
  Memory Bus Width:                              384-bit
  L2 Cache Size:                                 1572864 bytes
  Maximum Texture Dimension Size (x,y,z)         1D=(65536), 2D=(65536, 65536), 3D=(4096, 4096, 4096)
  Maximum Layered 1D Texture Size, (num) layers  1D=(16384), 2048 layers
  Maximum Layered 2D Texture Size, (num) layers  2D=(16384, 16384), 2048 layers
  Total amount of constant memory:               65536 bytes
  Total amount of shared memory per block:       49152 bytes
  Total number of registers available per block: 65536
  Warp size:                                     32
  Maximum number of threads per multiprocessor:  2048
  Maximum number of threads per block:           1024
  Max dimension size of a thread block (x,y,z): (1024, 1024, 64)
  Max dimension size of a grid size    (x,y,z): (2147483647, 65535, 65535)
  Maximum memory pitch:                          2147483647 bytes
  Texture alignment:                             512 bytes
  Concurrent copy and kernel execution:          Yes with 2 copy engine(s)
  Run time limit on kernels:                     No
  Integrated GPU sharing Host Memory:            No
  Support host page-locked memory mapping:       Yes
  Alignment requirement for Surfaces:            Yes
  Device has ECC support:                        Enabled
  Device supports Unified Addressing (UVA):      Yes
  Device supports Compute Preemption:            No
  Supports Cooperative Kernel Launch:            No
  Supports MultiDevice Co-op Kernel Launch:      No
  Device PCI Domain ID / Bus ID / location ID:   0 / 0 / 4
  Compute Mode:
     < Default (multiple host threads can use ::cudaSetDevice() with device simultaneously) >
deviceQuery, CUDA Driver = CUDART, CUDA Driver Version = 10.1, CUDA Runtime Version = 10.1, NumDevs = 1, Device0 = Tesla K80
Result = PASS
```
如果显示了PASS说明CUAA安装成功

CUDA 的各种特性：纹理内存 (texture memory)、常量内存 (constant memory)、共享内存 (shared memory)、块 (block)、线程 (thread)、统一寻址 (unified addressing) 都包含在以上信息中。了解这些特性是进行 CUDA C/C++ 编程的基础。

以上就是说明了cuda已经安装完成了


或者，也可以这样去判断是否安装完成

```
apt install nvidia-settings
nvidia-settings
```
如果出现这个界面可以看到 NVIDIA Driver Version：XXX.XX，这就代表nvidia-setting安装正常。

## NVIDIA切换显卡

```
apt install nvidia-prime
sudo prime-select nvidia # 切换nvidia显卡
sudo prime-select intel  # 切换intel显卡
sudo prime-select query  # 查看当前使用的显卡
```

# 参考文献：

[Linux安装NVIDIA显卡驱动的正确姿势](https://blog.csdn.net/wf19930209/article/details/81877822)


