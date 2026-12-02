---
name: autodl-qa
description: "AutoDL GPU 算力租赁平台问答手册（来自官方帮助文档）。当你需要在 AutoDL 上租用/开关机实例、选择 GPU、上传下载数据、配置 Python/CUDA/conda 环境、用 SSH/VSCode/PyCharm/JupyterLab 连接、跑训练任务、开守护进程、保存镜像、迁移实例、计费省钱、调用 API、使用昇腾/摩尔线程或排查故障时使用。"
---

# AutoDL 平台问答手册

**来源**：AutoDL 官方帮助文档（74 篇） | **主题章节**：12 | **生成日期**：2026-12-02

## 怎么用这个 skill

- 直接问问题，例如「数据盘满了怎么清」「SSH 断线训练会停吗」「包年包月转按量怎么退款」「4090 为什么 GPU 利用率是 0」。
- 问某章：「autodl-qa 第3章」「存储怎么选」。
- 问某主题：先看下面的 Topic Index，我会读取对应章节再回答。
- 需要速查：读 `cheatsheet.md`；术语：`glossary.md`；操作套路：`patterns.md`。

**回答原则**：先给结论和命令，再给理由；涉及费用/版本以官网现价与当前镜像为准。本 skill 只覆盖官方文档内容，未覆盖的细节建议查官网或问客服。

---

## 核心决策（先看这里）

### 实例与存储
- **关机数据保留，但容器实例连续关机 15 天（Pro 60 天）或主机下架会释放并清空数据**，已释放不可找回。
- 系统盘 `/`：30GB，本地快，**进镜像**，重置/换镜像会清空。
- 数据盘 `/root/autodl-tmp`：50GB 起，本地快，**不进镜像**，训练数据放这里。
- 文件存储 `/root/autodl-fs`：20GB 免费，网络盘、多副本，重要数据/共享放这里。
- 公共数据 `/root/autodl-pub`：只读。
- **本地盘无冗余，重要数据必须备份到文件存储/网盘/本地。**

### 选卡
- 显存决定能否跑，算力/带宽决定跑多快；先定显存再定型号。
- CPU/内存按 GPU 数量成倍分配；每 GPU 建议 4~8 核。
- 3060/3080Ti/3090/4090/A4000/A5000/A40/A100 等安培卡需要 **CUDA 11.x**。
- 支持单机多卡（升降配置）；**不再支持多机多卡**（无内网 IP，多数卡无 IB/NVLink）。

### 省钱
- 不用 GPU 时用**无卡模式**（0.5 核/2GB/无卡，¥0.1/小时）。
- 先 1 卡调试，再升降配置到多卡。
- 训练完接 `/usr/bin/shutdown` 自动关机。
- 按量计费按**开机时间**计费，不是按 GPU 调用；关机即停。
- 长期用包年包月；不用时转按量退款按已用时长对应单价结算，通常最经济（代金券不退）。

### 环境
- 优先内置镜像；没有合适框架版本 → 选 CUDA 匹配的 Miniconda 镜像 + pip 装框架。
- 一般**不需要单独装 CUDA/cuDNN**，框架自带。
- PyTorch 用 pip 装并**去掉 `-f`**（conda 官方命令易装成 CPU 版）。
- conda 环境：`conda create -n env python=X` → `conda init bash && source /root/.bashrc` → `conda activate env`。

### 运行任务
- 长任务必须脱离 SSH：`screen -S name`（`Ctrl+A, D` 离开，`screen -r name` 恢复）或 JupyterLab 终端。
- 日志重定向：`python train.py > train.log 2>&1`，`tail -f train.log`。
- TensorBoard 读 `/root/tf-logs`；Visdom 用 SSH 隧道或 6006。
- 对外服务：单服务启动在 **6006/6008** 用「自定义服务」地址；任意端口用 SSH 隧道；多服务用 `proxy_in_instance` 路由。
- 学术加速：`source /etc/network_turbo`（只加速 GitHub/HuggingFace），用完 `unset http_proxy https_proxy`。

### 排障顺序
磁盘 `du -sh` → GPU `nvidia-smi` → CPU/内存 `top`/实例监控 → 进程 `ps -ef` → 网络（VPN/校园网/known_hosts/config 别名）。

- GPU 利用率 0：查 CPU 版框架、CUDA 版本、代码是否真用 GPU。
- 显存不释放：`ps -ef` 找 PID → `kill -9`。
- Killed：内存超配额，升配。
- 换镜像后连不上：删 `known_hosts`。

---

## 章节索引

