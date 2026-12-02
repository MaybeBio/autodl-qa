# AutoDL 决策速查表

## 1. 决策规则

| 情况 | 决策 | 理由 |
|---|---|---|
| 不用 GPU 的工作（写码、传数据） | 无卡模式开机 | ¥0.1/小时，释放 GPU |
| 不确定任务时长 | 训练命令后接 `; /usr/bin/shutdown` | 跑完立即停计费 |
| 需要运行数小时 | screen/tmux 或 JupyterLab 终端 + 日志重定向 | SSH 断线会杀进程 |
| 长期稳定用同一配置 | 包年包月 | 预留 GPU、单价更低 |
| 短期弹性/可能不用 | 按量计费 | 关机即停 |
| 长期用但可能中途停 | 包年包月，不用时转按量退款 | 按实际时长对应单价结算 |
| 数据集大、IO 要求高 | 数据放 `/root/autodl-tmp` | 本地盘 IO 高 |
| 多实例共享/重要数据 | 放 `/root/autodl-fs` | 多副本、共享 |
| 框架版本内置没有 | Miniconda 镜像 + pip 装框架 | 免装 cudatoolkit |
| 需要 PyTorch | pip 安装并去掉 `-f` | conda 官方命令可能装成 CPU 版 |
| GPU 利用率低、CPU 跑满 | 加 CPU 核/换主机或调 `num_workers` | 数据预处理瓶颈 |
| GPU 利用率 90%+ | 多卡或更强 GPU | 算力瓶颈 |
| 显存不够 | bs=1 找边界 → 换大显存卡/多卡/梯度累积 | 先量化需求 |
| 显存不释放 | `ps -ef` → `kill -9` | 残留进程 |
| 进程被 Killed | 升配内存或换大内存主机 | 内存超配额 |
| 多实验调参 | 不同主机各开实例 | 避免 CPU/GPU 争抢 |
| 同实例多卡 | 每次一个实验或 DDP | 避免线程/资源争抢 |
| 对外提供 Web 服务 | 启动在 6006/6008 | 平台固定映射 |
| 需要任意端口 | SSH 隧道 | 个人无独立公网 IP |
| 企业正式开放端口 | 企业认证后开放 | 个人不可 |
| 一个端口多个服务 | proxy_in_instance 路径路由 | 平台只映射两个端口 |
| GitHub/HF 慢 | `source /etc/network_turbo` | 内置加速 |
| 加速用完 | `unset http_proxy https_proxy` | 避免影响正常网络 |
| 换主机/换地区 | 同地区克隆优先；跨地区镜像+数据搬移 | 克隆最快 |
| 跨地区搬数据 | tar 流或网盘 | 小文件 SCP 慢 |
| 复用环境 | 保存镜像 | 只含系统盘 |
| 批量创建实例 | 容器实例 Pro API | 普通实例无 API |
| 昇腾/摩尔线程 | 官方镜像 + 换 `npu()`/`musa()` | 后端 API 差异 |
| 文件存储报满但空间够 | 查 inode（20 万上限） | 小文件过多 |
| SSH 换镜像后连不上 | 删 `known_hosts` | 指纹变化 |

## 2. 决策树：任务该放哪里跑

```
任务开始
├─ 需要 GPU 计算？
│  ├─ 否 → 无卡模式（¥0.1/h）
│  └─ 是
│     ├─ 显存需求 > 24GB？ → 48GB(A40/4090-48G) 或 80GB(A100)
│     ├─ 需要多卡？ → 单机多卡（升降配置），不要多机
│     └─ 单卡够 → 3090/4090/A5000 按预算选
└─ 任务时长
   ├─ < 几分钟 → 直接终端跑
   └─ > 几分钟 → screen/JupyterLab 终端 + 日志 + 完成 shutdown
```

## 3. 决策树：连不上/跑不动

