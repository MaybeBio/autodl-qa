# 操作模式与技巧

## 长任务守护
**When to use**: 训练/推理需要跑几分钟以上，通过 SSH/VSCode/PyCharm 执行。
**How**: `screen -S name` 新建 → 运行 `python train.py > train.log 2>&1` → `Ctrl+A, D` 离开 → `screen -r name` 恢复。或用 JupyterLab 终端。
**Trade-offs**: screen 简单但不持久化日志；必须重定向日志，否则断网丢中间输出。

## 训练完自动关机
**When to use**: 不确定任务何时结束、希望跑完立即停止计费。
**How**: `python train.py; /usr/bin/shutdown`（无论成败都关）或 `&&`（成功才关）；Python 中 `os.system("/usr/bin/shutdown")`。
**Trade-offs**: 关机后 stdout 不可见，先确保日志落盘。

## 无卡模式省钱
**When to use**: 写代码、传数据、演示、整理文件等不用 GPU 的场景。
**How**: 关机 → 无卡模式开机（0.5 核/2GB/无 GPU，¥0.1/小时）→ 完成后关机。
**Trade-offs**: 同一账号同时只能一个无卡实例；会释放 GPU，之后正常开机可能遇到 GPU 被占用。

## 先 1 卡调试再升配
**When to use**: 新任务、不确定显存/多卡收益。
**How**: 1 卡调通 → 关机 → 升降配置到多卡 → 长跑。
**Trade-offs**: 包年包月需先转按量才能升降配。

## 数据放置策略
**When to use**: 每次上传数据集、建环境、保存结果。
**How**: 代码/小依赖 → 系统盘；训练数据/高 IO → `/root/autodl-tmp`；重要数据/共享 → `/root/autodl-fs`；HF 缓存 `export HF_HOME=/root/autodl-tmp/cache/`；conda 环境 `envs_dirs` 指到数据盘。
**Trade-offs**: 数据盘无冗余；文件存储可靠但 IO 一般。

## 大文件/小文件传输
**When to use**: 本地↔实例传数据。
**How**: 大文件 → 公网网盘；本地文件夹 → FileZilla/XShell；自动化 → SCP `-rP`；大量小文件 → `tar cf - * | ssh ... "cd dest && tar xf -"` 或先压缩。
**Trade-offs**: SCP 小文件极慢；网盘需授权、大文件算 Hash 要等。

## 环境构建优先级
**When to use**: 需要特定框架/Python/CUDA 版本。
**How**: 内置镜像匹配 → 直接用；否则选 CUDA 匹配的 Miniconda 镜像 + pip 装框架；最后才自装 CUDA/Python。
**Trade-offs**: conda 装 PyTorch 可能得到 CPU 版；pip 去掉 `-f` 走国内源。

## conda 环境三步
**When to use**: 需要隔离依赖。
**How**: `conda create -n env python=X` → `conda init bash && source /root/.bashrc` → `conda activate env`；JupyterLab 用 `ipykernel` + `ipython kernel install --user --name=env`。
**Trade-offs**: 忘记 `source ~/.bashrc` 会导致 activate 不生效。

## 端口对外暴露
**When to use**: 需要本地或公网访问实例中的 Web 服务。
**How**: 单服务 → 启动在 6006/6008，用「自定义服务」地址；任意端口 → SSH 隧道 `ssh -CNg -L 本地:127.0.0.1:实例 root@host -p port`；多服务 → `proxy_in_instance` 在 6006 按路径路由。
**Trade-offs**: 开放任意端口需企业认证；单端口多服务需要路由配置。

## 学术资源加速
**When to use**: GitHub clone 慢/失败、HuggingFace 下载慢。
**How**: `source /etc/network_turbo`；Notebook 中用 subprocess 读取 proxy 环境变量；用完 `unset http_proxy && unset https_proxy`。
**Trade-offs**: 只加速 GitHub/HuggingFace，可能影响正常网络，不承诺稳定。

## 镜像复用环境
**When to use**: 配好一套环境、要在新实例/新主机复用。
**How**: 关机 → 保存镜像（只含系统盘）→ 新实例选「我的镜像」；跨地区首次创建慢，可设定时关机省钱。
**Trade-offs**: 数据盘不在镜像里，需单独迁移；默认最多 20 个镜像，超出计费。

## 迁移实例
**When to use**: 换主机、解决 GPU 不足、换地区。
**How**: 同地区 → 克隆实例（勾选同时拷贝数据盘）；跨地区 → 保存镜像 + SCP/tar/网盘搬数据；跨账号 → 共享镜像 + 数据盘传输。
**Trade-offs**: 跨地区走公网慢；包月订单联系客服转移可避免转换损耗。

## API 自动化创建实例
**When to use**: 批量、定时、CI 中创建/销毁实例。
**How**: 用容器实例 Pro API（实名/企业认证），POST create → 轮询 status 到 running → GET snapshot 拿 SSH 信息 → 用完 power_off + release。
**Trade-offs**: 普通容器实例无 API；Pro 创建仅按量；释放前必须先关机。

## 异构卡迁移（昇腾/摩尔线程）
**When to use**: 从 NVIDIA 迁到国产卡。
**How**: 选官方适配镜像 → `import torch_npu`/`import torch_musa` → `cuda()` 换 `npu()`/`musa()` → `torch.npu/musa.is_available()` → 用 `npu-smi`/`mthreads-gmi` 验证。
**Trade-offs**: 昇腾是 ARM 系统，x86 镜像不可用；代码中 NPU 索引按 0..N-1。

## 显存释放
**When to use**: 程序已退出但 nvidia-smi 仍占显存。
**How**: `ps -ef` 找 PID → `kill -9`；批量 `ps -ef | grep 关键字 | awk '{print $2}' | xargs kill -9`。
**Trade-offs**: grep 会误匹配自身，出现 No such process 可忽略；先确认关键字不会误杀。

## OOM 边界探测
**When to use**: 不确定 batch size 能开多大。
**How**: 从 bs=1 逐步翻倍，捕获 `torch.cuda.OutOfMemoryError`，记录最大可跑值；再决定升卡/多卡/梯度累积。
**Trade-offs**: 动态显存框架下边界会波动，留余量。

## 计时基准压测
**When to use**: 怀疑硬件慢。
**How**: `nvidia-smi -l 1` 看利用率；跑 8192×8192 matmul 100 次压测；5 核实例看 CPU 是否接近 500%。
**Trade-offs**: 只测 GPU 不能发现数据加载瓶颈；需结合实例监控。

## 文件存储缓存清理
**When to use**: 文件存储空间异常占用、上传中断。
**How**: 控制台 → 文件存储 → 展开更多信息 → 清理上传缓存；或终端 `cd /root/autodl-fs`，`ls -alh` 找隐藏文件删除。
**Trade-offs**: 清理不可恢复；先确认文件无用。

## 备份策略
**When to use**: 有重要数据/长期项目。
**How**: 本地盘 → 定期 `cp`/`rsync` 到 `/root/autodl-fs` 或上传网盘/本地；系统盘环境 → 保存镜像。
**Trade-offs**: 文件存储按日计费；网盘受会员速度限制。