| # | 主题 | 主要内容 |
|---|---|---|
| [ch01](chapters/ch01-platform-instance-basics.md) | 平台入门与实例创建 | 容器实例 vs Pro、创建、数据保留、系统盘/数据盘、升降配置、重置、无卡模式、首次跑通 |
| [ch02](chapters/ch02-gpu-selection-performance.md) | GPU 选型与性能调优 | GPU 架构分类、卡数/显存/CPU/内存选择、瓶颈分析、NumPy/MKL、TF32 精度 |
| [ch03](chapters/ch03-storage-data.md) | 存储与数据管理 | 四类存储、网盘、SCP、FileZilla、文件存储、数据盘扩容、压缩解压 |
| [ch04](chapters/ch04-remote-dev-tools.md) | 远程连接与开发工具 | SSH/免密、JupyterLab、VSCode、PyCharm、FileZilla、XShell、SSH 隧道、6006/6008、VNC |
| [ch05](chapters/ch05-environment-setup.md) | 环境配置与依赖安装 | 内置镜像表、Python/conda、PyTorch/TF、CUDA/cuDNN、Jupyter kernel、环境放数据盘、HF_HOME |
| [ch06](chapters/ch06-training-jobs-daemon.md) | 训练任务运行与守护进程 | screen/tmux、日志、自动关机、多机多卡、TensorBoard、Visdom、MPI、多服务、微信通知 |
| [ch07](chapters/ch07-billing-cost-lifecycle.md) | 计费、省钱与生命周期 | 按量/包月、退款规则、数据盘/文件存储/镜像/网盘计费、无卡模式、释放规则、欠费 |
| [ch08](chapters/ch08-image-migration-backup.md) | 镜像、迁移与备份 | 保存/加载/共享镜像、同地区克隆、跨地区/跨账号迁移、备份、故障赔偿 |
| [ch09](chapters/ch09-network-acceleration-services.md) | 网络、学术加速与对外服务 | network_turbo、ghproxy/hf-mirror、6006/6008、SSH 隧道、多服务路由、带宽、微信 |
| [ch10](chapters/ch10-api-automation.md) | API 与自动化 | 鉴权、余额、容器实例 Pro API、规格/镜像 UUID、弹性部署 API |
| [ch11](chapters/ch11-heterogeneous-software.md) | 异构硬件与专用软件 | 昇腾 NPU、MindIE、摩尔线程、Gromacs、KataGo、R、OpenCL、Vulkan |
| [ch12](chapters/ch12-troubleshooting.md) | 故障排查与常见问题 | 磁盘满、JupyterLab、GPU 调不到、显存不释放、卡住、OOM、Killed、SSH/VSCode、文件存储、SD 泄漏、宕机赔偿 |

## 主题索引

- **无卡模式** → ch01, ch07
- **升降配置** → ch01, ch02, ch07
- **系统盘 / 数据盘 / 文件存储 / 公共数据** → ch01, ch03
- **实例创建 / 重置系统 / 数据保留** → ch01
- **容器实例 Pro** → ch01, ch10
- **GPU 型号 / 显存 / 架构** → ch02
- **CPU / 内存配比** → ch02
- **性能瓶颈 / GPU 利用率** → ch02, ch12
- **NumPy MKL / TF32 精度** → ch02
- **数据上传下载 / SCP / 网盘 / FileZilla** → ch03
- **压缩解压** → ch03
- **SSH / 免密登录 / known_hosts** → ch04, ch12
- **VSCode / PyCharm / JupyterLab** → ch04
- **SSH 隧道 / 自定义服务 6006/6008** → ch04, ch09
- **VNC 远程桌面** → ch04
- **Python 版本 / conda** → ch05
- **PyTorch / TensorFlow / CUDA / cuDNN** → ch02, ch05
- **Jupyter kernel / HF_HOME** → ch05
- **守护进程 / screen / tmux** → ch06
- **日志重定向 / 自动关机** → ch06
- **TensorBoard / Visdom / MPI** → ch06
- **多机多卡 / DDP** → ch02, ch06
- **微信消息通知** → ch06, ch09
- **计费 / 退款 / 省钱** → ch07
- **镜像保存 / 共享** → ch08
- **迁移实例 / 克隆 / 跨地区** → ch08
- **备份 / 硬件故障赔偿** → ch08, ch12
- **学术加速 / GitHub / HuggingFace** → ch09
- **API / Token / 弹性部署** → ch10
- **昇腾 / NPU / MindIE / 摩尔线程** → ch11
- **Gromacs / KataGo / R / OpenCL / Vulkan** → ch11
- **磁盘满 / JupyterLab 打不开 / OOM / Killed** → ch12
- **SSH/VSCode 连接失败** → ch12
- **文件存储报满 / inode** → ch03, ch12

## 支撑文件

- [cheatsheet.md](cheatsheet.md) — 决策规则、决策树、阈值、命令速查
- [patterns.md](patterns.md) — 可复用操作套路（守护、传输、迁移、API 等）
- [glossary.md](glossary.md) — 术语定义与所在章节

## 范围与限制

- 内容来自官方文档快照；GPU 型号、价格、镜像版本、API 字段可能更新，执行前以官网现价和网页显示为准。
- 文档中的截图未读取，涉及界面位置的步骤请以当前控制台为准。
- 不含官方文档之外的第三方工具用法；未覆盖的问题建议查 https://www.autodl.com/docs/ 或联系客服。
