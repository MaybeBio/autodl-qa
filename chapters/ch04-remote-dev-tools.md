# 第4章 远程连接与开发工具

## 本章解决什么问题
用 SSH、VSCode、PyCharm、JupyterLab、FileZilla、XShell 连接实例；把实例里的 Web 服务（TensorBoard/Visdom）映射到本地；远程桌面怎么开。

## 核心思路
AutoDL 实例没有独立公网 IP，远程访问有两条路：**SSH 系**（终端、VSCode、PyCharm、FileZilla、XShell）和 **Web 端口映射**（JupyterLab、AutoPanel、自定义服务 6006/6008、SSH 隧道）。长任务一律用 JupyterLab 终端或 screen/tmux，不依赖 SSH 会话存活。

## Q&A

### Q1 怎么 SSH 登录实例？
**A**：开机实例后复制 SSH 登录指令，例如：

```bash
ssh -p 10309 root@connect.nmb1.seetacloud.com
```

参数含义：用户名 `root`；主机 `connect.nmb1.seetacloud.com`；端口 `10309`。在本地终端执行后输入密码，**密码不显示任何字符**，粘贴/输入后回车即可。

- Windows：用自带 PowerShell/CMD；更好体验用 Cmder 或 XShell。
- Mac/Linux：用自带 Terminal。
- **长任务必须开 screen/tmux**（见第6章），SSH 断开会终止普通进程。

### Q2 怎么配置 SSH 免密登录？
**A**：控制台 → 容器实例 → 设置密钥登录，粘贴公钥；重启后或新建实例都可免密。

```bash
# Linux/Mac/Windows PowerShell 生成密钥
ssh-keygen -t rsa
# 生成位置：Linux/Mac /home/{user}/.ssh/；Windows C:\Users\{user}\.ssh\
# 把 id_rsa.pub（公钥）完整内容粘贴到 AutoDL 公钥表单；id_rsa 私钥不要泄露
```

### Q3 JupyterLab 怎么用？关闭浏览器程序会停吗？
**A**：控制台 → 容器实例 → 打开 JupyterLab。工作目录是 `/root`，可直接看到 `autodl-tmp`、`autodl-fs`、`autodl-pub`。上传按钮只能传单文件，文件夹用 SCP/FileZilla/网盘。

- 关闭终端/Notebook 选项卡后，程序默认**不会终止**，仍在运行；可在左侧栏找回终端。
- 关闭浏览器或退出登录，**不会**影响 JupyterLab 上运行的程序。
- 但断网后 Notebook 日志可能不更新，用「日志控制台」查看；长任务建议 `> train.log 2>&1` 重定向。

### Q4 VSCode 远程开发怎么配？
**A**：

1. 本地 VSCode 安装扩展 `Remote-SSH`。
2. `Remote-SSH: Connect to Host` → 添加 SSH 主机，粘贴实例 SSH 指令（如 `ssh -p 38909 root@region-1.autodl.com`）。**删除命令末尾空格**，否则可能登录失败。
3. 选择远程系统类型为 **Linux**。
4. 输入密码，连接成功后打开代码目录。

**常见坑**：同一地区两个实例 host 相同、端口不同，VSCode 写入的 config 别名可能相同，导致连错实例。解决：删除 `~/.ssh/config`（Windows 为 `C:\Users\USER\.ssh\config`）或编辑 Host 别名后重连。

### Q5 PyCharm 远程开发怎么配？
**A**：**只有专业版**支持远程开发。

1. `File → Settings → Python Interpreter → Add Interpreter → On SSH`。
2. 填 Host、Port、Username（root），输入密码。
3. 选择 `System Interpreter`，路径 `/root/miniconda3/bin/python`；若用 conda 虚拟环境，路径为 `/root/miniconda3/envs/{env_name}/bin/python`。
4. 同步目录建议设为数据盘子目录，如 `/root/autodl-tmp/project/`，**不要用默认 `/tmp`**。
5. 若运行找不到 Python 文件，手动同步代码。

配置好后可在 PyCharm 终端下拉选择远程服务器开终端。

### Q6 FileZilla / XShell 怎么传文件？
**A**：

- **FileZilla**（免费全平台）：`File → Site Manager`，协议选 **SFTP**，Host/Port/User 按 SSH 指令填写，root 用户，输入密码后可拖拽文件/文件夹。
- **XShell**（Windows）：XShell 命令格式特殊，要把 `ssh -p 44562 root@region-1.autodl.com` 改成 `ssh root@region-1.autodl.com 44562`（端口放末尾，不带 `-p`）。连接后可用内置 Xftp 拖拽传输。

### Q7 SSH 隧道怎么把实例端口映射到本地？
**A**：实例内启动服务（如监听 6006），本地终端执行：

```bash
ssh -CNg -L 6006:127.0.0.1:6006 root@123.125.240.150 -p 42151
```

含义：把实例内 `6006` 端口代理到本地 `6006`；`root@...` 和 `-p` 换成自己的 SSH 地址/端口。执行后**没有任何日志是正常的**，只要没要求重输密码或报错退出。然后本地浏览器访问 `http://127.0.0.1:6006`。

- 反向代理（本地端口 → 实例）：把 `-L` 改成 `-R`。
- Windows 报 `bad permissions`：把报错里的私钥/`config` 文件设为只读；Linux/Mac 用 `chmod 600`。
- Windows 图形工具：AutoDL-SSH-Tools（免安装 exe），输入端口号，多个端口用逗号分隔。

### Q8 自定义服务 6006/6008 怎么用？
**A**：实例没有独立公网 IP，但平台把每个实例的 **6006 和 6008 端口**映射到可公网访问的 `ip:port`，协议可选 TCP/HTTP。入口在「自定义服务」，复制地址形如 `https://u39-b3fb-39a640fd.nmb2.seetacloud.com:8443`。

