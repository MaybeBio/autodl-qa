# 第11章 异构硬件与专用软件

## 本章解决什么问题
在华为昇腾 NPU、摩尔线程 GPU 上跑 PyTorch；用 MindIE 部署推理；用 Gromacs、KataGo、R、OpenCL、Vulkan。

## 核心思路
异构卡的共同套路：**选官方适配镜像 → 换设备导入和后端 API → 用厂商监控命令验证**。NVIDIA 代码的 `cuda()` 分别换成 `npu()`（昇腾）或 `musa()`（摩尔线程），并额外 import 对应后端包。

## Q&A

### Q1 华为昇腾 NPU 怎么跑 PyTorch？
**A**：选平台已做好的 PyTorch 昇腾镜像；基于 NVIDIA 的代码只需两步改造：

```python
# 原 NVIDIA 代码
import torch
x = torch.randn(10000, 10000).cuda()

# 昇腾 910B
import torch
import torch_npu          # 第一步：import torch 后立即 import torch_npu
x = torch.randn(10000, 10000).npu()   # 第二步：cuda() -> npu()
```

设备判断也从 `torch.cuda.is_available()` 改为 `torch.npu.is_available()`，`device='npu'`。
**重要**：昇腾 910B2 + 鲲鹏 920 是 **ARM 系统**，以前在 x86 上构建的镜像不能直接用。

### Q2 怎么监控昇腾 NPU？
**A**：

```bash
npu-smi info           # AICore(%) 即 NPU 使用率；HBM-Usage 显存
npu-smi info watch     # 实时监控
```

**索引坑**：容器里 `npu-smi info` 显示的 NPU INDEX 和宿主机对应，不一定是 0、1；但**代码中使用 NPU 时按 0,1,...,N-1 自增**，不要看 `npu-smi` 里的 INDEX。

### Q3 华为 MindIE 怎么用？
**A**：选择 PyTorch MindIE 镜像，然后：

1. 准备模型。
2. 编辑 `/usr/local/Ascend/mindie/latest/mindie-service/conf/config.json`，主要是模型路径和 Device Index；**把 `httpsEnabled` 设为 `false`**（一般不用证书）。
3. 加载环境变量：

   ```bash
   source /usr/local/Ascend/ascend-toolkit/set_env.sh
   source /usr/local/Ascend/nnal/atb/set_env.sh
   source /usr/local/Ascend/atb-models/set_env.sh
   source /usr/local/Ascend/mindie/set_env.sh
   source /usr/local/Ascend/mindie/latest/mindie-service/set_env.sh
   ```

4. 启动：

   ```bash
   cd /usr/local/Ascend/mindie/latest/mindie-service/bin
   ./mindieservice_daemon
   ```

### Q4 摩尔线程 GPU 怎么跑 PyTorch？
**A**：选平台 PyTorch 摩尔线程镜像，代码改造类似昇腾：

```python
import torch
import torch_musa         # musa 即摩尔的 "cuda"
x = torch.randn(10000, 10000).musa()
```

设备判断用 `torch.musa.is_available()`，`device='musa'`。监控：

```bash
mthreads-gmi
```

### Q5 Gromacs 怎么用？
**A**：创建实例时选 **Gromacs 镜像**，预置版本已用 CUDA 编译，默认 GPU 加速。官方测试流程：

```bash
mkdir test && cd test
wget https://confluence.csuc.cat/download/attachments/29362353/2n6m.pdb

# 生成输入文件（单独执行，否则会卡住；提示选 14: GROMOS96 54a7 和 1: SPC）
gmx pdb2gmx -f 2n6m.pdb -o esculentin.gro -p esculentin.top -ignh

gmx editconf -f esculentin.gro -o esculenbox.gro -box 5 5 5
gmx solvate -cp esculenbox.gro -o solvated.gro -p esculentin.top

cat > options.mdp << EOF
integrator        = md
nsteps            = 50000000
nstxout           = 50000
coulombtype       = PME
fourierspacing    = 0.15
tcoupl            = v-rescale
tau-t             = 0.2 0.2
ref-t             = 298.15 298.15
tc-grps           = Protein Non-protein
pcoupl            = berendsen
compressibility   = 4.5e-5
tau-p             = 0.2
ref-p             = 1.0
EOF

gmx grompp -f options.mdp -c solvated.gro -p esculentin.top -o esculentin.tpr -maxwarn 100
gmx mdrun -s esculentin.tpr
```

自行编译 Gromacs 2022 时**不要用 CUDA 11.3**（官方已知问题）。

### Q6 KataGo 怎么部署？
**A**：建议 3090 x1、CUDA 11.3；也可直接用 CodeWithGPU 社区的 KataGo 镜像。

```bash
wget https://ikatago-resources.oss-cn-beijing.aliyuncs.com/all/install.sh
bash install.sh
cd work
./run.sh <username> <password>     # 例：./run.sh autodl 123456
```

