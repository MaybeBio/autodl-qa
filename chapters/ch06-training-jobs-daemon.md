# 第6章 训练任务运行与守护进程

## 本章解决什么问题
长任务怎么不被 SSH 断线杀掉、日志怎么看、训练完怎么自动关机、TensorBoard/Visdom 怎么开、多机多卡能不能用、多个服务怎么暴露、怎么发微信通知。

## 核心思路
**长任务必须脱离 SSH 会话**：用 JupyterLab 终端、screen/tmux 或后台进程，并把日志重定向到文件。训练结束用 `shutdown` 自动关机停止计费；监控用 TensorBoard/Visdom；多卡优先单机，多机不支持。

## Q&A

### Q1 为什么必须开守护进程？
**A**：通过 SSH 或基于 SSH 的工具（XShell、VSCode、PyCharm）执行程序时，SSH 连接一断，程序可能被终止。调试可以用这些工具，**最终长时间运行一定要用守护进程**（screen/tmux、JupyterLab 终端）。

### Q2 screen 怎么用？
**A**：

```bash
apt-get update && apt-get install -y screen

screen                 # 新建会话，回车进入
# 在会话里运行程序
python train.py

# 离开会话：Ctrl+A，再按 D（detached，程序继续跑）
screen -ls             # 查看所有会话
screen -r <会话名/PID>  # 恢复会话
# 在会话中退出：Ctrl+D（有程序先 Ctrl+C 终止）
# 中文乱码：新建/恢复时加 -U，如 screen -U、screen -U -r xxx
# 或写入 ~/.screenrc：
echo "defencoding GBK" >> ~/.screenrc
echo "encoding UTF-8 GBK" >> ~/.screenrc
```

tmux 也可用：`apt-get install -y tmux`。

### Q3 JupyterLab 终端算守护进程吗？
**A**：算。只要 JupyterLab 不重启（几乎不会），终端就一直运行，本地断网、关机都不影响。关闭终端 tab 后可在左侧栏找回，打开时按回车即可。
**强烈建议**长任务重定向日志，防止断网后中间日志丢失：

```bash
python xxx.py > train.log 2>&1
tail -f train.log
```

### Q4 日志怎么保存和实时查看？
**A**：

```bash
# 标准输出+错误输出都写入 train.log
python train.py > train.log 2>&1

# 实时查看
tail -f train.log

# 后台运行（可选再配合 nohup）
python train.py > train.log 2>&1 &
```

JupyterLab 的 Notebook 断网后日志不更新时，用「日志控制台」查看。

### Q5 训练完怎么自动关机？
**A**：用 `shutdown`（建议完整路径 `/usr/bin/shutdown`）：

```bash
# 不管前一条成功与否都关机
python train.py; /usr/bin/shutdown

# 前一条成功才关机
python train.py && /usr/bin/shutdown
```

Python 内：

```python
import os
os.system("/usr/bin/shutdown")
```

**注意**：自动关机后标准输出中的日志不再可见，先确保日志已写入文件。

### Q6 多机多卡并行支持吗？
**A**：**不推荐/不再支持开通内网 IP 做多机多卡并行**。除 A100 等少数卡外，多数 GPU 没有 IB 网络和 NVLink，多机并行效率远低于单机多卡。

- 计算需求单机多卡能满足 → 同一实例租多卡，关机后用「升降配置」改 GPU 数量。
- 确实需要多机多卡 → 联系客服确认方案。

### Q7 TensorBoard 怎么用？
**A**：实例已内置 TensorBoard。把 event 文件保存到 `/root/tf-logs/`（或拷贝到该路径），开机后在 AutoPanel 里打开 TensorBoard。
换其他日志目录：

```bash
# 结束默认 TensorBoard
ps -ef | grep tensorboard | awk '{print $2}' | xargs kill -9

# 启动新的，端口 6007
tensorboard --port 6007 --logdir /path/to/your/tf-logs/direction
```

启动后在 AutoPanel 重新访问。

### Q8 Visdom 怎么用？
**A**：两种方式：

1. **SSH 隧道**：实例内启动 Visdom（默认 8097），本地执行：

   ```bash
   ssh -CNgv -L 8097:127.0.0.1:8097 root@region-1.autodl.com -p 37881
   ```

本地浏览器访问 `127.0.0.1:8097`。

2. **自定义服务**：把 Visdom 启动在 6006：

   ```bash
   pip install visdom          # 未安装时
   visdom -port 6006
   ```

客户端需改端口：

```python
vis = Visdom(server='http://localhost', port='6006', env='main')
```

然后从「自定义服务」入口访问。

