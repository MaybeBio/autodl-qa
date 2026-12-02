# 第12章 故障排查与常见问题

## 本章解决什么问题
系统盘满、JupyterLab 打不开、GPU 调不到、显存不释放、程序卡住、OOM、被 Killed、SSH/VSCode 连不上、文件存储报满、SD 内存泄漏等。

## 核心思路
先定位再动手：**磁盘 → `du -sh`；GPU → `nvidia-smi`；CPU/内存 → `top`/实例监控；进程 → `ps -ef`；网络 → 分层排查（本地 VPN/校园网/known_hosts/config）**。不要不看日志就猜。

## Q&A

### Q1 系统盘空间不足怎么清理？
**A**：先看占用，再删可删项：

```bash
source ~/.bashrc                               # 查看系统盘/数据盘使用

# 可直接删除、不影响系统运行
du -sh /root/miniconda3/pkgs/ && rm -rf /root/miniconda3/pkgs/*      # conda 历史包
du -sh /root/.local/share/Trash && rm -rf /root/.local/share/Trash   # jupyterlab 回收站

# 按实际情况清理
du -sh /tmp/
du -sh /root/.cache
ls -alh                                        # 看文件大小（文件夹大小只是目录本身）
du -sh <目录>                                   # 递归统计文件夹
rm -rf <确认无用的目录>
```

不占系统盘的特殊目录：`/root/autodl-tmp`、`/root/autodl-nas`、`/root/autodl-pub`、`/root/autodl-fs`。
**数据盘清理**：`cd /root/autodl-tmp` 后重复上述步骤；常见元凶是 `/root/autodl-tmp/.Trash-0`。
**全部清理**：系统盘用「重置系统」；数据盘 `rm -rf /root/autodl-tmp/*`（隐藏文件 `.xxx` 不会删）。

### Q2 JupyterLab 打不开怎么办？
**A**：按三种原因排查：

1. **依赖被动升级/降级**：SSH 登录后执行 `jupyter-lab`，若报错则重装：

   ```bash
   pip uninstall jupyterlab
   pip install jupyterlab
   ```

`pip` 不存在先 `conda install pip`；`conda` 不存在可能删了 miniconda，最简单是「重置系统」。

2. **网络/VPN**：能看到图标但页面空白 → 关闭 VPN 测试；或把 VPN 设为直连/PAC 模式（不要全局模式）；浏览器 F12 → Network → 勾选 Disable cache 后刷新；换浏览器。
3. **校园网端口限制**：切换非校园网（如手机热点）。

### Q3 代码调不到 GPU 怎么办？
**A**：先 `nvidia-smi` 看显存和利用率：

1. **显存无占用** → 可能装了 CPU 版框架：

   ```python
   import torch
   print(torch.__version__)          # 带 cu 才是 CUDA 版
   ```

TensorFlow：`tf.sysconfig.get_build_info()["cuda_version"]`。

2. **显存占用、利用率波动** → 正常用 GPU，可优化利用率。
3. **显存占用、利用率一直 0**：
   - 安培卡（30 系、A40/A100/A5000 等）需要 CUDA 11.x 框架。
   - 代码未真正用 GPU（import 和建网络会分配显存）。用官方压测脚本验证：

     ```bash
     wget http://autodl-public.ks3-cn-beijing.ksyun.com/debug/dp_res18.py
     python dp_res18.py
     ```

4. 进一步测：

   ```python
   import torch
   torch.rand(1, device="cuda:0")
   ```

**常见报错**：

- `no kernel image is available execution on the device` → 需要更高 CUDA 版本的框架。
- `The NVIDIA driver on your system is too old` → 框架 CUDA 版本高于机器驱动，换更高版本机器。
- 使用 Torch 官方 conda 命令在国内易装成 CPU 版（有 bug）；推荐 pip 并去掉 `-f`。

### Q4 显存没有释放怎么办？
**A**：程序关了但 `nvidia-smi` 还有显存占用 → 有残留进程：