本地用 ikatago-client 连接；支持 Sabaki、Lizzie 等界面。Sabaki 的引擎参数：

```text
--platform all --username USER_NAME --password USER_PASSWORD
```

初始命令可设 `time_settings 0 10 1`（10 秒一步）。

### Q7 R / RStudio 怎么装？
**A**：官方文档只安装 R 语言（RStudio Server 有 Web bug，未安装）：

```bash
apt-get update
apt-get install -y r-base libgbm1 lib32gcc-s1 lib32stdc++6 libc6-i386 \
  libclang-10-dev libclang-common-10-dev libclang-dev libclang1-10 \
  libgc1c2 libllvm10 libobjc-9-dev libobjc4 libxcb-xkb1 libxkbcommon-x11-0

# 缺依赖时
apt -y --fix-broken install
```

验证：终端输入 `R`，执行 `1 + 1` 得到 `[1] 2`。

### Q8 OpenCL 不能用怎么办？
**A**：检查 NVIDIA OpenCL 动态库并写入 ICD：

```bash
ldconfig -p | grep nvidia-opencl       # 有输出才正常；没有联系客服
mkdir -p /etc/OpenCL/vendors
echo "libnvidia-opencl.so.1" > /etc/OpenCL/vendors/nvidia.icd
```

再测试 OpenCL 程序；仍不行联系客服。

### Q9 Vulkan 找不到 GPU 怎么办？
**A**：

```bash
mkdir -p /etc/vulkan/icd.d
cat >> /etc/vulkan/icd.d/my_nvidia_icd.json <<'EOF'
{
    "file_format_version" : "1.0.0",
    "ICD": {
        "library_path": "/lib/x86_64-linux-gnu/libEGL_nvidia.so.0",
        "api_version" : "1.3.277"
    }
}
EOF

apt update && apt install -y vulkan-tools libvulkan1 libsm6 libegl1
export VK_ICD_FILENAMES=/etc/vulkan/icd.d/my_nvidia_icd.json
vulkaninfo --summary
```

**关键**：`library_path` 必须是 `libEGL_nvidia`，不能是 `libGLX_nvidia`（服务器无桌面，headless 需要前者）。`vulkaninfo` 输出中 `deviceType = PHYSICAL_DEVICE_TYPE_DISCRETE_GPU` 且 `deviceName` 是正确 GPU 型号，说明识别成功。

## 实战示例：把 NVIDIA ResNet 训练脚本迁到昇腾 910B

```python
# dp_res18_ascend.py 与 NVIDIA 版的 diff
+ import torch_npu
- device = 'cuda' if torch.cuda.is_available() else 'cpu'
+ device = 'npu' if torch.npu.is_available() else 'cpu'
+ print("Detect device:", device)
```

其余代码不变；运行：

```bash
python dp_res18_ascend.py
npu-smi info watch
```

## 参考表：后端 API 对照

| 厂商 | 导入包 | 设备 API | 设备判断 | 监控命令 |
|---|---|---|---|---|
| NVIDIA | — | `cuda()` | `torch.cuda.is_available()` | `nvidia-smi` |
| 华为昇腾 | `torch_npu` | `npu()` | `torch.npu.is_available()` | `npu-smi info` |
| 摩尔线程 | `torch_musa` | `musa()` | `torch.musa.is_available()` | `mthreads-gmi` |

## 反模式（不要这样做）
- **在昇腾 ARM 机器用 x86 镜像**：架构不兼容。
- **看 `npu-smi` 的 INDEX 在代码里指定 NPU**：代码里按 0..N-1 编号。
- **MindIE 忘记关 `httpsEnabled`**：没有证书时服务起不来。
- **Vulkan 用 `libGLX_nvidia`**：headless 环境识别不到 GPU。
- **自行编译 Gromacs 2022 用 CUDA 11.3**：官方已知无法编译。
- **以为 RStudio Server 可用**：官方仅装 R，RStudio Server 有 Web bug。

## 本章要点
1. 昇腾：`import torch_npu`，`cuda()`→`npu()`，ARM 系统注意镜像架构。
2. 昇腾监控 `npu-smi info`/`watch`；代码索引按 0..N-1。
3. MindIE：改 config.json（模型路径、Device Index、`httpsEnabled=false`），source 环境后启动 daemon。
4. 摩尔线程：`import torch_musa`，`cuda()`→`musa()`，`mthreads-gmi`。
5. Gromacs 用预置镜像，已 CUDA 编译；2022 不要配 CUDA 11.3。
6. KataGo 用 ikatago-server + 客户端。
7. OpenCL 写 ICD；Vulkan 写 ICD 且必须用 `libEGL_nvidia`。

## 关联章节
- **第2章**：GPU 架构与 CUDA 版本。
- **第5章**：镜像选择与环境安装。
- **第12章**：不能调用 GPU 的排查。
