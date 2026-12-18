---
title: Py：conda，Pycharm，Pytorch
date: 2022-11-24 21:26:44
tags: 
- python
---
深度学习相关工具使用笔记，包括Anaconda, Pycharm, Jupyter notebook, Google Colab，以及Pytorch，项目地址：[DLpractice](https://github.com/Arrowes/DLpractice)
<!--more-->

视频：[PyTorch深度学习快速入门教程](https://www.bilibili.com/video/BV1hE411t7RN/)

# Anaconda
+ Windows环境配置
  安装开源的[miniforge](https://github.com/conda-forge/miniforge) 或 [miniconda](https://repo.anaconda.com/miniconda/Miniconda3-latest-Windows-x86_64.exe), [镜像源](https://mirrors.tuna.tsinghua.edu.cn/anaconda/miniconda/?C=M&O=D) （或[**Anaconda**](https://www.anaconda.com/)，更大更全但没必要）
  防止环境装在C盘占空间：修改user目录下.condarc文件里的默认地址，或执行``conda config --add D:\Anaconda3\envs ``,然后``conda info`` 检查envs directories
  （若报错 The channel is not accessible or is invalid 运行``conda config --remove-key channels``）

+ Linux 环境配置
  安装miniconda，相较Anaconda更小巧快捷，功能一样
  ```sh
  wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
  bash Miniconda3-latest-Linux-x86_64.sh
  #一路Enter + Yes，最后使修改的PATH环境变量生效：
  source ~/.bashrc
  conda   #验证是否成功
  conda create -n pytorch python=3.6  #创建一个名为pytorch的环境
  conda activate pytorch  #激活环境
  ```
  > （若要安装：[Anaconda](https://www.anaconda.com/)，执行下载的.sh文件，输入``bash XXX.sh``，然后一路enter和yes；激活：``cd ///root/anaconda3/bin``,输入：``source ./activate``，终端前出现``(base)``则激活成功）

```sh
conda create -n pytorch python=3.8 -y #Anaconda创建环境
conda update python #更新py
conda activate pytorch  #激活环境
conda deactivate    #退出虚拟环境
conda remove pytorch --all  #删除环境 或conda env remove -n XXX
conda list          #查看环境中的所有包
conda install XXX   #安装 XXX 包
conda remove XXX    #删除 XXX 包
conda env list      #列出所有环境
conda create -n XXX jupyter notebook  #创建环境并安装Jupyter Notebook
jupyter notebook    #打开Jupyter Notebook

pip install XXX==2.0 (pip uninstall XXX) #安装特定版本/卸载
pip install --upgrade pip #更新pip
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple  #pip换源
pip config list -v  #查源
pip install opencv-python -i https://pypi.tuna.tsinghua.edu.cn/simple/  #pip换源安装
conda config --remove-key channels    #换回默认源
conda config --set auto_activate_base false   #关闭打开shell默认进conda环境

#Conda换源
#直接修改.condarc配置文件，文件路径一般在用户目录下面:
ssl_verify: false
channels:
  - defaults
show_channel_urls: true
default_channels:
  - https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/main
  - https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/r
  - https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/msys2
custom_channels:
  conda-forge: https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud
  msys2: https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud
  bioconda: https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud
  menpo: https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud
  pytorch: https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud
  pytorch-lts: https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud
  simpleitk: https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud
```
> 国内镜像源:
  清华大学：https://pypi.tuna.tsinghua.edu.cn/simple
  阿里云：http://mirrors.aliyun.com/pypi/simple
  豆瓣：http://pypi.douban.com/simple

vscode导入conda：当在VScode中打开某py文件时，左下角会出现Python, 点击可切换conda环境


# Pycharm
创建新项目，手动导入已存在的anaconda创建的环境``D:\Anaconda3\envs\pytorch\python.exe``

配置或更改环境：				``Settings > Project > interpreter > 齿轮 > Add > System Interpreter > 手动添加``

Terminal：``File > Settings > Tools > Terminal > Shell path`` ``C:\Windows\System32\cmd.exe``

**Pycharm使用**
> 新建.py文件(用作工程) > 右上角配置py解释器 > 运行/直接右键运行
控制台(用作调试，查参数) > Shift+enter：输入多行 > “↑”重新编辑
Ctrl + D 快速复制至下一行
Ctrl + R 批量修改
Ctrl + / 批量注释
调试：打断点 > debug > 使用工具栏内的“下一步”或“计算器内输入表达式”进行调试

调试时使用Console的python调试台，print指令
![图 1](https://raw.githubusercontent.com/Arrowes/Blog/main/images/Pytorch1.png) ![图 2](https://raw.githubusercontent.com/Arrowes/Blog/main/images/Pytorch2.png)  


```py
#Debug:
ModuleNotFoundError: No module named 'xxx'
#需要导入项目根目录：
import sys
sys.path.append('/home/ywang85/edgeai-yolox')
```

# Jupyter notebook
激活pytorch环境后: ``conda install nb_conda``
打开 jupyter notebook: ``New > 选择环境：Python [conda env:pytorch]``
IDLE Ctrl+N 编辑多行代码
输入一半按tab可以补全

打包与解压缩
+ 打包：
  ```py
  import zipfile

  zip_ref = zipfile.ZipFile('WYJ.zip', 'r')
  zip_ref.extractall('.')
  zip_ref.close()
  ```

+ 解压：
  ```py
  import zipfile
  import os

  def zip_folder(folder_path, zip_path):
      with zipfile.ZipFile(zip_path, 'w', zipfile.ZIP_DEFLATED) as zipf:
          for root, dirs, files in os.walk(folder_path):
              for file in files:
                  file_path = os.path.join(root, file)
                  zipf.write(file_path, os.path.relpath(file_path, folder_path))

  folder_path = './output' # 指定要下载的文件夹路径
  zip_path = './output.zip' # 指定要保存的zip文件路径
  zip_folder(folder_path, zip_path)

  from IPython.display import FileLink
  FileLink(zip_path) # 生成下载链接
  ```



# Google Colab
[Google Colab](https://colab.research.google.com/)
```py
#设置并查看GPU 修改>笔记本设置>GPU
import tensorflow as tf
tf.test.gpu_device_name()

!/opt/bin/nvidia-smi #详情
```

**基本指令**
```py
!unzip /content/XX.zip -d /content/XX #解压
%cd /content/XX   #进入
!pip install -r requirements.txt    #安装requirements
!python XX.py --rect    #运行
!rm -rf /content/XX/mydata  #删除

%load_ext tensorboard   #加载tensorboard
%tensorboard --logdir=runs/train    #执行tensorboard
```

**云盘**
```py
#先装载谷歌云盘，在云盘里运行以防数据丢失，指定Google Drive云端硬盘的根目录，名为drive
!mkdir -p drive
!google-drive-ocamlfuse drive

#connect to self drive
from google.colab import drive
drive.mount('/content/drive')
#云训练时还是要将盘里的文件拿出来再开始，否则容易直接断连!
```
续航插件：[Colab Alive](https://chrome.google.com/webstore/detail/colab-alive/eookkckfbbgnhdgcbfbicoahejkdoele?hl=zh-CN), 防止训练时掉线

# 炼丹笔记
## 后台运行训练任务工具
1. nohup python train.py > train_output.log 2>&1 &
   linux自带的命令，忽略终端挂断信号（SIGHUP），确保即使关闭终端或退出 SSH 连接，程序仍继续运行
2. tmux
  一个终端复用工具，适合让训练任务在 SSH 断开后继续运行。完整的安装、会话管理、分屏和鼠标模式配置请参阅 [Linux 笔记中的 tmux 章节](https://wangyujie.space/Linux/#tmux)。
3. 停止后台训练任务
```sh
# 向命令行中包含 train 的进程发送 SIGTERM，尝试优雅退出
pkill -f train

# 如果进程没有响应 SIGTERM，再强制终止（SIGKILL）
pkill -9 -f train

# 或先检查匹配到的进程
pgrep -a -f train

# 确认进程列表无误后，再终止对应进程
pgrep -f train | xargs kill -9

# 如果没有 pkill / pgrep：
# 过滤进程并杀死 PID，同时排除 grep 进程自身
ps -ef | grep 'train' | grep -v 'grep' | awk '{print $2}' | xargs kill -9
```

<span id="DataLoader的num-works参数设置"></span>

## DataLoader 的 num_workers 调优

先用 `num_workers=0` 建立基线，再用相同的 batch size 和增强配置比较少量候选值。合适的 worker 数取决于 I/O、解码和增强开销、CPU 资源与内存占用，可以用下面的脚本初筛，再按实际训练吞吐确认。Windows 脚本使用多进程加载时，把启动训练或遍历 DataLoader 的代码放在 `if __name__ == '__main__':` 下。

```py
import time
import torch.utils.data as d
import torchvision
import torchvision.transforms as transforms

if __name__ == '__main__':
    BATCH_SIZE = 100
    transform = transforms.Compose([transforms.ToTensor(),
                                    transforms.Normalize((0.5,), (0.5,))])
    train_set = torchvision.datasets.MNIST('\mnist', download=False, train=True, transform=transform)
    
    # data loaders
    train_loader = d.DataLoader(train_set, batch_size=BATCH_SIZE, shuffle=True)
    
    for num_workers in range(20):
        train_loader = d.DataLoader(train_set, batch_size=BATCH_SIZE, shuffle=True, num_workers=num_workers)
        # training ...
        start = time.time()
        for epoch in range(1):
            for step, (batch_x, batch_y) in enumerate(train_loader):
                pass
        end = time.time()
        print('num_workers is {} and it took {} seconds'.format(num_workers, end - start))
```
[Pytorch之DataLoader的num_works参数设置](https://blog.csdn.net/qq_41196472/article/details/106393994?utm_medium=distribute.pc_relevant.none-task-blog-BlogCommendFromMachineLearnPai2-2.channel_param&depth_1-utm_source=distribute.pc_relevant.none-task-blog-BlogCommendFromMachineLearnPai2-2.channel_param)

# Pytorch
要调用GPU进行训练的话，需要安装显卡驱动对应的CUDA
1. ``nvidia-smi`` 查询支持CUDA版本, 显卡驱动程序显示的cuda版本为电脑最高可适配的cuda版本
![图 3](https://raw.githubusercontent.com/Arrowes/Blog/main/images/Pytorch3.png)  
另有nvitop: 最强GPU性能实时监测工具 `pip3 install --upgrade nvitop`

1. 到 [Pytorch官网](https://pytorch.org/get-started/locally/) 复制对应code进行安装
![图 4](https://raw.githubusercontent.com/Arrowes/Blog/main/images/Pytorch4.png)  

## 安装
**windows**
安装显卡驱动对应的**CUDA**：``nvidia-smi`` 查询支持CUDA版本，
再到[Pytorch官网](https://pytorch.org/get-started/locally/)复制对应code进行安装, 如：
``conda install pytorch torchvision torchaudio pytorch-cuda=11.8 -c pytorch -c nvidia``
（验证torch能否使用GPU：`python -c "import torch;print(torch.cuda.is_available())"`   返回True说明GPU可以被使用）

**Linux**
+ pytorch
``conda install pytorch torchvision torchaudio pytorch-cuda=11.7 -c pytorch -c nvidia``
或`pip install torch==1.13.1+cu116 torchvision==0.14.1+cu116 torchaudio==0.13.1 --extra-index-url https://download.pytorch.org/whl/cu116`

+ tensorflow
cuda:``conda install cudatoolkit=10.0``
cuDNN:``conda install cudnn=7.6``
tf:``pip install tensorflow-gpu==1.15.0``(注意版本匹配)

**查GPU**
```py
python -c "import torch;print(torch.cuda.is_available())"   #返回True说明GPU可以被使用
torch.__version__ #查pytorch版本
nvidia-smi -l 2   #查GPU CUDA, '-l 2':每2s更新一次
python –-version  #查python版本
conda install python=3.8  #升级(覆盖安装)python
python -c 'import torch;print(torch.__version__);print(torch.version.cuda)'   #查torch和cuda版本
```

## 库
常用张量操作函数汇总（适合分类、回归、图像任务）
```py
# 🎯 分类相关
torch.argmax()          #获取最大值的索引 分类预测
torch.gather()          #按索引提取值 提取预测概率
torch.nn.functional.one_hot() #转换为独热编码 标签处理
torch.nn.functional.cross_entropy() #计算交叉熵损失 多分类任务
# 📐 张量维度操作
torch.unsqueeze()       #增加维度 [B, C, H, W] 构造
torch.squeeze()         #去除维度 去掉 [1] 维度
torch.permute()         #改变维度顺序 [B, H, W, C] → [B, C, H, W]
torch.transpose()       #转置两个维度 图像翻转或矩阵转置
torch.reshape() / view()#改变形状 展平、重构张量
# 🔍 索引与掩码
torch.where()           #条件选择 mask = torch.where(x > 0)
torch.masked_select()   #按掩码提取元素 x[mask]
torch.nonzero()         #获取非零元素索引 torch.nonzero(mask)
torch.index_select()    #按索引提取子张量 select rows/cols
# 🔧 数值计算
torch.mean() / sum()    #求均值 / 求和  loss.mean()
torch.max() / min()     #最大 / 最小值  torch.max(x)
torch.clamp()           #限制数值范围 clamp(x, 0, 1)
torch.norm()            #求范数 向量长度计算
torch.round() / floor() / ceil()  #四舍五入 / 向下 / 向上取整 数据处理
# 🧠 模型训练辅助
torch.nn.Parameter()    #可训练参数 自定义模型
torch.nn.ModuleList() / Sequential()  #模块容器 多层网络
torch.no_grad()         #禁用梯度 推理阶段
model.eval() / model.train()  #切换模式 训练 vs 推理
# 🖼️ 图像处理常用
torch.nn.functional.interpolate() #上采样 / 下采样  图像缩放
torch.nn.functional.pad() #边缘填充 卷积前处理
torch.flip()            #翻转图像	数据增强
torch.rot90()           #旋转图像	数据增强
```

**两大查询函数**：
dir() 函数，能让我们知道工具箱以及工具箱中的分隔区有什么东西。
help() 函数，能让我们知道每个工具是如何使用的，工具的使用方法。
``Jupyter>XX??``
``Pycharm>ctrl+左键(查原函数)	ctrl+p(查询输入参数，有等号的可忽略)``
多查 [pytorch官方文档](https://pytorch.org/docs/stable/index.html)

+ 文件
  ```py
  root=“D:\\desktop”  #window下绝对路径使用双斜杠\\避免转义：
  root=r“D:\\desktop” #或统一加上r取消转义
  ```
+ 计时		
  ```py
  import time 	
  start=time.time()     end=time.time()     print(start-end)
  ```
+ 组 
  ```py
  a = (1, 2)    # 元组 tuple
  b = [1, 2, 3] # 数组 list
  c = {'name': 'wyj', 'age': '23'}  # 字典 dict

  print(a[0])
  print(b[1])
  print(c['name'])
  ```

### Tensorboard可视化
pytorch下安装 ``pip install tensorboard (conda install tensorboard)``

+ 使用
  ```py
  from torch.utils.tensorboard import SummaryWriter
  writer=SummaryWriter(“logs“)
  writer.add_image("name“，parameter，组内步数)
  writer.close() #关闭读写 
  ```
+ 打开
  ```py
  tensorboard --logdir=logs(文件夹路径) --port=6006（6007） #注意路径
  tensorboard --logdir runs/train  （YOLO）
  ```
  地址	localhost:6006
  ```py
  #debug
  AttributeError: type object 'h5py.h5.H5PYConfig' has no attribute '__reduce_cython__'
  pip uninstall h5py

  AttributeError: module 'distutils' has no attribute 'version'
  pip install setuptools==59.5.0
  pip install brotli
  ```
vscode中有tensorboard插件，能够直接在vscode中看到tensorboard的结果，通过快捷键 Ctrl+Shift+P，调出命令窗口，里面输入`python:launch tensorboard`，选择对应的文件夹即可

### 数据流程：从 Dataset 到训练循环

**Dataset → transform / pipeline → DataLoader → 训练循环**

1. **Dataset** 负责读取单个样本及其标注。以常见的索引式 Dataset 为例，`__getitem__` 接收样本索引并返回处理后的样本。
2. **Transform / pipeline** 负责单个样本的在线处理，如缩放、随机翻转、裁剪、转成张量、归一化和填充。PyTorch 中通常在 `__getitem__` 内调用 transform，MMDetection 则用配置中的 pipeline。检测任务的几何增强要同步更新边界框或掩码。
3. **DataLoader** 按采样顺序取样本，用 `collate_fn` 拼成 batch，并可启用多进程加载、预取和页锁定内存。
4. **训练循环** 从 DataLoader 取 batch，将输入和目标张量移到 GPU 或 NPU，再执行前向、反向和参数更新。

MMDetection 2.x 的 pipeline 常用 `Normalize`、`Pad`、`DefaultFormatBundle` 和 `Collect`。3.x 由 `PackDetInputs` 完成打包，常规归一化和批次填充由 `model.data_preprocessor` 完成。[MMDetection 2.x → 3.x 配置迁移文档](https://mmdetection.readthedocs.io/zh-cn/3.x/migration/config_migration.html)

### Transform
transforms.py图像处理工具箱
1. 调用工具tool=transforms.XXX()	
2. 使用 result=tool(input)
常用操作包括 `ToTensor`（转为张量）、`Normalize`（归一化）、`Resize`（缩放）、`Compose`（组合）和 `RandomCrop`（随机裁剪）。

### ToTensor
```py
#（桥梁，很多输入都要求tensor类型）
from torchvision import transforms
tensor_tool=transforms.ToTensor()
tensor_result=tensor_tool(img)
```

```py
class Person:
	_ _call_ _(self,name)	
可直接调用>person=Person(“wyj")
```
### torchvision
torchvision.datasets 数据集处理

```py
import torchvision
train_set = torchvision.datasets.CIFAR10(root="./dataset", train=True, #训练集
transform=dataset_transform, download=True)
test_set = torchvision.datasets.CIFAR10(root="./dataset", train=False, #测试集
transform=dataset_transform, download=True)
```
<span id="Dataloader"></span>

### DataLoader 参数速查

| 参数 | 用途与注意点 |
| --- | --- |
| `batch_size` | 每批样本数，影响显存占用和吞吐。 |
| `shuffle` / `sampler` | 索引式数据集可用 `shuffle=True` 打乱顺序，或用 `sampler` 自定义采样规则。传入 sampler 时不再同时启用 shuffle。 |
| `num_workers` | 加载数据的子进程数。`0` 表示在主进程加载。可以用上面的调优示例比较不同设置。 |
| `pin_memory` | 将支持的 CPU 张量放入页锁定内存，可加快到 CUDA GPU 的拷贝，常与 `tensor.to(device, non_blocking=True)` 配合。 |
| `persistent_workers` | 跨 epoch 复用 worker，减少重启开销，需要 `num_workers > 0`。 |
| `prefetch_factor` | 每个 worker 提前加载的 batch 数。启用多进程加载时可设置，调大可能增加主机内存开销。 |
| `drop_last` | 是否丢弃最后一个不完整 batch。验证或测试通常设为 `False`，以覆盖全部样本。 |
| `collate_fn` | 定义如何把样本拼成 batch。检测任务中每张图的框数量可能不同，可让图像和标注分别保留为列表，或按模型接口组织。 |

[PyTorch torch.utils.data 文档](https://docs.pytorch.org/docs/stable/data.html)

下面以测试集为例，保留样本顺序和最后一批：
```py
from torch.utils.data import DataLoader
test_loader = DataLoader(dataset=test_data, batch_size=64, shuffle=False, num_workers=0, drop_last=False)
```
例
```py
writer = SummaryWriter("dataloader")
for epoch in range(2):
    step = 0
    for data in test_loader: #读数据
        imgs, targets = data
        writer.add_images("Epoch: {}".format(epoch), imgs, step)
        step = step + 1
writer.close()
```
### COO稀疏矩阵 torch.sparse
在深度学习和三维重建中，矩阵往往非常巨大，但其中绝大多数元素都是 0（即“稀疏矩阵”）。 为了节省内存和计算资源，COO 格式只存储非零元素的值及其对应的行、列坐标（Coordinates）。
```py
# 只有 (0,1) 和 (2,0) 位置有非零系数
indices = torch.tensor([[0, 2],
                        [1, 0]])
values = torch.tensor([1.5, 2.5], dtype=torch.float32)
mapper_matrix = torch.sparse_coo_tensor(indices, values, [3, 3])

# 2. 模拟稠密特征张量 x[b][cam_id] (假设形状为 3x2)
feature_matrix = torch.tensor([[1.0, 2.0],
                               [3.0, 4.0],
                               [5.0, 6.0]], dtype=torch.float32)

# 3. 执行稀疏矩阵乘法
raw_result = torch.sparse.mm(mapper_matrix, feature_matrix)

# 4. 显式转换为 COO 稀疏张量结构 
output_sparse = torch.sparse_coo_tensor(raw_result._indices(), raw_result._values(), raw_result.shape)
```
### register_buffer
在 PyTorch 中，`register_buffer` 是 `torch.nn.Module` 提供的一个方法，用于向模型注册一个不需要计算梯度（不需要求导）的张量（Tensor）。

核心作用是：**让某个张量成为模型状态（State）的一部分，但不会作为参数被优化器（Optimizer）更新。**

在 PyTorch 中，构建模型时经常会有一些“状态”数据：
   * Parameter（模型参数）： 比如卷积层的权重（Weights）和偏置（Bias）。这些是在训练中需要通过反向传播（梯度下降）来不断更新和学习的。
   * Buffer（缓冲区变量）： 这些是不需要学习（不需要计算梯度），但依然是模型运行不可或缺的一部分的数据。

在编写神经网络模块时，张量通常分为三种情况：
1. 普通的局部变量/张量
* 特点：随函数调用生成，生命周期短。
* 缺点：不会保存到 `model.state_dict()` 中，保存/加载模型（`torch.save` / `torch.load`）时会丢失；且不会自动跟随模型改变设备（如从 CPU 移到 GPU）。
2. 模型参数（`nn.Parameter`）
* 特点：会被保存到 `state_dict()`，自动跟随模型转移设备（`.to(device)`），且会被 `optimizer` 自动记录并更新（例如卷积层的权重和偏置）。
3. Buffer（缓冲区张量，即用 `register_buffer` 注册）
* 特点：会被保存到 `state_dict()`，自动跟随模型转移设备（`.to(device)`），但不需要计算梯度，不会被 `optimizer` 更新。

典型使用场景
* 批归一化（BatchNorm）的均值和方差：训练过程中需要记录全局的 `running_mean` 和 `running_var`，它们需要在评估/推理时使用，也需要随模型保存，但不是通过梯度下降更新的，而是通过移动平均计算得到的。
* 位置编码（Positional Encoding）：Transformer 中的固定位置编码矩阵，不需要训练，但需要在前向传播中使用并跟随模型放入 GPU。
* 掩码（Mask）：注意力机制中的 causal mask 或 padding mask。


```python
import torch
import torch.nn as nn

class MyModel(nn.Module):
    def __init__(self):
        super().__init__()
        # 1. 注册一个 Buffer（例如一个固定的位置掩码或均值）
        # 参数: (名称, 张量, 是否保存到 state_dict)
        self.register_buffer('running_mean', torch.zeros(5))
        
        # 2. 普通的可学习参数
        self.weight = nn.Parameter(torch.randn(5, 5))

    def forward(self, x):
        # 在 forward 中可以直接当作普通的 Tensor 使用
        return x + self.running_mean

model = MyModel()

# 优点 1：自动跟随设备转移
model.to("cuda") 
print(model.running_mean.device)  # 输出: cuda:0

# 优点 2：保存到 state_dict
print(model.state_dict().keys())  
# 输出: odict_keys(['running_mean', 'weight'])

# 优点 3：不会出现在 parameters() 中，优化器不会更新它
print([p.shape for p in model.parameters()]) 
# 只会包含 self.weight，不包含 running_mean

```

当模型里有一个张量，满足以下条件时，就应该使用 `register_buffer`：

1. 它不是通过梯度下降（Backprop）来训练更新的。
2. 它需要随模型一起保存和加载（`state_dict`）。
3. 它需要随着模型调用 `.cuda()` 或 `.to(device)` 时自动切换运行设备。


## TORCH.NN
**Module 所有神经网络模块的基类**
```py
import torch.nn as nn
import torch.nn.functional as F
class Model(nn.Module): # 继承Module模板（父类），在该模板基础上进行修改
    def __init__(self): #初始化
        super(Model, self).__init__() 	#父类初始化
        self.conv1 = Conv2d(in_channels=3, out_channels=6, kernel_size=3, stride=1, padding=0) #2维卷积
    def forward(self, x):#前向传播 x即input
        x = self.conv1(x)
        return x 
model=Model() 		#创建神经网络
output=model(x)
print(output)
```
**maxpool 下采样**
``self.maxpool1 = MaxPool2d(kernel_size=3, ceil_mode=False) #ceil_mode=True为向上取整``
**Non-linear Activations**
``m = nn.ReLU() # inplace=True为直接替换input``
**批标准化**
``m = nn.BatchNorm2d(100)``
**线性层**
```py
dataset = torchvision.datasets.CIFAR10("../data", train=False，
			transform=torchvision.transforms.ToTensor(),download=True)
dataloader = DataLoader(dataset, batch_size=64)
 
class Tudui(nn.Module):
    def __init__(self):
        super(Tudui, self).__init__()
        self.linear1 = Linear(196608, 10)
 
    def forward(self, input):
        output = self.linear1(input)
        return output
 
tudui = Tudui()
 
for data in dataloader:
    imgs, targets = data
    print(imgs.shape)
    output = torch.flatten(imgs) #数据摊平
    print(output.shape)
    output = tudui(output)
    print(output.shape)
```
## CIFAR 10 model结构
![图 1](https://raw.githubusercontent.com/Arrowes/Blog/main/images/Network1.png)  

```py
import torch
from torch import nn
from torch.nn import Conv2d, MaxPool2d, Flatten, Linear

class WYJ(nn.Module):
    def __init__(self):
        super(WYJ,self).__init__()
        self.conv1=Conv2d(3,32,5,padding=2)
        self.maxpool1=MaxPool2d(2)
        self.conv2 = Conv2d(32, 32, 5, padding=2)
        self.maxpool2 = MaxPool2d(2)
        self.conv3 = Conv2d(32, 64, 5, padding=2)
        self.maxpool3 = MaxPool2d(2)
        self.flatten=Flatten()
        self.linear1=Linear(1024,64)
   self.linear2 = Linear(64,10)
 
    def forward(self,x):
        x = self.conv1(x)
        x = self.maxpool1(x)
        x = self.conv2(x)
        x = self.maxpool2(x)
        x = self.conv3(x)
        x = self.maxpool3(x)
        x = self.flatten(x)
        x = self.linear1(x)
        x = self.linear2(x)
        return x
 
wyj = WYJ()
print(wyj)
input = torch.ones((64, 3, 32, 32))
output = wyj(input)
print(output.shape)
 
writer = SummaryWriter("../logs_seq")
writer.add_graph(wyj, input)
writer.close()
```
## 损失函数
```py
x = torch.tensor([0.1, 0.2, 0.3])
y = torch.tensor([1])
x = torch.reshape(x, (1, 3))
loss_cross = nn.CrossEntropyLoss()    #注意输入输出形状
result_cross = loss_cross(x, y)
```
**反向传播**
``result_loss.backward()``

## 优化器(梯度下降)
```py
for input, target in dataset:
    optimizer.zero_grad()              #梯度清零
    output = model(input)
    loss = loss_fn(ou tput, target)
    loss.backward()
    optimizer.step()
```
## 网络模型
1. 添加
``vgg16_true.classifier.add_module('add_linear', nn.Linear(1000, 10)) #在vgg16网络中的classifier 模块中加入一个linear层``
2. 修改
``vgg16_false.classifier[6] = nn.Linear(4096, 10) #修改vgg16网络中的classifier 第6层``

3. 保存
```py
vgg16 = torchvision.models.vgg16(pretrained=False)

# 保存方式1,模型结构+模型参数
torch.save(vgg16, "vgg16_method1.pth")
 
# 保存方式2，模型参数（官方推荐）
torch.save(vgg16.state_dict(), "vgg16_method2.pth")
```
4. 加载
```py
# 方式1
model = torch.load("vgg16_method1.pth")
 #若为自定义网络模型，加载时需要引入定义：
from model_save import *  
#一定要在同一个文件夹下
 
# 方式2，加载模型
vgg16 = torchvision.models.vgg16(pretrained=False)
vgg16.load_state_dict(torch.load("vgg16_method2.pth")) #读取字典中的参数
```
 
## CPU训练
 ```py
import …
from model import * #引入CIFAR 10 model网络定义

 #准备数据集 
train_data = torchvision.datasets.CIFAR10(root="../data", train=True, transform=torchvision.transforms.ToTensor(),download=True)
test_data = torchvision.datasets.CIFAR10(root="../data", train=False, transform=torchvision.transforms.ToTensor(),download=True)

 #length 数据集长度
train_data_size = len(train_data)
test_data_size = len(test_data)
print("训练数据集的长度为：{}".format(train_data_size))
print("测试数据集的长度为：{}".format(test_data_size))
 
 #利用 DataLoader 来加载数据集
train_dataloader = DataLoader(train_data, batch_size=64)
test_dataloader = DataLoader(test_data, batch_size=64)
 
 #创建网络模型
tudui = Tudui()
 #损失函数
loss_fn = nn.CrossEntropyLoss()
 #优化器
learning_rate = 1e-2
optimizer = torch.optim.SGD(tudui.parameters(), lr=learning_rate)
 
 #设置训练网络的一些参数
 #记录训练的次数
total_train_step = 0
 #记录测试的次数
total_test_step = 0
 #训练的轮数
epoch = 10
 
 #添加tensorboard
writer = SummaryWriter("../logs_train")
 
for i in range(epoch):
    print("------第 {} 轮训练开始------".format(i+1))
    #训练步骤开始
    tudui.train() #网络设为训练模式
    for data in train_dataloader:
        imgs, targets = data
        outputs = tudui(imgs)
        loss = loss_fn(outputs, targets)
 
        # 优化器优化模型
        optimizer.zero_grad() #梯度清零
        loss.backward()
        optimizer.step()
 
        total_train_step = total_train_step + 1
        if total_train_step % 100 == 0: #逢百进一
            print("训练次数：{}, Loss: {}".format(total_train_step, loss.item()))
            writer.add_scalar("train_loss", loss.item(), total_train_step)
 
    # 验证步骤开始
    tudui.eval() #网络设为验证模式
    total_test_loss = 0
    total_accuracy = 0
    with torch.no_grad(): #避免验证过程加入梯度，以节约内存
        for data in test_dataloader:
            imgs, targets = data
            outputs = tudui(imgs)
            loss = loss_fn(outputs, targets)
            total_test_loss = total_test_loss + loss.item()
            accuracy = (outputs.argmax(1) == targets).sum() #argmax(1)：横轴取最大值并输出序号[0,1,0,0,…]
            total_accuracy = total_accuracy + accuracy
 
    print("整体测试集上的Loss: {}".format(total_test_loss))
    print("整体测试集上的正确率: {}".format(total_accuracy/test_data_size))
    writer.add_scalar("test_loss", total_test_loss, total_test_step)
    writer.add_scalar("test_accuracy", total_accuracy/test_data_size, total_test_step)
    total_test_step = total_test_step + 1
    #每epoch保存一个
    torch.save(tudui, "tudui_{}.pth".format(i))
    print("模型已保存") 
writer.close()
 ```
## GPU训练	
改cuda：网络、损失函数、data
① .cuda()
```py
if torch.cuda.is_available():
    tudui = tudui.cuda()
```
② .to(device)
```py
device = torch.device("cuda") #只需修改此处在CPU,GPU之间切换	“cpu”
tudui = tudui.to(device)

device = torch.device("cuda" if torch.cuda.is_available() else “cpu”)
```
## 测试
```py
model = torch.load("tudui_29_gpu.pth", map_location=torch.device('cpu')) 
print(model) 	#训练好的权重代入模型
image = torch.reshape(image, (1, 3, 32, 32))
model.eval()
with torch.no_grad():
    output = model(image)
print(output)
```

# Python
## self
self = 当前对象实例的引用，由 Python 自动传递（无需手动传参）。
本质语法糖：obj.method() → Class.method(obj)。
```py
# 1. 访问实例属性
class Dog:  
    def __init__(self, name):  
        self.name = name  # 绑定到当前实例  

    def bark(self):  
        print(f"{self.name} 在叫！")  # 访问当前实例的属性  
# 2. 调用同类方法
class ImageProcessor:  
    def process(self):  
        self._convert_format()  # 调用当前实例的其他方法  

    def _convert_format(self):  
        pass  
# 3. 支持多实例共存
obj1 = Dog("Buddy")  
obj2 = Dog("Max")  
obj1.name  # "Buddy"  
obj2.name  # "Max"  （数据隔离） 
``` 
```py
# 必须显式声明：方法定义时第一个参数写 self
def method(self): ...  # ✅  
def method(): ...     # ❌ TypeError  

# 静态方法无 self：用 @staticmethod 时禁止用 self
@staticmethod  
def util(): ...      # ✅  
@staticmethod  
def util(self): ...  # ❌  
```
self 是实例的“身份证”，让对象知道自己是谁、能做什么。


## call 回调函数

__call__ 方法: 让一个类的实例像函数一样被调用。
语法糖：obj() → obj.__call__()


def __call__(self, results: dict) -> dict:
这段代码定义了一个名为 __call__ 的特殊方法，它属于一个 Python 类（class）。
-> dict 表示该方法返回一个字典。

当你使用圆括号调用一个类的实例时，Python 解释器会自动调用该实例的 __call__ 方法。
__call__ 方法通常用于执行一些操作，并返回一个结果。
例子：
```py
class MyClass:
    def __init__(self, value):
        self.value = value

    def __call__(self, x):
        return self.value * x

my_instance = MyClass(2)
result = my_instance(3)  # 等价于调用 my_instance.__call__(3)
print(result)  # 输出 6
```
在这个例子中，MyClass 类定义了一个 __call__ 方法，它接收一个参数 x，并返回 self.value * x 的结果。当我们使用圆括号调用 my_instance 实例时，Python 解释器会自动调用 __call__ 方法，并将 3 作为参数传递给它。

__call__ 方法可以让一个类的实例像函数一样被调用，它通常用于执行一些操作，并返回一个结果。让对象像函数一样工作，适合需要封装状态+行为的场景。

## with
在 Python 中，with 语句是一种上下文管理器（Context Manager），用于简化资源的分配和释放过程。它确保在代码块执行前初始化资源，执行后自动清理资源，避免手动管理资源可能导致的错误（如忘记关闭文件、网络连接或释放锁）。
```sh
with 表达式 [as 变量]:
    代码块
```

表达式：返回一个上下文管理器对象（需实现 `__enter__()` 和 `__exit__()` 方法）。
`__enter__()`：进入上下文时调用，返回值可赋给 as 后的变量（可选）。
代码块：执行具体操作。
`__exit__()`：退出上下文时自动调用，负责清理资源（如关闭文件）。

```py
# 使用with语句读取文件内容
with open('test.txt', 'r', encoding='utf-8') as f:
    content = f.read()
    print("文件内容：\n", content)
# 无需手动调用f.close()，with会自动处理
```

## argparser 
```py
import argparse

parser = argparse.ArgumentParser(description="argparse综合示例：支持必选、可选、布尔参数及默认值")

parser.add_argument("name", help="必选：输入姓名（位置参数）")  # 位置参数（无--前缀，必须输入）
parser.add_argument("--age", type=int, help="可选：输入年龄（整数类型）")  # 可选参数（--前缀，需赋值）
parser.add_argument("--debug", action="store_true", help="可选：开启调试模式（无需赋值，存在即True）")  # 布尔开关
parser.add_argument("--mode", default="train", choices=["train", "test"], help="可选：运行模式（默认train）")  # 带默认值和选项限制

args = parser.parse_args()
print(f"姓名：{args.name}，年龄：{args.age}，模式：{args.mode}")

python script.py 张三 --age 25
python script.py 李四 --debug --mode test
python script.py -h（自动生成参数说明）
```
## 数据
glob

### 数据类型
**1. 列表（List）**
- **特点**：有序、可变、可存储任意类型元素。
- **常用操作**：
  ```python
  my_list = [1, 'a', 3.14]        # 创建
  my_list.append(4)               # 末尾添加
  my_list.insert(1, 'b')          # 插入
  my_list.pop(2)                  # 删除索引2的元素
  my_list[0] = 100                # 修改元素
  ```

**2. 元组（Tuple）**
- **特点**：有序、不可变、适合存储常量数据。
- **常用操作**：
  ```python
  my_tuple = (1, 'a', [2, 3])     # 创建
  element = my_tuple[0]           # 访问元素
  # 不可修改元素（如 my_tuple[0] = 2 会报错）
  ```

**3. 字典（Dictionary）**
- **特点**：键值对、无序、键必须可哈希（不可变类型）。
- **常用操作**：
  ```python
  my_dict = {'name': 'Alice', 'age': 30}  # 创建
  my_dict['email'] = 'a@example.com'      # 添加键值对
  value = my_dict.get('name', 'Unknown')  # 安全获取值
  keys = my_dict.keys()                   # 获取所有键
  ```

**4. 集合（Set）**
- **特点**：无序、元素唯一、支持集合运算（并集、交集）。
- **常用操作**：
  ```python
  my_set = {1, 2, 3}              # 创建
  my_set.add(4)                   # 添加元素
  my_set.remove(2)                # 删除元素
  union = my_set1 | my_set2       # 并集
  ```

**5. 字符串（String）**
- **特点**：不可变序列、支持文本操作。
- **常用操作**：
  ```python
  s = "hello"
  substr = s[1:4]                 # 切片（'ell'）
  s_upper = s.upper()             # 转为大写
  ```

+ *args：接收 任意数量的位置参数
+ **kwargs：接收 任意数量的关键字参数
```py
def super_function(name, *args, **kwargs):
  print(f"Name: {name}")
  print(f"Positional Args: {args}")
  print(f"Keyword Args: {kwargs}")
super_function("MyFunc", 1, 2, 3, option1="A", option2="B")
```
### numpy
有些数据集会用更高效的npz格式存取：
NumPy：tofile、fromfile、load 和 save。将NumPy数组存储到文件中，以及从文件中加载数组。
1. tofile
tofile 函数将数组的内容写入到二进制文件中。它不保存数组的形状或数据类型，只是将数据以二进制格式存储。
```py
import numpy as np
# 创建一个示例数组
array = np.array([1, 2, 3, 4, 5])
# 将数组写入到文件中
array.tofile('array.bin')
```
2. fromfile
fromfile 函数从二进制文件中读取数据并将其转换为NumPy数组。它需要指定数据类型和形状，以便正确解析文件中的数据。
```py
# 从二进制文件中读取数据
array = np.fromfile('array.bin', dtype=np.int64)  # 确保 dtype 和文件内容一致
print(array)
```
3. save
save 函数将NumPy数组保存为 .npy 格式的文件，这种格式会保存数组的形状、数据类型等元数据。
```py
# 创建一个示例数组
array = np.array([1, 2, 3, 4, 5])
# 将数组保存到 .npy 文件
np.save('array.npy', array)
```
4. load
load 函数从 .npy 文件中加载数组，恢复保存时的形状和数据类型。
import numpy as np
```py
# 从 .npy 文件中加载数组
array = np.load('array.npy')
print(array)
tofile 和 fromfile 用于处理二进制数据文件，通常不保存数组的元数据（形状和数据类型）。
```
save 和 load 使用 NumPy 的 .npy 格式，保存和加载时会包括数组的形状和数据类型信息。
如果需要保存元数据并且确保数据的完整性，使用 .npy 格式是更好的选择；如果只是处理原始数据，使用二进制格式可能会更高效。

1. 序列解包参数（Unpacking / 星号 * 运算符）
  语法中的 *__grid_conf['dbound'] 称为参数解包（Argument Unpacking）。
   * __grid_conf['dbound'] 是一个列表：[1.0, 17.0, 1.2]。
   * 如果不加 *，代码等价于 np.arange([1.0, 17.0, 1.2])，这会报错，因为函数期望传入 3 个独立的数字作为参数，而你传了一个列表。
   * 加上 * 之后，Python 会自动将列表中的元素拆开，作为独立的 positional arguments 传递。即：np.arange(*[1.0, 17.0, 1.2])  # 等价于 np.arange(1.0, 17.0, 1.2)

2. np.arange(start, stop, step) 函数
  NumPy 提供的一个用来生成等差数值序列的函数，其行为与 PyTorch 的 torch.arange 高度一致：
   * 区间半开性：生成的值范围是 [start, stop)，包含 start，但不包含 stop。
   * 步长支持浮点数：内置原生支持浮点数步长（而 Python 原生的 range() 仅支持整数）。


### Tensor 与 NumPy

#### Tensor 转 NumPy
```python
array = tensor.detach().cpu().numpy()
```
* **`.detach()`（解除梯度计算）**：如果 Tensor 参与了神经网络的计算图（即 `requires_grad=True`），PyTorch 不允许直接将其转换为 NumPy。`.detach()` 会生成一个脱离当前计算图的全新 Tensor。
* **`.cpu()`（转移到内存）**：NumPy 只能处理 CPU 上的数据。如果你的 Tensor 在 GPU 上，必须先通过 `.cpu()` 将其移动到主机内存中。
* **`.numpy()`（格式转换）**：最终将其转换为 `ndarray` 格式。

> **⚠️内存共享**
> 如果 Tensor 本身就在 CPU 上，并且没有计算图（不需要 `.detach().cpu()`），直接调用 `tensor.numpy()` 得到的数组会与原 Tensor **共享底层内存**。修改 NumPy 数组，Tensor 的值也会跟着变（反之亦然）。
> 如果想彻底切断联系，建议使用 `tensor.numpy().copy()`。

#### NumPy 转 Tensor

方法 A：`torch.from_numpy(array)`
这种方式会与原 NumPy 数组**共享内存**（Zero-copy，零拷贝）。转换速度极快，不额外占用内存。
```python
import torch
import numpy as np
arr = np.array([1, 2, 3])
tensor = torch.from_numpy(arr)
# 注意：修改 arr，tensor 也会跟着变！
```
方法 B：`torch.tensor(array)` （深拷贝）
这种方式会重新开辟一块内存，强行拷贝数据。修改原数组不会影响新生成的 Tensor。

**处理 dtype（数据类型陷阱）**：
NumPy 默认的浮点数类型是 `float64`（双精度），而 PyTorch 神经网络默认期望的是 `float32`（单精度）。如果直接将 NumPy 默认数组输入模型，经常会报错 `RuntimeError: expected scalar type Float but found Double`。

解决办法：转换时顺手改变数据类型：
```python
tensor = torch.from_numpy(array).float() 
# 或 
torch.tensor(array, dtype=torch.float32)
```

**移动到 GPU**：
转换后的 Tensor 默认在 CPU 上。如果是为了送入模型计算，需要挂载到 GPU：
```python
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
tensor = torch.from_numpy(array).float().to(device)
```

| 场景 | 代码模板 | 特点 / 注意事项 |
| --- | --- | --- |
| **通用 Tensor 转 NumPy** | `t.detach().cpu().numpy()` | 万能公式，安全可靠 |
| **共享内存转 NumPy** | `t.numpy()` | 极快，但仅限无梯度的 CPU Tensor |
| **NumPy 转 Tensor (共享)** | `torch.from_numpy(arr)` | 推荐，修改一方会影响另一方 |
| **NumPy 转 Tensor (拷贝)** | `torch.tensor(arr)` | 安全隔离，占用双倍内存 |
| **完整输入模型前的预处理** | `torch.from_numpy(arr).float().to(device)` | 解决了默认 float64 导致的类型报错 |

### pkl
.pkl 是 Python 标准库中 pickle 模块生成的二进制文件格式的后缀名。核心作用是对象序列化（Serialization）和反序列化（Deserialization）。它能够将内存中运行的 Python 对象保存到硬盘上，并在以后需要时原封不动地加载回来。
```py
import pickle
my_data = {"vocab_size": 10000, "word_index": {"hello": 1, "world": 2}}
with open('data.pkl', 'wb') as f:
    pickle.dump(my_data, f)
with open('data.pkl', 'rb') as f:
    loaded_data = pickle.load(f)
print(loaded_data)
```
.pkl 在 CV 数据集中的主要作用是“缓存（Caching）”复杂的数据结构，以空间换取时间，加速模型训练的启动过程。
局限：内存爆炸，极差的跨平台与跨语言性，安全隐患
建议：
+ 临时缓存解析好的 Python 标注字典以加快每次启动速度： .pkl
+ 持久化发布数据集标注：JSON 或 Parquet
+ 解决海量小图片读取慢的 I/O 瓶颈：根据框架选择 WebDataset (PyTorch) 或 TFRecord (TensorFlow)

## pdb
在Python代码中插入import pdb; pdb.set_trace()，程序执行到该行时会暂停进入调试模式。此时可以使用以下命令：

1. n 执行下一行
2. s 进入函数调用
3. c 继续运行
4. l 查看当前代码段
5. p 变量名查看变量值
6. q 退出调试

```py
def test():
    for i in range(3):
        import pdb; pdb.set_trace()  # 断点位置
        print(i)

test()

# 运行后会在循环每次迭代时暂停，可检查变量i的值，按n继续下一次循环。
```

## Python的多进程和多线程
+ 进程（Process）：是操作系统进行资源分配和调度的基本单位。每个进程都有自己独立的内存空间、数据栈以及其他系统资源。可以简单地理解为一个正在运行的应用程序实例。
+ 线程（Thread）：是进程内的一个执行单元，是 CPU 调度的最小单位。一个进程可以包含多个线程，这些线程共享该进程的内存空间和资源。
Python 的多线程Multithreading 在 CPU密集型任务中受限于 GIL，无法实现真正的并行处理。GIL 是一把全局锁，它确保在任何时刻，只有一个线程能够执行 Python 的字节码。但多线程在 IO密集型任务中有效，当一个线程在等待 I/O 操作（如文件读写、网络请求、数据库查询）时，它会释放 GIL，让其他线程得以运行。
```py
import threading
if __name__=="__main__":
  threads = [threading.Thread(target=cpu_task) for _ in range(4)] #创建4个线程
  for t in threads:
      t.start()  #启动线程
  for t in threads:
      t.join()  #等待线程执行完毕
```
Python的多进程multiprocessing 适用于CPU密集型任务，每个进程都有自己独立的内存空间，每个进程都由操作系统独立调度，拥有自己的 Python 解释器和 GIL。消耗更多的系统资源
```py
import multiprocessing
if __name__=="__main__":
  process = [multiprocessing.Process(target=cpu_task) for _ in range(4)] #创建4个进程
  for t in process:
      t.start()  #启动进程
  for t in process:
      t.join()  #等待所有进程执行完毕
```

## 其他 
pwd = os.getcwd()   # 获取当前工作目录

self: 在类的上下文中，self 是一种约定，使得方法能够访问和操作实例的属性和其他方法，从而实现类的功能。

hook: hook编程是一种编程模式，是指在程序的一个或者多个位置设置位点（挂载点），当程序运行至某个位点时，会自动调用运行时注册到位点的所有方法。

断言: assert 用于测试一个表达式是否为真。如果表达式为假，程序会抛出 AssertionError 异常，并终止程序运行。它通常用于调试和检查程序中某些假设是否成立。

**super() 函数**: super() 是 Python 中的一个内置函数，用于调用父类（也称为超类）的方法。
在 Python 中，super().__init__() 核心作用是继承并初始化 PyTorch 基类 nn.Module 的所有底层架构
可以把 super().\__init\__() 理解为“激活 PyTorch 对当前类的托管”。只有执行了这一行，你定义的网络层才真正获得了反向传播、显存转换（.cuda()）和参数更新的能力。底层环境就绪，才可以安全地注册子模块
传统写法：nn.Module.__init__(self) 也可以运行，但这属于硬编码。
使用 super() 的优势：在复杂的多重继承（一个子类继承多个父类）场景下，super() 会严格按照 MRO （Method Resolution Order，方法解析顺序）顺序只调用一次每个父类的构造函数，避免了父类被重复初始化或漏掉初始化的问题。

运行windows超长路径前面要加\\\\?\\

## PEP8规范
PEP 8 是 Python 的官方代码风格指南，它为 Python 代码的格式化提供了一套约定，以增强代码的可读性和一致性。遵循 PEP 8 规范是成为一名专业 Python 开发者的基本要求。
PEP 8 的核心在于“可读性至关重要”（Readability counts）。当代码易于阅读时，也更容易理解、调试和维护。

### 1\. 命名规范 (Naming Conventions)

  * **变量名 (Variables):** 使用小写字母，并用下划线分隔单词，即蛇形命名法 (snake\_case)。
      * 正确: `my_variable`, `user_name`
      * 错误: `myVariable`, `UserName`
  * **函数名 (Functions):** 与变量名相同，使用蛇形命名法。
      * 正确: `def calculate_sum():`
      * 错误: `def CalculateSum():`
  * **常量 (Constants):** 使用全部大写字母，并用下划线分隔。
      * 正确: `MAX_OVERFLOW`, `PI`
      * 错误: `max_overflow`, `pi`
  * **类名 (Classes):** 使用首字母大写的驼峰命名法 (CapWords or PascalCase)。
      * 正确: `class MyClass:`
      * 错误: `class my_class:`
  * **模块名 (Modules):** 应该是简短的、全小写的名字。如果需要，可以使用下划线。
      * 正确: `my_module.py`
      * 错误: `MyModule.py`

### 2\. 代码布局 (Code Layout)

  * **缩进 (Indentation):** 使用 4 个空格作为一级缩进。这是 Python 中最严格的规则之一。绝对不要混用制表符和空格。

  * **每行最大长度 (Maximum Line Length):** 每行代码的长度不应超过 79 个字符。这有助于在小屏幕上并排查看多个文件。

  * **空行 (Blank Lines):**

      * 顶级函数和类定义之间应有两个空行。
      * 类中的方法定义之间应有一个空行。
      * 在函数内部，可以使用空行来分隔逻辑上独立的代码块。

  * **换行 (Line Breaks):** 当一行代码过长时，需要进行换行。Python 推荐在括号、方括号和花括号内换行。如果不能，可以在操作符前换行。

    ```python
    # 推荐的换行方式
    def my_function(
            param_one, param_two,
            param_three, param_four):
        return param_one + param_two
    ```

### 3\. 导入 (Imports)

  * `import` 语句应该放在文件的顶部，仅在模块注释和文档字符串之后。

  * `import` 应该按照以下顺序分组：
    1.  标准库导入 (e.g., `os`, `sys`)
    2.  第三方库导入 (e.g., `numpy`, `pandas`)
    3.  本地应用程序/库的特定导入
  * 在每个组之间留一个空行。
  * 避免使用通配符导入 (`from module import *`)，因为它会使命名空间变得不清晰。
    ```python
    # 正确的导入顺序
    import os
    import sys

    import numpy as np

    from my_project import my_module
    ```

### 4\. 空格的使用 (Whitespace in Expressions and Statements)

  * **二元操作符:** 在二元操作符（如 `+`, `-`, `*`, `/`, `=`, `==`, `<`）的两侧各留一个空格。
      * 正确: `x = 1`
      * 错误: `x=1`
  * **函数调用和定义:** 函数名和左括号之间不应有空格。
      * 正确: `print('hello')`
      * 错误: `print ('hello')`
  * **逗号:** 逗号后面应该有一个空格，但前面不应该有。
      * 正确: `[1, 2, 3]`
      * 错误: `[1,2,3]`

### 5\. 注释 (Comments)

  * 注释应该与代码保持同步，当代码更改时，注释也应相应更新。

  * **块注释 (Block Comments):** 用于注释一段代码。每行都以 `#` 和一个空格开头。

  * **行内注释 (Inline Comments):** 在代码行的末尾，应至少与代码隔开两个空格，并以 `#` 和一个空格开头。

    ```python
    x = x + 1  # 这是一个行内注释
    ```

  * **文档字符串 (Docstrings):** 为所有公共模块、函数、类和方法编写文档字符串。文档字符串以 `"""` 开头和结尾。

    ```python
    def calculate_sum(a, b):
        """这是一个计算两个数之和的函数。"""
        return a + b
    ```

### 自动化地符合 PEP 8

  * **`flake8`**: 这是一个非常流行的工具，它整合了 `PyFlakes` (检查代码错误)、`pycodestyle` (检查代码风格) 和 `McCabe` (检查代码复杂度)。

      * **安装**: `pip install flake8`
      * **使用**: `flake8 your_script.py`。

  * **`autopep8`**: 这个工具会自动将代码格式化为符合 PEP 8 风格。它比 `black` 更灵活，但也意味着在不同开发者之间可能存在细微的风格差异。

      * **安装**: `pip install autopep8`
      * **使用**: `autopep8 --in-place your_script.py`