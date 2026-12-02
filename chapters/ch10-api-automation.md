# 第10章 API 与自动化

## 本章解决什么问题
用 API 自动创建/开关/释放实例、查余额、保存镜像、做弹性部署；知道需要什么认证、关键字段怎么填。

## 核心思路
所有 API 走 `https://api.autodl.com`，用「开发者 Token」鉴权。**容器实例（普通）没有 API**；自动化要用**容器实例 Pro API**（需实名/企业认证）或**弹性部署 API**（需企业认证）。创建 Pro 实例只能按量计费。

## Q&A

### Q1 API 怎么鉴权？
**A**：控制台 → 账号 → 设置 → 开发者 Token。请求头：

```
Authorization: <你的token>
```

服务端 HOST：`https://api.autodl.com`。Token 不要硬编码进公开仓库。

### Q2 怎么查账户余额？
**A**：

```bash
POST /api/v1/dev/wallet/balance
```

请求参数无。响应：

| 字段 | 含义 |
|---|---|
| `assets` | 当前余额，除以 1000 等于元 |
| `accumulate` | 累计消费，除以 1000 等于元 |
| `voucher_balance` | 代金券可用余额，除以 1000 等于元 |

```python
import requests
headers = {"Authorization": "你的token"}
resp = requests.post("https://api.autodl.com/api/v1/dev/wallet/balance", headers=headers)
print(resp.content.decode())
```

### Q3 容器实例 Pro API 有什么前提？
**A**：需**个人实名认证或企业认证**；创建实例默认按量计费，暂不支持选择其他计费方式；开机只支持有卡模式（`payload: "gpu"`），不支持 API 无卡开机。

### Q4 怎么用 API 创建 Pro 实例？
**A**：

```text
POST /api/v1/dev/instance/pro/create
```

关键 Body：

| 字段 | 必填 | 说明 |
|---|---|---|
| `data_center_list` | 否 | 地区列表，如 `["westDC3","beijingDC2"]` |
| `req_gpu_amount` | 是 | GPU 数量，1~4 |
| `expand_system_disk_by_gb` | 是 | 系统盘扩容 GB，0~500 |
| `gpu_spec_uuid` | 是 | 算力规格 ID，见附录 |
| `image_uuid` | 是 | 私有镜像 UUID 或公共镜像 UUID |
| `cuda_v_from` | 是 | 驱动支持的 CUDA 下限，113 表示 ≥11.3 |
| `instance_name` | 否 | 实例备注名 |
| `start_command` | 否 | 开机后执行命令，执行失败不影响开机 |
返回 `data` 为实例 ID，如 `pro-76419909953e`。

### Q5 Pro 实例的规格 ID 有哪些？
**A**：

| 网页 GPU 型号 | 规格名称 | API `gpu_spec_uuid` |
|---|---|---|
| H800-80G | 通用型 | `h800` |
| 4090-48G | 通用型 | `v-48g` |
| PRO6000-96G | 性能型 | `pro6000-p` |
| 4080(S)-32G | 性能型 | `v-32g-p` |
| 3090-48G | 通用型 | `v-48g-350w` |
| 5090-32G | 性能型 | `5090-p` |
| 4090D | 通用型 | `4090D` |

### Q6 Pro 实例生命周期有哪些接口？
**A**：

| 操作 | 方法 | 路径 |
|---|---|---|
| 创建 | POST | `/api/v1/dev/instance/pro/create` |
| 详情 | GET | `/api/v1/dev/instance/pro/snapshot` |
| 状态 | GET | `/api/v1/dev/instance/pro/status` |
| 列表 | POST | `/api/v1/dev/instance/pro/list` |
| 开机 | POST | `/api/v1/dev/instance/pro/power_on` |
| 关机 | POST | `/api/v1/dev/instance/pro/power_off` |
| 释放 | POST | `/api/v1/dev/instance/pro/release` |
| 保存镜像 | POST | `/api/v1/dev/instance/pro/image/save` |
| 私有镜像列表 | POST | `/api/v1/dev/instance/pro/image/private/list` |

注意：**释放前先关机**，否则可能无法释放。

### Q7 公共基础镜像 UUID 有哪些？
**A**（节选）：

| 镜像 UUID | 框架 |
|---|---|
| `base-image-12be412037` | PyTorch cuda11.1 py38 torch1.9.0 |
| `base-image-u9r24vthlk` | PyTorch cuda11.3 py38 torch1.10.0 |
| `base-image-l374uiucui` | PyTorch cuda11.3 py38 torch1.11.0 |
| `base-image-l2t43iu6uk` | PyTorch cuda11.8 py38 torch2.0.0（也用于 TensorRT） |
| `base-image-0gxqmciyth` | TensorFlow cuda11.2 py38 tf2.5.0 |
| `base-image-uxeklgirir` | TensorFlow cuda11.2 py38 tf2.9.0 |
| `base-image-4bpg0tt88l` | TensorFlow cuda11.4 py38 tf1.15.5 |
| `base-image-mbr2n4urrc` | Miniconda cuda11.6 py38 |
| `base-image-qkkhitpik5` | Miniconda cuda10.2 py38 |
| `base-image-h041hn36yt` | Miniconda cuda11.1 py38 |
| `base-image-7bn8iqhkb5` | Miniconda cudagl11.3 py38 |
| `base-image-k0vep6kyq8` | Miniconda cuda9.0 py36 |
| `base-image-l2843iu23k` | TensorRT cuda11.8 py38 trt8.5.1 |

更多新镜像以官方文档/客服为准。

### Q8 弹性部署 API（ESD）怎么用？
**A**：需**企业认证**。核心概念：