### Q9 MPI 怎么装和验证？
**A**：**Ubuntu 20.04 可用，22.04 会 hang，选 20.04 镜像**。不要安装 openmpi（有问题），用 mpich：

```bash
apt update && apt-get install mpich
mpirun -n 2 ls                 # 简单验证

# 编译验证：test.c 见官方文档，然后
mpicc test.c
mpirun -n 1 /root/a.out        # a.out 不在 PATH，用绝对路径
```

### Q10 一个端口怎么暴露多个服务？
**A**：平台自定义服务只支持暴露一个端口。可在 6006 启一个轻量路由转发程序，按路径转发到多个内部服务：

```bash
wget https://autodl-public.ks3-cn-beijing.ksyuncs.com/tool/api-proxy/proxy_in_instance
chmod +x proxy_in_instance
```

同目录写 `config.yaml`：

```yaml
proxies:
  - host_and_port: http://127.0.0.1:2000
    route_path: /v1/*
  - host_and_port: http://127.0.0.1:3000
    route_path: /v2/*
```

启动 `./proxy_in_instance`，从 6006 访问，`/v1/*` 和 `/v2/*` 分别转发。

### Q11 怎么把训练进度发到微信？
**A**：绑定微信并获取开发者 Token（控制台 → 账号安全）。每日最多 50 条，每分钟最多 5 条。

```python
import requests
headers = {"Authorization": "获取到的Token"}
resp = requests.post(
    "https://www.autodl.com/api/v1/wechat/message/send",
    json={
        "title": "来自我的程序",          # 必填
        "name": "我的ImageNet实验",
        "content": "Epoch=100. Acc=90.2"
    },
    headers=headers
)
print(resp.content.decode())
```

## 实战示例：一条命令完成「守护 + 日志 + 完成后关机 + 微信通知」

```bash
# 在 JupyterLab 终端或 screen 会话中执行
screen -S train

python train.py > train.log 2>&1; \
  python - <<'PY'
import requests
requests.post(
    "https://www.autodl.com/api/v1/wechat/message/send",
    json={"title": "训练结束", "name": "exp1", "content": "见 train.log"},
    headers={"Authorization": "YOUR_TOKEN"},
)
PY
/usr/bin/shutdown
```

恢复会话看日志：`screen -r train` 或 `tail -f train.log`。

## 参考表：守护/监控方式

| 需求 | 方式 | 关键命令 |
|---|---|---|
| 防 SSH 断线 | screen/tmux | `screen -S name`；`Ctrl+A, D`；`screen -r name` |
| 简单长期运行 | JupyterLab 终端 | 关闭浏览器不影响 |
| 日志持久化 | 重定向 | `> train.log 2>&1`；`tail -f` |
| 训练完停机 | shutdown | `python train.py; /usr/bin/shutdown` |
| 指标可视化 | TensorBoard | event 放 `/root/tf-logs`；AutoPanel |
| 指标可视化 | Visdom | 8097 隧道或 6006 自定义服务 |
| 多服务单端口 | proxy_in_instance | `config.yaml` 路由 |
| 通知 | 微信消息 API | 50 条/日，5 条/分钟 |

## 反模式（不要这样做）
- **SSH 会话里直接跑长训练**：断线即终止；用 screen/tmux。
- **只重定向 stdout 不管 stderr**：报错丢失；用 `> log 2>&1`。
- **自动关机前没落盘日志**：关机后日志不可见。
- **尝试多机多卡**：平台不支持内网 IP，多数卡无 IB/NVLink。
- **Visdom 启动在 6006 但客户端仍连 8097**：客户端要同步改端口。
- **微信消息高频刷屏**：超过 5 条/分钟、50 条/日会被限制。

## 本章要点
1. 长任务必须脱离 SSH：screen/tmux 或 JupyterLab 终端。
2. screen 三步：新建 → `Ctrl+A, D` 离开 → `screen -r` 恢复。
3. 日志统一 `> train.log 2>&1`，配 `tail -f`。
4. 训练完用 `/usr/bin/shutdown` 自动关机，先保存日志。
5. 多机多卡不支持，优先单机多卡 + 升降配置。
6. TensorBoard 默认读 `/root/tf-logs`；Visdom 用隧道或 6006。
7. 多服务用 proxy_in_instance 在 6006 做路径路由。
8. 微信通知有频率限制。

## 关联章节
- **第4章**：SSH、VSCode、PyCharm、SSH 隧道。
- **第7章**：自动关机与省钱。
- **第9章**：端口映射、网络加速、多服务。
- **第12章**：程序卡住、显存未释放、Killed。