- 把服务启动在 6006 或 6008 端口，即可通过该地址访问。
- **开放任意端口需要企业认证**（控制台 → 账号 → 账号安全）；个人用户用 SSH 隧道代理任意端口。
- TensorBoard 默认用 6006；Visdom 可启动在 6006（见第6章）。

### Q9 远程桌面（VNC）怎么开？
**A**：官方提示远程桌面配置繁琐、体验一般，非强需求不建议（例如把 `cv2.imshow` 改成 `cv2.imsave`）。
基本流程：

```bash
# 1. 安装依赖和 TurboVNC
apt update && apt install -y libglu1-mesa-dev mesa-utils xterm xauth x11-xkb-utils xfonts-base xkb-data libxtst6 libxv1
export TURBOVNC_VERSION=2.2.5 LIBJPEG_VERSION=2.0.90
wget https://autodl-public.ks3-cn-beijing.ksyuncs.com/tool/vnc/libjpeg-turbo-official_${LIBJPEG_VERSION}_amd64.deb
wget https://autodl-public.ks3-cn-beijing.ksyuncs.com/tool/vnc/turbovnc_${TURBOVNC_VERSION}_amd64.deb
dpkg -i libjpeg-turbo-official_${LIBJPEG_VERSION}_amd64.deb
dpkg -i turbovnc_${TURBOVNC_VERSION}_amd64.deb

# 2. 启动 VNC（6006 端口）
rm -rf /tmp/.X1*
USER=root /opt/TurboVNC/bin/vncserver :1 -desktop X -auth /root/.Xauthority \
  -geometry 1920x1080 -depth 24 -rfbwait 120000 -rfbauth /root/.vnc/passwd \
  -fp /usr/share/fonts/X11/misc/,/usr/share/fonts -rfbport 6006

# 3. 本地 SSH 隧道到 6006，VNC 客户端连 127.0.0.1:6006
# 4. 实例终端 export DISPLAY=:1 后再运行 GUI 程序
export DISPLAY=:1
```

### Q10 实例换镜像/重置后 SSH、VSCode 连不上怎么办？
**A**：系统盘重置或更换镜像后 SSH 指纹变化，本地 `known_hosts` 记录冲突。

```bash
rm ~/.ssh/known_hosts          # Linux/Mac
# Windows 删除 C:\Users\{用户名}\.ssh\known_hosts
```

若仍报 `Bad owner or permissions`，删除/修正 `~/.ssh/config` 或私钥权限（Windows 设为只读，Linux `chmod 600`）。

## 实战示例：VSCode 连实例并安全跑长任务
1. 复制 SSH 指令 `ssh -p 38909 root@region-1.autodl.com`，删除末尾空格。
2. VSCode `Remote-SSH` 添加主机，选 Linux，输密码。
3. 打开 `/root/autodl-tmp/project`，编辑代码。
4. 在 VSCode 终端先调试；确认后改用 screen：

   ```bash
   screen -S train
   python train.py > train.log 2>&1
   # Ctrl+A, 再按 D 离开
   ```

5. 需要看日志时 `screen -r train` 或 `tail -f train.log`。

## 参考表：连接方式怎么选

| 需求 | 推荐方式 | 关键点 |
|---|---|---|
| 临时命令/调试 | SSH 终端、JupyterLab Terminal | 长任务加 screen/tmux |
| 本地 IDE 开发 | VSCode Remote-SSH（推荐）、PyCharm 专业版 | VSCode 删除末尾空格；PyCharm 同步目录设数据盘 |
| 传文件夹 | FileZilla、XShell/Xftp、SCP | FileZilla 选 SFTP |
| 传大文件/跨地区 | 公网网盘 | AutoPanel |
| 本地看 Web 服务 | 自定义服务 6006/6008、SSH 隧道 | 任意端口需企业认证或隧道 |
| 图形界面 | VNC + SSH 隧道 | `DISPLAY=:1`，非强需求不推荐 |

## 反模式（不要这样做）
- **SSH 里直接跑几小时训练**：连接一断进程就终止，必须 screen/tmux。
- **用 PyCharm 社区版配远程解释器**：不支持，需专业版。
- **VSCode 粘贴 SSH 命令带末尾空格**：最常见登录失败原因。
- **同地区多实例用同一个 VSCode Host 别名**：会连错实例，改别名或删 config。
- **以为实例有公网 IP 可随意开端口**：个人用户只有 6006/6008 映射，其他端口用 SSH 隧道。
- **远程桌面当日常开发环境**：配置繁琐、体验一般，优先无 GUI 方案。

## 本章要点
1. SSH 指令格式 `ssh -p <port> root@<host>`，密码不回显。
2. 长任务必须 screen/tmux；JupyterLab 终端也可作为守护方式。
3. VSCode Remote-SSH 删除命令末尾空格；Host 冲突要改别名。
4. PyCharm 仅专业版支持远程解释器，解释器路径 `/root/miniconda3/bin/python`。
5. FileZilla 用 SFTP；XShell 端口放命令末尾。
6. SSH 隧道 `-L` 实例→本地，`-R` 本地→实例；执行后无日志正常。
7. 自定义服务固定映射 6006/6008；任意端口需企业认证。
8. 换镜像后连不上先删 `known_hosts`。

## 关联章节
- **第3章**：JupyterLab/SCP/FileZilla 传数据。
- **第5章**：远程解释器和 conda 环境路径。
- **第6章**：screen、TensorBoard、Visdom。
- **第9章**：网络加速与多服务暴露。
- **第12章**：VSCode/SSH 连接失败排查。