- 部署类型：`ReplicaSet`（固定副本）、`Job`（任务型，可设并发）、`Container`（单容器）。
- 容器模板 `container_template` 指定地区、GPU 型号、卡数、CUDA 范围、CPU/内存范围、价格范围、镜像、启动命令。

主要接口：

| 操作 | 方法 | 路径 |
|---|---|---|
| 获取私有镜像 | POST | `/api/v1/dev/image/private/list` |
| 创建部署 | POST | `/api/v1/dev/deployment` |
| 部署列表 | POST | `/api/v1/dev/deployment/list` |
| 容器事件 | POST | `/api/v1/dev/deployment/container/event/list` |
| 容器列表 | POST | `/api/v1/dev/deployment/container/list` |
| 停止某容器 | PUT | `/api/v1/dev/deployment/container/stop` |
| 设置副本数 | PUT | `/api/v1/dev/deployment/replica_num` |
| 停止部署 | PUT | `/api/v1/dev/deployment/operate` |
| 删除部署 | DELETE | `/api/v1/dev/deployment` |
| 设置调度黑名单 | POST | `/api/v1/dev/deployment/blacklist` |
| 获取生效黑名单 | GET | `/api/v1/dev/deployment/blacklist` |
| 获取地区 GPU 库存 | POST | `/api/v1/dev/machine/region/gpu_stock` |
| 已购时长包 | GET | `/api/v1/dev/deployment/ddp/overview` |

### Q9 ESD 创建部署的关键字段怎么填？
**A**：

```json
{
  "name": "api自动创建",
  "deployment_type": "ReplicaSet",
  "replica_num": 2,
  "reuse_container": true,
  "container_template": {
    "dc_list": ["westDC2", "westDC3"],
    "gpu_name_set": ["RTX 4090"],
    "gpu_num": 1,
    "cuda_v_from": 113,
    "cuda_v_to": 128,
    "cpu_num_from": 1,
    "cpu_num_to": 100,
    "memory_size_from": 1,
    "memory_size_to": 256,
    "price_from": 100,
    "price_to": 9000,
    "image_uuid": "image-db8346e037",
    "cmd": "sleep 100"
  }
}
```

- `price_from/to` 单位为「元 ×1000」，0.1 元填 100。
- `cuda_v_from/to` 用整数表示版本，如 113 = 11.3。
- Job 类型需 `replica_num` + `parallelism_num`。
- `reuse_container: true` 可复用已停止容器，显著加快创建。
- `cmd_before_shutdown` 在停止容器前执行，超时 5 秒。

## 实战示例：Python 创建 Pro 实例并轮询到 running

```python
import time, requests

TOKEN = "你的token"
HEADERS = {"Authorization": TOKEN, "Content-Type": "application/json"}
BASE = "https://api.autodl.com"

body = {
    "data_center_list": ["westDC3", "beijingDC2"],
    "req_gpu_amount": 1,
    "expand_system_disk_by_gb": 0,
    "gpu_spec_uuid": "pro6000-p",
    "image_uuid": "base-image-l2t43iu6uk",
    "cuda_v_from": 113,
    "instance_name": "api-demo",
    "start_command": "sleep 1",
}
r = requests.post(f"{BASE}/api/v1/dev/instance/pro/create", json=body, headers=HEADERS)
print(r.json())
instance_uuid = r.json()["data"]

while True:
    r = requests.get(
        f"{BASE}/api/v1/dev/instance/pro/status",
        json={"instance_uuid": instance_uuid},
        headers=HEADERS,
    )
    status = r.json().get("data")
    print("status:", status)
    if status == "running":
        break
    time.sleep(10)

# 获取 SSH 信息
r = requests.get(
    f"{BASE}/api/v1/dev/instance/pro/snapshot",
    json={"instance_uuid": instance_uuid},
    headers=HEADERS,
)
info = r.json()["data"]
print(info["ssh_command"], info["root_password"])
```

## 参考表：认证与产品能力

| 产品 | API | 认证要求 | 计费方式 |
|---|---|---|---|
| 容器实例 | 无 | — | 按量/包月 |
| 容器实例 Pro | 有 | 个人实名或企业认证 | 创建仅按量 |
| 弹性部署 | 有 | 企业认证 | 默认按量/时长包 |

## 反模式（不要这样做）
- **把 Token 写进公开 GitHub 仓库**：会被盗用。
- **释放前不关机**：Pro 实例可能无法释放。
- **创建后立刻假设 running**：要轮询状态接口。
- **用普通容器实例找 API**：普通实例没有 API，自动化要用 Pro/ESD。
- **忽略 `price_from/to` 单位**：是元 ×1000。
- **ESD 里 `cuda_v` 与 `cuda_v_from/to` 混用**：新接口用 `cuda_v_from`/`cuda_v_to`。

## 本章要点
1. API HOST `https://api.autodl.com`，Token 从控制台开发者设置获取。
2. 普通容器实例无 API；Pro API 需实名/企业认证，创建仅按量。
3. Pro 创建关键字段：GPU 数量、系统盘扩容、规格 UUID、镜像 UUID、CUDA 下限。
4. Pro 生命周期：创建→状态→详情→开关机→保存镜像→释放（先关机）。
5. ESD 需企业认证，支持 ReplicaSet/Job/Container 三种部署。
6. 价格字段单位是元 ×1000；CUDA 版本用整数编码。
7. 自动化流程要轮询状态，不要假设同步完成。

## 关联章节
- **第1章**：容器实例 vs Pro。
- **第5章**：镜像版本与 UUID 对应关系。
- **第7章**：Pro 系统盘计费、弹性部署计费。
- **第8章**：保存镜像与释放。