```
问题
├─ 连不上
│  ├─ SSH 基础连接报 fingerprint → 删 known_hosts
│  ├─ 权限报错 → 修私钥/config 权限
│  ├─ VSCode 连错实例 → 改 config Host 别名
│  └─ 换镜像后出现 → 删 known_hosts
├─ Web 打不开
│  ├─ 页面空白/图标可见 → 关 VPN / 直连 / PAC / 清缓存 / 换浏览器
│  ├─ 校园网 → 换热点
│  └─ jupyter-lab 命令报错 → 重装 jupyterlab
└─ 跑不动
   ├─ GPU 利用率 0 → 查 CPU 版框架 / CUDA≥11.x / 代码
   ├─ 显存 OOM → bs=1 边界 / 杀残留进程
   ├─ Killed → 内存超配额
   └─ 慢 → 按 GPU→CPU→代码 顺序
```

## 4. 阈值与默认值

| 项目 | 数值 |
|---|---|
| 系统盘 | 30GB 免费 |
| 数据盘 | 50GB 免费；扩容约 ¥0.0066/GB/日 |
| 文件存储 | 20GB 免费；¥0.01/GB/日；inode 20 万 |
| 镜像存储 | 30GB 免费；¥0.01/GB/日；默认 20 个 |
| 网盘 | 20GB 免费；¥0.30/GB/月 |
| 无卡模式 | ¥0.1/小时 |
| 容器实例释放 | 连续关机 15 天 |
| Pro 释放 | 连续关机 60 天 |
| Pro 系统盘 | 30GB ¥0.1/日，最大 500GB |
| 每 GPU CPU 配比 | 建议 4~8 核 |
| 单次训练目标时长 | 24 小时内 |
| 微信消息 | 50 条/日，5 条/分钟 |
| 欠费删数据风险 | 欠费 > 50 元 |
| 文件存储清空 | 3 个月未登录或欠费 50 元+ |

## 5. 关键命令速查

```bash
# 磁盘/空间
source ~/.bashrc
du -sh <dir>; df -h
rm -rf /root/miniconda3/pkgs/*      # conda 历史包

# GPU/进程
nvidia-smi -l 1
ps -ef | grep <kw> | awk '{print $2}' | xargs kill -9

# 守护/日志
screen -S train; python train.py > train.log 2>&1; tail -f train.log
# Ctrl+A, D 离开；screen -r train 恢复
python train.py; /usr/bin/shutdown

# 上传下载（本地执行）
scp -rP <port> ./dir root@<host>:/root/autodl-tmp
tar cf - * | ssh -p <port> root@<host> "cd /root/autodl-tmp && tar xf -"

# 端口
ssh -CNg -L 6006:127.0.0.1:6006 root@<host> -p <port>
./proxy_in_instance        # 6006 多服务路由

# 网络加速
source /etc/network_turbo
unset http_proxy && unset https_proxy

# 环境
conda create -n env python=3.10
conda init bash && source /root/.bashrc
conda activate env
ipython kernel install --user --name=env

# 异构卡
import torch_npu; x.npu()       # 昇腾
import torch_musa; x.musa()     # 摩尔线程
npu-smi info watch
mthreads-gmi
```

## 6. 典型信号

| 看到这个 | 多半是 |
|---|---|
| CPU 全核 100%、GPU 低、Intel CPU | NumPy 是 OpenBLAS 版，换 MKL |
| 显存占用但 GPU Util 0 | 代码没用 GPU 或 CUDA 版本不够 |
| 程序停了显存还在 | 残留进程，`kill -9` |
| Killed | 内存超配额 |
| `no kernel image is available` | 框架 CUDA 版本太低 |
| `driver too old` | 框架 CUDA 版本高于驱动 |
| JupyterLab 图标在、页面空白 | VPN/网络/缓存 |
| 文件存储空间够却报满 | inode 20 万 |
| VSCode 连到别的实例 | config Host 别名冲突 |
| 训练一开始很快后来越来越慢 | 数据加载/日志/保存模型频率 |
| 精度和 CPU 对不上 | TF32 开启 |
