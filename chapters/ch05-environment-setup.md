# 第5章 环境配置与依赖安装

## 本章解决什么问题
选哪个镜像、装什么版本的 Python/PyTorch/TensorFlow/CUDA、怎么建 conda 环境、怎么让 JupyterLab 用上新环境、怎么加速下载、怎么把环境放数据盘。

## 核心思路
**优先用平台内置镜像**；内置没有合适框架版本时，选一个 CUDA 匹配的 Miniconda 镜像，在容器内装框架；都不满足再自装 CUDA/Python。绝大多数情况**不需要单独安装 CUDA/cuDNN**，框架自带编译好的版本。

## Q&A

### Q1 平台内置了哪些框架版本？
**A**（官方镜像表，节选）：

| 框架 | 版本 | Python | CUDA |
|---|---|---|---|
| PyTorch | 1.1.0 | 3.7 | 10.0 |
| PyTorch | 1.7.0 | 3.8 | 11.0 |
| PyTorch | 1.8.1 | 3.8 | 11.1 |
| PyTorch | 1.9.0 | 3.8 | 11.1 |
| PyTorch | 1.10.0 | 3.8 | 11.3 |
| PyTorch | 1.11.0 | 3.8 | 11.3 |
| PyTorch | 2.0.0 | 3.8 | 11.8 |
| PyTorch | 2.1.0 | 3.10 | 12.1 |
| PyTorch | 2.1.2 | 3.10 | 11.8 |
| PyTorch | 2.3.0 | 3.12 | 12.1 |
| PyTorch | 2.5.1 | 3.12 | 12.4 |
| PyTorch | 2.7.0 | 3.12 | 12.8 |
| PyTorch | 2.8.0 | 3.12 | 12.8 |
| TensorFlow | 1.15.5 | 3.8 | 11.4 |
| TensorFlow | 2.5.0 | 3.8 | 11.2 |
| TensorFlow | 2.9.0 | 3.8 | 11.2 |
| Miniconda | conda3 | 3.7 | 9.0 |
| Miniconda | conda3 | 3.8 | 10.1/10.2/11.1/11.3/11.6/11.8 |
| Miniconda | conda3 | 3.10 | 11.8 |
| TensorRT | 8.5.1 / 8.6.1 | 3.8 | 11.8 |
| PaddlePaddle | 2.2.0 / 2.4.0 | 3.8 | 11.2 |
| Gromacs | 2022.2 / 2023.2 | 3.8 / 3.10 | 11.4 / 11.8 |

平台镜像系统为 Ubuntu，多数 18.04，少数 20.04。**完整表以官网镜像页为准。**

### Q2 推荐的环境配置姿势是什么？
**A**：按优先级：

1. **平台镜像里有需要的框架版本** → 直接用内置镜像。
2. 没有合适框架版本 → 查框架需要的 CUDA 版本（如 PyTorch 1.9.0 需要 CUDA 11.1），选对应 CUDA 的 **Miniconda 镜像**，在容器内装框架，免去装 cudatoolkit。
3. 以上都不满足 → 随便选一个 Miniconda 镜像，开机后自装框架、CUDA、甚至其他 Python 版本。

平台内置 CUDA 均带 `.h` 头文件，二次编译方便；conda 安装的 cudatoolkit 一般不带头文件。

### Q3 怎么创建其他版本的 Python 环境？
**A**：所有镜像都带 Miniconda（路径 `/root/miniconda3`）：

```bash
conda create -n my-env python=3.7
conda init bash && source /root/.bashrc
conda activate my-env
python --version
```

TF 1.14 等必须 Python 3.6/3.7 的场景，用 Miniconda 建虚拟环境即可。

### Q4 怎么安装 PyTorch / TensorFlow？
**A**：

```bash
# PyTorch：从官网 previous-versions 找版本，推荐 pip
pip install torch==2.4.1 torchvision==0.19.1 torchaudio==2.4.1

# TensorFlow：从官网找对应 whl
pip install https://storage.googleapis.com/tensorflow/linux/gpu/tensorflow_gpu-2.6.0-cp38-cp38-manylinux2010_x86_64.whl
```

**重要**：Torch 官方的 conda 安装命令在国内常装成 **CPU 版**（有 bug）；推荐 pip，并且**去掉 `-f` / `--index-url` 参数**，这样走国内 pip 源，速度更快。
验证 GPU 版：

```python
import torch
print(torch.__version__)        # 版本号带 cu 才是 CUDA 版
print(torch.cuda.is_available())
```

### Q5 需要单独安装 CUDA/cuDNN 吗？
**A**：没有二次编译需求时**不需要**。框架内置编译好的 CUDA，框架版本与 CUDA 版本对应，只需关注框架版本。
查询镜像自带的 CUDA/cuDNN：

```bash
ldconfig -p | grep cuda      # 输出 .so 后数字即版本，如 libnvrtc.so.11.0
ldconfig -p | grep cudnn
conda list | grep cudatoolkit
conda list | grep cudnn
```

注意：`nvidia-smi` 显示的 CUDA Version 只是驱动支持的**最高** CUDA 版本，不代表实例装的就是该版本。

### Q6 怎么安装其他版本的 CUDA/cuDNN？
**A**：
**方法一：conda（简单，一般无头文件）**

