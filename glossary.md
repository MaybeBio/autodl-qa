# 术语表

## 平台与实例

| 术语 | 说明 | 章节 |
|---|---|---|
| 容器实例 Pro | 存算分离、有 API、系统盘付费、连续关机 60 天释放 | 1, 10 |
| 系统盘 | 根目录 `/` 及以下（特殊目录除外），30GB，会保存进镜像，重置/换镜像清空 | 1 |
| 数据盘 | `/root/autodl-tmp`，本地盘，默认 50GB 可扩容，关机保留，不进镜像 | 1, 3 |
| 镜像 | 系统盘快照；保存镜像不含数据盘；不支持从外部导入 | 8 |
| 重置系统 | 清空系统盘并恢复到镜像初始状态，数据盘不受影响 | 1 |
| 释放周期 | 容器实例连续关机 15 天、Pro 60 天，实例被释放且数据清空 | 1, 7 |
| 升降配置 | 关机后调整 GPU 数量，CPU/内存随 GPU 数量相应调整 | 1 |
| 无卡模式 | 0.5 核 / 2GB / 无 GPU，¥0.1/小时，适合调试和传数据 | 1, 7 |
| 裸金属服务器 | 整机包月起租，可使用 Docker；容器实例内不支持 Docker | 1 |
| GPU 独占 | 实例对分配给它的 GPU 独占，不与他人共享 | 1, 2 |
| 区域 | `region` 或 `data_center`，如 westDC2、beijingDC2，决定库存、价格和迁移成本 | 1, 10 |
| 社区镜像 | 平台或用户提供的预配置镜像，重置后回到镜像初始状态 | 1 |
| 克隆实例 | 同地区迁移的最快方式，可勾选同时拷贝数据盘 | 8 |

## 存储与数据

| 术语 | 说明 | 章节 |
|---|---|---|
| `autodl-tmp` | 数据盘挂载路径，本地盘，适合高 IO 训练数据 | 1, 3 |
| `autodl-fs` | 文件存储挂载路径，网络共享盘，20GB 免费 | 1, 3 |
| `autodl-pub` | 公共数据只读目录 | 1, 3 |
| AutoPanel | 实例内的 Web 工具入口，含公网网盘、TensorBoard 等 | 3, 6 |
| AES / AutoPanel 加密 | 网盘授权信息用独立密码派生密钥加密，AutoDL 也无法解密 | 3 |
| inode 上限 | 文件存储文件数量上限 20 万，超出会报磁盘满 | 3, 12 |
| arc | 小工具，支持 tar/zip/rar/7z 解压，zip/tar 压缩 | 3 |
| 文件存储 | 网络共享存储，多副本可靠，IO 一般，可跨实例共享 | 3, 8 |

## 计费与生命周期

| 术语 | 说明 | 章节 |
|---|---|---|
| 按量计费 | 开机开始、关机结束计费，精确到秒，可升降配和迁移 | 7 |
| 包年包月 | 预付费、预留 GPU、长期更便宜，租期内一直计时 | 7 |
| 自动关机 | 训练命令后接 `shutdown`，跑完立即停止计费 | 6, 7 |
| `shutdown` | `/usr/bin/shutdown`，用于训练完成后关机 | 6, 7 |
| 弹性部署（ESD） | 企业认证后可用的部署产品，API 支持 ReplicaSet/Job/Container | 10 |
| NFS / 专用文件存储 | 可通过 API 切换挂载 | 10 |

## 环境与框架

| 术语 | 说明 | 章节 |
|---|---|---|
| Anaconda / Miniconda | 所有镜像内置 Miniconda，路径 `/root/miniconda3` | 5 |
| `conda envs_dirs` / `pkgs_dirs` | 把 conda 环境和包缓存重定向到数据盘 | 5 |
| `ipykernel` | 把 conda 环境注册到 JupyterLab 的 kernel | 5 |
| `HF_HOME` | HuggingFace 缓存目录环境变量，可重定向到数据盘 | 5 |
| CUDA `cuda_v_from` | API 中的整数编码，113 表示 CUDA ≥ 11.3 | 10 |
| cuDNN | NVIDIA 深度神经网络加速库，框架自带 | 5 |
| DDP | `torch.nn.DistributedDataParallel`，单机多卡优先于 DP | 2 |
| DALI | NVIDIA 数据读取加速库（C++/CUDA），缓解 CPU 预处理瓶颈 | 2 |
| MKL / OpenBLAS | NumPy 的底层加速库；Intel CPU 上 MKL 可能快几倍 | 2 |
| TF32 | Ampere 引入的数值类型，精度低于 FP32，可用 `allow_tf32=False` 关闭 | 2 |
| Ampere 架构 | NVIDIA 30 系及 A40/A100 等，需要 CUDA 11.1+ | 2 |

## 远程连接与网络

| 术语 | 说明 | 章节 |
|---|---|---|
| `ssh -CNg -L` | SSH 隧道，把实例端口映射到本地 | 4, 9 |
| `ssh -CNg -R` | SSH 隧道，把本地端口映射到实例 | 4, 9 |
| `scp -rP` | 远程拷贝命令，注意是大写 `P` | 3, 8 |
| `screen` / `tmux` | 守护进程工具，防止 SSH 断线终止程序 | 6 |
| 自定义服务 | 实例的 6006/6008 端口映射到公网地址 | 4, 9 |
| `proxy_in_instance` | 轻量路由转发程序，在 6006 端口按路径分发多个服务 | 6, 9 |
| 学术加速 / `network_turbo` | `source /etc/network_turbo`，加速 GitHub 和 HuggingFace | 9 |
| 微信消息 API | 训练进度或异常通知，50 条/日、5 条/分钟 | 6, 9 |
| `DISPLAY=:1` | VNC 远程桌面环境变量，运行 GUI 程序前设置 | 4 |
| VNC / TurboVNC | 远程桌面方案，6006 端口加 SSH 隧道 | 4 |

## 训练与排障

| 术语 | 说明 | 章节 |
|---|---|---|
| `nvidia-smi` | 查看 GPU 显存和利用率的命令 | 2, 12 |
| Killed | 进程内存超配额被系统终止 | 12 |
| 爆显存 / CUDA OOM | 显存不足报错；用 batch size=1 逐步增大找边界 | 12 |
| 多机多卡 | 平台不再支持开通内网 IP 做多机并行，优先单机多卡 | 6 |
| `openmpi` | MPI 实现；平台建议用 mpich | 6 |

## 异构硬件

| 术语 | 说明 | 章节 |
|---|---|---|
| AICore(%) | 昇腾 `npu-smi info` 中表示 NPU 使用率的字段 | 11 |
| `npu()` / `torch_npu` | 昇腾设备 API 与后端包 | 11 |
| `musa()` / `torch_musa` | 摩尔线程设备 API 与后端包 | 11 |
| MindIE | 华为推理服务框架，需改 `config.json` 并加载环境变量 | 11 |
| MindSpore | 华为 Ascend 训练/推理框架 | 2 |
| MLU | 寒武纪加速卡，暂不支持训练，推理需 int8 量化 | 2 |
| `libEGL_nvidia` | Vulkan headless ICD 必须使用的库，不能用 `libGLX_nvidia` | 11 |