```bash
ps -ef                                                    # 找 PID/PPID/CMD
kill -9 <PID> [<PID> ...]
# 批量杀含关键字的进程（先确认不会误杀）
ps -ef | grep train | awk '{print $2}' | xargs kill -9
nvidia-smi                                                # 确认显存已释放
```

`No such process` 错误可忽略（grep 自身进程）。也可用 `nvidia-smi` 的 Processes 列表找 PID。

### Q5 程序卡住没有输出怎么办？
**A**：

1. `top` 和 `nvidia-smi` 看 CPU/GPU：CPU 100% 且 GPU 无占用 → 大概率卡在 GPU 调用（见 Q3）。
2. 在关键代码行加 print，定位卡在哪一行。
3. 根据代码行搜索/排查，**不要不看代码只猜**。

### Q6 爆显存（CUDA OOM）怎么办？
**A**：

1. 设 `batch size=1` 逐步增大，观察多大 bs 时 OOM，再决定升配多卡还是换更大显存的卡。
2. 第一次不 OOM、再次运行 OOM → 先 `nvidia-smi` 看是否有残留进程，有就杀掉（见 Q4）。
3. 没有残留但仍 OOM → 程序特性导致，计算过程中显存需求超过上限。

### Q7 程序显示 Killed 怎么办？
**A**：内存超配额被系统终止。在「实例监控」看内存曲线确认；解决：升配（内存随 GPU 数量线性增加）或换内存更大的主机。也可以用 `top` 看 `RES`，若内存持续增长说明代码有内存泄漏。

### Q8 主机的空闲 GPU 不足怎么办？
**A**：

1. 无卡模式开机，先把重要数据下载/备份。
2. 迁移实例（同地区克隆）。
3. 等该主机 GPU 释放。
4. 想彻底避免，可把按量转包年包月（包日/周），租期内 GPU 预留。

### Q9 SSH / VSCode / PyCharm 连不上怎么办？
**A**：

1. **先验证基础 SSH**：本地 PowerShell/Terminal 执行完整 SSH 指令。
   - `REMOTE HOST IDENTIFICATION HAS CHANGED` → 换镜像/重置后指纹变化，删 `known_hosts`：

     ```bash
     rm ~/.ssh/known_hosts          # Windows: C:\Users\{user}\.ssh\known_hosts
     ```

   - `Bad owner or permissions` → Windows 把 `config` 设只读或删除；私钥同理；Linux/Mac `chmod 600`。
2. **VSCode**：同地区多实例 host 相同端口不同，config 别名冲突 → 删除/编辑 `C:\Users\USER\.ssh\config`，改 Host 别名重连。
3. **VSCode 特定报错**：Extensions → Remote-SSH → Extension Settings → Config File 填报错中的 config 路径。
4. **PyCharm**：封装复杂、日志少，按报错信息排查。

### Q10 文件存储明明有空间却报「磁盘已满」？
**A**：**inode 上限 20 万**，小文件太多会报满。控制台 → 文件存储 → 展开更多信息 → 查看文件数量；建议压缩后存，小文件放数据盘。缓存/垃圾桶占用：清理上传缓存，或终端进 `/root/autodl-fs` `ls -alh` 找隐藏文件删除。

### Q11 文件存储没有挂载怎么办？
**A**：依次检查：

1. 该地区实例是否支持文件存储；
2. 文件存储界面该地区是否初始化；
3. 实例是否在初始化前开机 → 重开关机；
4. 控制台 → 账号 → 设置 → 文件存储的挂载状态；
5. 子账号是否有文件存储权限；
6. 仍不行联系客服。

### Q12 SD WebUI 作图内存持续增长怎么办？
**A**：使用 tcmalloc：

```bash
apt install libgoogle-perftools-dev
ldconfig -p | grep libtcmalloc.so.4         # 确认库存在
export LD_PRELOAD=libtcmalloc.so.4
python launch.py --port 6006                 # 以你的启动命令为准
```

### Q13 实例意外宕机/数据丢失怎么办？
**A**：先看实例状态：

