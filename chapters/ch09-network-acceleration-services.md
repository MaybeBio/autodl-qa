# 第9章 网络、学术加速与对外服务

## 本章解决什么问题
GitHub/HuggingFace 下载慢、Git clone 失败、训练好的 Web 服务怎么让本地/公网访问、一个端口怎么跑多个服务、带宽和流量怎么算。

## 核心思路
AutoDL 实例**没有独立公网 IP**，对外服务只能走平台映射的 6006/6008 端口或 SSH 隧道。学术资源用平台内置加速（**只加速 GitHub/HuggingFace，用完要关**）；网络带宽同地区共享，不单独计费。

## Q&A

### Q1 学术资源加速怎么开？
**A**：平台内置加速代理，可加速：

- `github.com`、`githubusercontent.com`、`githubassets.com`、`huggingface.co`

终端：

```bash
source /etc/network_turbo
```

Notebook（Python）：

```python
import subprocess, os
result = subprocess.run(
    'bash -c "source /etc/network_turbo && env | grep proxy"',
    shell=True, capture_output=True, text=True
)
for line in result.stdout.splitlines():
    if '=' in line:
        var, value = line.split('=', 1)
        os.environ[var] = value
```

**用完建议关闭**：加速可能影响正常网络。

```bash
unset http_proxy && unset https_proxy
```

注意：加速不承诺稳定性，遭遇恶意攻击等可能随时停止。

### Q2 GitHub/HuggingFace 还有哪些镜像站？
**A**：公开服务：

- GitHub 加速：https://ghproxy.link/ （查看当前可用域名）
- HuggingFace 镜像站：https://hf-mirror.com/

Git clone 失败或极慢时，优先 `source /etc/network_turbo`。

### Q3 怎么让本地浏览器访问实例里的 Web 服务？
**A**：三种方式：

1. **自定义服务（最简单）**：把服务启动在实例的 **6006 或 6008** 端口；在控制台「自定义服务」复制公网地址（形如 `https://u39-....seetacloud.com:8443`），浏览器直接访问。
2. **SSH 隧道（任意端口）**：本地执行

   ```bash
   ssh -CNg -L 6006:127.0.0.1:6006 root@<host> -p <port>
   ```

然后访问 `http://127.0.0.1:6006`。

3. **开放端口**：需**企业认证**（控制台 → 账号 → 账号安全）；个人用户没有独立公网 IP，不能开放任意端口。

### Q4 6006/6008 支持什么协议？
**A**：两个端口都映射了公网地址，协议可选 **TCP 或 HTTP**，在「自定义服务」入口选择。一个实例固定只有这两个端口映射；需要更多服务见 Q5。

### Q5 一个端口怎么暴露多个服务？
**A**：用轻量路由转发程序 `proxy_in_instance` 在 6006 上按路径分发：

```bash
wget https://autodl-public.ks3-cn-beijing.ksyuncs.com/tool/api-proxy/proxy_in_instance
chmod +x proxy_in_instance
```

`config.yaml`：

```yaml
proxies:
  - host_and_port: http://127.0.0.1:2000
    route_path: /v1/*
  - host_and_port: http://127.0.0.1:3000
    route_path: /v2/*
```

`./proxy_in_instance` 启动后，从 6006 访问，`/v1/*` → 2000，`/v2/*` → 3000。也可以用 Nginx 做类似转发。

### Q6 SSH 隧道正向/反向怎么区分？
**A**：

- `-L`：**本地端口 → 实例端口**（访问实例服务）：

  ```bash
  ssh -CNg -L 6006:127.0.0.1:6006 root@host -p port
  ```

- `-R`：**实例端口 → 本地端口**（把本地服务暴露给实例）：

  ```bash
  ssh -CNg -R 6006:127.0.0.1:6006 root@host -p port
  ```

记忆：`-L` 左边是本地监听端口，`-R` 是远程监听端口。执行后无日志正常；Windows 私钥/配置权限报错时设为只读或 `chmod 600`。

### Q7 实例的带宽/流量怎么算？
**A**：AutoDL 同地区实例**共享带宽**，一个地区约 3~10Gbps，上下行相等；不对实例的网络带宽和流量单独计费。因此速度会受同地区其他实例负载影响。

### Q8 GitHub clone 失败/很慢怎么办？
**A**：先开学术加速：

```bash
source /etc/network_turbo
git clone ...
```

仍慢可换 ghproxy.link 的加速地址；大文件可先下载到本地再上传网盘。

### Q9 微信消息通知怎么发？
**A**：需要绑定微信并获取开发者 Token（控制台 → 账号安全）。每日 ≤50 条、每分钟 ≤5 条（成功发送才计数）。

```python
import requests
resp = requests.post(
    "https://www.autodl.com/api/v1/wechat/message/send",
    json={"title": "训练完成", "name": "exp1", "content": "Acc=90.2"},
    headers={"Authorization": "YOUR_TOKEN"},
)
print(resp.content.decode())
```

`title` 必填，`name`/`content` 选填。

### Q10 加速开了之后网速反而变慢？
**A**：学术加速只针对 GitHub/HuggingFace 等域名，且可能影响正常网络。不需要时执行 `unset http_proxy && unset https_proxy`。若本地开了 VPN 访问 JupyterLab 异常，改用直连/PAC 模式，不要全局模式。

## 实战示例：在实例跑一个 FastAPI 服务并对外访问

```bash
# 1. 启动服务，监听 6006
uvicorn main:app --host 0.0.0.0 --port 6006

# 2. 控制台 → 自定义服务 → 复制 6006 对应地址
# 3. 浏览器访问 https://<实例自定义服务地址>/docs
```

如果还要暴露一个 3000 端口的服务，用 `proxy_in_instance` 在 6006 上按 `/v2/*` 路由，避免占用第二个公网端口。

## 参考表：对外服务方式

| 方式 | 端口 | 是否需要认证 | 适用 |
|---|---|---|---|
| 自定义服务 | 6006/6008 | 否 | 单服务，最简单 |
| SSH 隧道 | 任意 | 否 | 个人临时访问、调试 |
| 开放端口 | 任意 | **企业认证** | 企业正式对外 |
| proxy_in_instance | 6006 | 否 | 单端口多服务路由 |
| 公网网盘 | — | 否 | 文件传输，不是服务 |

## 反模式（不要这样做）
- **以为实例有公网 IP 可随便开端口**：个人只有 6006/6008 映射。
- **加速一直开着**：可能影响正常网络，用完 unset。
- **把无鉴权的管理接口直接暴露公网**：至少加 token/密码。
- **在 6006 跑服务又用 6006 做 SSH 隧道**：端口冲突，换一个本地端口。
- **用全局 VPN 访问 JupyterLab**：容易打不开，改直连/PAC。
- **同一端口起两个服务**：第二个会绑定失败，用路径路由。

## 本章要点
1. 学术加速 `source /etc/network_turbo`，只加速 GitHub/HuggingFace，用完 unset。
2. GitHub/HF 公共镜像：ghproxy.link、hf-mirror.com。
3. 实例无独立公网 IP；对外服务用 6006/6008 自定义服务或 SSH 隧道。
4. 开放任意端口需企业认证。
5. SSH 隧道 `-L` 本地→实例，`-R` 实例→本地。
6. 单端口多服务用 proxy_in_instance 按路径路由。
7. 带宽同地区共享 3~10Gbps，不单独计费。
8. 微信通知 50 条/日、5 条/分钟。

## 关联章节
- **第4章**：SSH 隧道、自定义服务、VNC。
- **第6章**：TensorBoard、Visdom、多服务。
- **第12章**：JupyterLab 打不开、连接异常。
