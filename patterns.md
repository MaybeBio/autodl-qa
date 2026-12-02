# 操作模式与技巧

每个模式按 When to use / How / Trade-offs 组织。

## 长任务守护

- **When to use**：训练或推理要跑几分钟以上，并且通过 SSH、VSCode、PyCharm 执行。
- **How**：`screen -S name` 新建会话，运行 `python train.py > train.log 2>&1`，按 `Ctrl+A` 再按 `D` 离开，用 `screen -r name` 恢复；也可以直接用 JupyterLab 终端。
- **Trade-offs**：screen 本身不保存输出，必须重定向日志，否则断网会丢中间输出。

## 训练完自动关机

- **When to use**：不确定任务何时结束，希望跑完立即停止计费。
- **How**：`python train.py; /usr/bin/shutdown`（无论成败都关机）或 `python train.py && /usr/bin/shutdown`（成功才关）；Python 中调用 `os.system("/usr/bin/shutdown")`。
- **Trade-offs**：关机后 stdout 不可见，先确保日志已写入文件。

## 无卡模式省钱

- **When to use**：写代码、传数据、演示、整理文件等不用 GPU 的场景。
- **How**：关机后用无卡模式开机（0.5 核 / 2GB / 无 GPU，¥0.1/小时），完成后关机。
- **Trade-offs**：同一账号同时只能有一个无卡实例；会释放 GPU，之后正常开机可能遇到 GPU 被占用。

## 先 1 卡调试再升配

- **When to use**：新任务，不确定显存和多卡收益。
- **How**：1 卡调通 → 关机 → 升降配置到多卡 → 长跑。
- **Trade-offs**：包年包月需先转按量才能升降配。

## 数据放置策略

- **When to use**：上传数据集、建环境、保存结果时。
- **How**：代码和小依赖放系统盘；训练数据和高 IO 数据放 `/root/autodl-tmp`；重要数据和共享放 `/root/autodl-fs`；HuggingFace 缓存用 `export HF_HOME=/root/autodl-tmp/cache/`；conda 环境用 `envs_dirs` 指到数据盘。
- **Trade-offs**：数据盘无冗余；文件存储可靠但 IO 一般。

## 大文件与小文件传输

- **When to use**：在本地和实例之间传数据。
- **How**：大文件走公网网盘；本地文件夹用 FileZilla 或 XShell；自动化用 `scp -rP`；大量小文件用 `tar cf - * | ssh ... "cd dest && tar xf -"` 或先压缩。
- **Trade-offs**：SCP 传小文件很慢；网盘需要授权，大文件要等 Hash 计算。

## 环境构建优先级

- **When to use**：需要特定框架、Python 或 CUDA 版本。
- **How**：优先匹配内置镜像；没有就选 CUDA 匹配的 Miniconda 镜像，再用 pip 装框架；最后才自装 CUDA 和 Python。
- **Trade-offs**：conda 装 PyTorch 可能得到 CPU 版；pip 去掉 `-f` 走国内源。

## conda 环境三步

- **When to use**：需要隔离依赖。
- **How**：`conda create -n env python=X` → `conda init bash && source /root/.bashrc` → `conda activate env`；JupyterLab 中用 `ipykernel` 和 `ipython kernel install --user --name=env` 注册 kernel。
- **Trade-offs**：忘记 `source ~/.bashrc` 会导致 activate 不生效。

## 端口对外暴露

- **When to use**：需要从本地或公网访问实例中的 Web 服务。
- **How**：单服务启动在 6006/6008，用「自定义服务」地址；任意端口用 SSH 隧道 `ssh -CNg -L 本地端口:127.0.0.1:实例端口 root@host -p port`；多服务用 `proxy_in_instance` 在 6006 按路径路由。
- **Trade-offs**：开放任意端口需要企业认证；单端口多服务需要路由配置。

## 学术资源加速

- **When to use**：GitHub clone 慢或失败、HuggingFace 下载慢。
- **How**：`source /etc/network_turbo`；Notebook 中用 subprocess 读取 proxy 环境变量；用完执行 `unset http_proxy && unset https_proxy`。
- **Trade-offs**：只加速 GitHub 和 HuggingFace，可能影响正常网络，不承诺稳定。

## 镜像复用环境

- **When to use**：配好一套环境，要在新实例或新主机复用。
- **How**：关机 → 保存镜像（只含系统盘）→ 新实例选「我的镜像」；跨地区首次创建较慢，可以设定时关机省钱。
- **Trade-offs**：数据盘不在镜像里，需要单独迁移；默认最多 20 个镜像，超出会计费。

## 迁移实例

- **When to use**：换主机、解决 GPU 不足、换地区。
- **How**：同地区克隆实例并勾选拷贝数据盘；跨地区保存镜像后用 SCP、tar 流或网盘搬数据；跨账号共享镜像并单独传数据盘。
- **Trade-offs**：跨地区走公网较慢；包月订单联系客服转移可避免转换损耗。

## API 自动化创建实例

- **When to use**：批量、定时或在 CI 中创建和销毁实例。
- **How**：用容器实例 Pro API（需实名或企业认证），POST 创建 → 轮询状态到 running → GET 详情拿 SSH 信息 → 用完关机并释放。
- **Trade-offs**：普通容器实例没有 API；Pro 创建仅支持按量；释放前必须先关机。

## 异构卡迁移

- **When to use**：把 NVIDIA 代码迁到昇腾或摩尔线程。
- **How**：选官方适配镜像 → `import torch_npu` 或 `import torch_musa` → `cuda()` 换成 `npu()` 或 `musa()` → 用 `torch.npu.is_available()` 或 `torch.musa.is_available()` 判断 → 用 `npu-smi` 或 `mthreads-gmi` 验证。
- **Trade-offs**：昇腾是 ARM 系统，x86 镜像不可用；代码中 NPU 索引按 0..N-1 编号。

## 显存释放

- **When to use**：程序已退出，但 `nvidia-smi` 仍显示显存占用。
- **How**：`ps -ef` 找到 PID 后 `kill -9`；批量处理用 `ps -ef | grep 关键字 | awk '{print $2}' | xargs kill -9`。
- **Trade-offs**：grep 会匹配到自身，出现 `No such process` 可忽略；先确认关键字不会误杀。

## OOM 边界探测

- **When to use**：不确定 batch size 能开多大。
- **How**：从 bs=1 逐步翻倍，捕获 `torch.cuda.OutOfMemoryError`，记录最大可跑值，再决定升卡、多卡或梯度累积。
- **Trade-offs**：动态显存框架下边界会波动，留出余量。

## 计时基准压测

- **When to use**：怀疑硬件或环境慢。
- **How**：`nvidia-smi -l 1` 看利用率；跑 8192×8192 matmul 100 次压测；5 核实例看 CPU 是否接近 500%。
- **Trade-offs**：只测 GPU 发现不了数据加载瓶颈，需要结合实例监控。

## 文件存储缓存清理

- **When to use**：文件存储空间异常占用或上传中断。
- **How**：控制台 → 文件存储 → 展开更多信息 → 清理上传缓存；或终端进入 `/root/autodl-fs`，用 `ls -alh` 找隐藏文件后删除。
- **Trade-offs**：清理不可恢复，先确认文件无用。

## 备份策略

- **When to use**：有重要数据或长期项目。
- **How**：本地盘数据定期 `cp` 或 `rsync` 到 `/root/autodl-fs`，或上传网盘和本地；系统盘环境保存镜像。
- **Trade-offs**：文件存储按日计费；网盘速度受会员等级限制。