- 状态「已关机-意外宕机」且无法开机 → 联系客服，按宕机时长赔偿（24 小时封顶）。
- 数据损坏丢失 → 平台赔偿该实例历史消费费用，但**本地盘不承诺可靠性**，重要数据要备份。
- 程序 OOM 导致的宕机、显存/内存未释放等**不在赔偿范围**。
- 已释放实例的数据**无法找回**。

### Q14 关闭浏览器或断网，Notebook 程序会停吗？
**A**：不会。但断网期间日志可能不更新，用「日志控制台」查看；长任务务必重定向日志到文件。

## 实战示例：5 分钟定位「训练变慢」

```bash
# 1. GPU 利用率
nvidia-smi -l 1
#    0% -> 查代码是否用 GPU / CUDA 版本
#    90%+ -> 换多卡或更强卡
#    波动且峰值低 -> 数据预处理瓶颈

# 2. CPU 利用率
#    控制台 -> 实例监控；5 核实例接近 500% 说明 CPU 瓶颈

# 3. 压测排除硬件
python - <<'PY'
import torch
m = k = n = 8192
a = torch.zeros(m, k, dtype=torch.float32).cuda("cuda:0")
b = torch.zeros(k, n, dtype=torch.float32).cuda("cuda:0")
for _ in range(100):
    y = torch.matmul(a, b)
torch.cuda.synchronize("cuda:0")
PY

# 4. 检查 DataLoader num_workers、保存频率、NumPy 是否 MKL 版
```

## 参考表：症状 → 首查命令

| 症状 | 首查 | 典型原因 |
|---|---|---|
| 磁盘满 | `du -sh`、`source ~/.bashrc` | conda pkgs、Trash、.cache、HF 缓存 |
| JupyterLab 打不开 | `jupyter-lab` | 依赖被改、VPN、校园网 |
| GPU 利用率 0 | `nvidia-smi` | CPU 版框架、CUDA 版本低、代码未用 GPU |
| 显存不释放 | `nvidia-smi`、`ps -ef` | 残留进程 |
| 程序卡住 | `top` + print | 卡在 GPU 调用或代码行 |
| OOM | batch size=1 试探 | 显存不足/残留进程 |
| Killed | 实例监控、`top` | 内存超配额/泄漏 |
| SSH 连不上 | 本地完整 ssh 指令 | known_hosts、权限、config 别名 |
| 文件存储报满 | 文件数量 | inode 20 万上限 |
| SD 内存涨 | `LD_PRELOAD=libtcmalloc.so.4` | 内存分配器泄漏 |

## 反模式（不要这样做）
- **磁盘满了直接 `rm -rf /`**：灾难性；只删确认无用的目录。
- **GPU 用不了先重装 CUDA**：先查框架是否 CPU 版、CUDA 版本是否够。
- **显存不释放直接重启实例**：先 `kill` 残留进程，重启会丢掉未保存状态。
- **OOM 就怪显卡**：先用 bs=1 找边界，排查残留进程。
- **SSH 连不上就重置系统**：先删 `known_hosts`/修权限。
- **文件存储报满就扩容**：先看是不是 inode 被小文件占满。
- **故障后自行重启再报障**：可能影响赔偿认定。

## 本章要点
1. 系统盘清理优先删 conda pkgs 和 JupyterLab 回收站。
2. JupyterLab 打不开：查依赖、VPN、校园网。
3. GPU 调不到：查是否 CPU 版框架、CUDA 版本是否 ≥11.x、代码是否真用 GPU。
4. 显存不释放：`ps -ef` 找 PID 后 `kill -9`。
5. OOM 用 bs=1 找边界；Killed 是内存超配额。
6. SSH 连不上先删 `known_hosts`、修权限、改 VSCode config 别名。
7. 文件存储报满可能是 inode 20 万上限。
8. 本地盘故障可索赔，程序 OOM/未释放资源不赔。

## 关联章节
- **第2章**：性能瓶颈分析与 TF32 精度。
- **第4章**：SSH/VSCode/PyCharm 配置。
- **第5章**：框架版本与 CUDA。
- **第8章**：硬件故障赔偿。
- **第9章**：网络与端口问题。