```bash
conda install cudatoolkit==11.3
conda install cudnn==8.2
conda search cudatoolkit        # 不知道版本时搜索
```

**方法二：官方安装包（需要编译/头文件时）**

```bash
# CUDA：https://developer.nvidia.com/cuda-toolkit-archive
chmod +x cuda_xxx.run
./cuda_xxx.run                  # 只装 CUDA，不装驱动

# cuDNN：解压后把库和头文件放入 CUDA 目录
mv cuda/include/* /usr/local/cuda/include/
chmod +x cuda/lib64/* && mv cuda/lib64/* /usr/local/cuda/lib64/

echo "export LD_LIBRARY_PATH=/usr/local/cuda/lib64/:${LD_LIBRARY_PATH}" >> ~/.bashrc
source ~/.bashrc && ldconfig
```

默认镜像内置原生 CUDA/cuDNN；自己装了 conda cudatoolkit 后，一般优先使用 conda 中的版本。

### Q7 怎么让 JupyterLab 用新建的 conda 环境？
**A**：

```bash
conda activate tf
conda install ipykernel
ipython kernel install --user --name=tf
```

之后新建 Notebook 时可选 `tf` kernel；已有 Notebook 在 Kernel 菜单里切换。

### Q8 怎么把 conda 环境装到数据盘？
**A**：系统盘只有 30GB，环境大时放数据盘：

```bash
mkdir -p /root/autodl-tmp/conda/pkgs
conda config --add pkgs_dirs /root/autodl-tmp/conda/pkgs
mkdir -p /root/autodl-tmp/conda/envs
conda config --add envs_dirs /root/autodl-tmp/conda/envs
cat /root/.condarc             # 确认路径已写入
```

取消：编辑 `/root/.condarc` 删除对应行。
清理环境：`conda deactivate` → `conda remove -n tf --all`；清理缓存：`conda clean -y --all`。

### Q9 pip/conda 下载慢怎么办？
**A**：使用国内源加速；网络高峰某个源慢时切换其他源（阿里云源高峰可能限速）。网页上修改源后直接确定，无需重启实例；也可以在命令中直接指定源。
系统依赖用 apt：

```bash
apt-get update                          # 一次即可
apt-get install -y zip
apt-cache search xxxx                   # 不知道包名时搜索
```

### Q10 HuggingFace 模型占满系统盘怎么办？
**A**：默认缓存在 `/root/.cache`。重定向到数据盘：

```bash
export HF_HOME=/root/autodl-tmp/cache/
# 或在 Python 中
import os
os.environ['HF_HOME'] = '/root/autodl-tmp/cache/'
```

## 实战示例：构建 TensorFlow 1.15 环境并注册 Jupyter kernel

```bash
# 1. 选 Miniconda + CUDA 11.4 镜像（TF 1.15.5 对应 CUDA 11.4）
conda create -n tf python=3.7
conda init bash && source /root/.bashrc
conda activate tf

# 2. 安装 TF，conda 会自动解析对应 cuda/cudnn
conda install tensorflow-gpu==1.15.0

# 3. 验证
python - <<'PY'
import tensorflow as tf
hello = tf.constant('Hello, TensorFlow!')
sess = tf.Session(config=tf.ConfigProto(log_device_placement=True))
print(sess.run(hello))
PY

# 4. 注册 kernel
conda install ipykernel
ipython kernel install --user --name=tf
```

## 参考表：环境相关路径

| 内容 | 路径/命令 |
|---|---|
| Miniconda | `/root/miniconda3` |
| 默认 Python | `/root/miniconda3/bin/python` |
| conda 环境 | `/root/miniconda3/envs/{name}` |
| conda 配置 | `/root/.condarc` |
| 系统 CUDA | `/usr/local/cuda` |
| 依赖缓存 | `/root/.cache`（HF 可用 `HF_HOME` 改到数据盘） |

## 反模式（不要这样做）
- **没编译需求也去装 CUDA**：框架已自带匹配版本，白折腾。
- **用 conda 官方命令装 PyTorch**：可能得到 CPU 版；用 pip 并去掉 `-f`。
- **在系统盘建超大 conda 环境**：30GB 容易满；用 `envs_dirs` 放数据盘。
- **用 `nvidia-smi` 的 CUDA Version 判断框架 CUDA 版本**：那只是驱动支持上限。
- **高峰期死磕一个源**：换源或错峰下载。
- **忘记 `source ~/.bashrc`**：`conda activate` 可能不生效。

## 本章要点
1. 优先内置镜像；其次 Miniconda 镜像 + 自装框架；最后全自装。
2. 框架版本决定 CUDA 版本，一般不用单独装 CUDA/cuDNN。
3. PyTorch 用 pip 安装，去掉 `-f` 走国内源，避免 conda CPU 版。
4. conda 环境三步：`create` → `conda init bash && source` → `activate`。
5. JupyterLab 用 `ipykernel` + `ipython kernel install` 注册新环境。
6. 大环境放数据盘：配置 `pkgs_dirs` 和 `envs_dirs`。
7. HuggingFace 缓存用 `HF_HOME` 重定向到 `/root/autodl-tmp/cache/`。

## 关联章节
- **第1章**：镜像选择与实例创建。
- **第2章**：CUDA 11.x 与安培卡兼容性。
- **第3章**：系统盘空间不足的清理。
- **第12章**：JupyterLab 打不开、不能调用 GPU。
