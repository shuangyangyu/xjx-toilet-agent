# XJX Toilet Agent

[![Docker](https://img.shields.io/badge/Docker-Ready-blue?logo=docker)](https://www.docker.com/)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-MQTT-41BDF5?logo=homeassistant)](https://www.home-assistant.io/)
[![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?logo=python)](https://www.python.org/)

独立 Docker 服务：通过本地 miIO 协议双速轮询小鲸洗智能马桶，经 MQTT Discovery 自动接入 Home Assistant。

> **仓库迁移说明**：旧 HA 集成 `xjx_toilet` 已停止维护。  
> 原地址：https://github.com/shuangyangyu/xiaomi_miio_toilet  
> **新地址**：https://github.com/shuangyangyu/xjx-toilet-agent

## 功能特点

- **双速轮询策略**：着坐状态 5 秒快速响应，其他状态 30 秒全量更新
- **故障隔离**：独立容器运行，不影响 HA 主进程
- **MQTT Discovery**：自动注册实体，即插即用
- **网络质量监控**：实时监测 miIO 通信延迟和成功率
- **全功能控制**：冲水、清洗、烘干、夜灯等完整功能支持

## 与旧版集成对比

| 特性 | HA 集成 `xjx_toilet` | XJX Toilet Agent |
|------|---------------------|------------------|
| 着坐延迟 | ~30s（整轮轮询） | **5s**（仅查询 seating） |
| 其它状态 | 同一间隔 | **30s** 全量/轮询读取 |
| 故障隔离 | 在 HA 进程内 | 独立容器可单独重启 |
| 控制方式 | Config Entry | MQTT switch / number / button |

> **注意**：马桶使用问答式 miIO 协议，无法主动推送状态。Agent 仅优化轮询策略以提升响应速度。

## 系统架构

```
┌─────────────────┐      miIO UDP      ┌─────────────────────┐
│  小鲸洗马桶      │ ◄───────────────► │  xjx-toilet-agent   │
│  192.168.1.34   │                    │  (Docker Container) │
└─────────────────┘                    └──────────┬──────────┘
                                                  │ MQTT
                                                  ▼
                                       ┌─────────────────────┐
                                       │   Home Assistant    │
                                       │   192.168.1.249     │
                                       │   (MQTT Discovery)  │
                                       └─────────────────────┘
```

建议使用 `network_mode: host` 部署，确保与马桶在同一网段。  
上线后建议**禁用/删除**原 `xjx_toilet` 集成，避免双轮询冲突。

## 快速开始

### Docker 部署（推荐）

```bash
# 克隆仓库
git clone https://github.com/shuangyangyu/xjx-toilet-agent.git
cd xjx-toilet-agent

# 配置环境变量
cp agent/.env.example agent/.env
# 编辑 agent/.env，填写 TOILET_TOKEN 和 MQTT_PASSWORD

# 启动服务
docker compose up -d --build

# 查看日志
docker compose logs -f
```

### 本地调试

```bash
cd agent
cp .env.example .env
# 编辑 .env，填写 TOILET_TOKEN

# 单次状态检测（不连接 MQTT）
PYTHONPATH=src python -m xjx_toilet_agent status
```

## 配置说明

完整配置项参见 [`agent/.env.example`](./agent/.env.example)。

### 核心配置

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `TOILET_HOST` | `192.168.1.34` | 马桶 IP 地址 |
| `TOILET_TOKEN` | （必填） | 32 位 HEX Token |
| `TOILET_MODEL` | `xjx.toilet.relax` | 设备型号 |
| `TOILET_NAME` | `小鲸洗马桶` | 设备显示名称 |

### 轮询配置

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `SEATING_INTERVAL_SEC` | `5` | 着坐状态轮询间隔（秒） |
| `FULL_INTERVAL_SEC` | `30` | 全量状态轮询间隔（秒） |
| `POLL_GAP_SEC` | `0.35` | 属性间轮询间隔（秒） |
| `MIIO_TIMEOUT` | `8` | miIO 请求超时（秒） |

### MQTT 配置

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `MQTT_HOST` | `192.168.1.249` | MQTT Broker 地址 |
| `MQTT_PORT` | `1883` | MQTT 端口 |
| `MQTT_USER` | `homeassistant` | MQTT 用户名 |
| `MQTT_PASSWORD` | （必填） | MQTT 密码 |
| `MQTT_PREFIX` | `xjx/toilet` | MQTT 主题前缀 |
| `MQTT_DISCOVERY_PREFIX` | `homeassistant` | HA Discovery 前缀 |

### 获取 Token

Token 可通过以下方式获取：
- 从原 HA `xjx_toilet` 集成配置中提取
- 使用米家 APP 扫码获取
- 使用 `python-miio` 工具提取

## Home Assistant 实体

MQTT Discovery 自动创建以下实体：

### Binary Sensor（二值传感器）

| 实体 | 说明 |
|------|------|
| 设备在线 | miIO 连接状态 |
| 着坐 | 是否有人坐在马桶上 |
| 臀洗进行中 | 臀洗功能运行状态 |
| 妇洗进行中 | 妇洗功能运行状态 |
| 烘干进行中 | 烘干功能运行状态 |

### Switch（开关）

| 实体 | 说明 |
|------|------|
| 座圈加热 | 座圈加热开关 |
| 夜灯 | 夜间照明灯 |
| 臀洗 | 臀部清洗功能 |
| 妇洗 | 女性清洗功能 |
| 烘干 | 暖风烘干功能 |
| 移动喷洗 | 喷头移动清洗 |
| 按摩 | 按摩模式 |

> **安全提示**：清洗类功能未着坐时无法启动（设备安全锁）。

### Number（数值调节）

| 实体 | 范围 | 说明 |
|------|------|------|
| 臀洗水温档 | 1-3 | 臀洗水温等级 |
| 臀洗水量档 | 1-3 | 臀洗水量等级 |
| 臀洗位置档 | 1-3 | 臀洗喷头位置 |
| 妇洗水温档 | 1-3 | 妇洗水温等级 |
| 妇洗水量档 | 1-3 | 妇洗水量等级 |
| 妇洗位置档 | 1-3 | 妇洗喷头位置 |
| 烘干温度档 | 1-3 | 烘干温度等级 |

### Button（按钮）

| 实体 | 说明 |
|------|------|
| 冲水 | 触发冲水 |
| 自洁 | 喷头自洁 |
| 防臭 | 启动除臭 |
| 泡沫盾 | 启动泡沫盾 |

### Sensor（传感器）

| 实体 | 单位 | 说明 |
|------|------|------|
| 座温档位 | - | 当前座圈温度档位 |
| 网络延迟 | ms | 最近一次 miIO RTT |
| 网络平均延迟 | ms | 近 60 次平均 RTT |
| 网络成功率 | % | 近 60 次轮询成功率 |
| 网络连续失败 | - | 连续失败次数 |
| 网络质量 | - | excellent/good/fair/poor/offline |

## MQTT 主题

| 主题 | 类型 | 说明 |
|------|------|------|
| `xjx/toilet/state` | 发布 | 设备状态 JSON |
| `xjx/toilet/status` | 发布 | 可用性状态 |
| `xjx/toilet/<entity>/set` | 订阅 | 控制命令 |

## 网络质量评级

### miIO 质量评级

基于近 60 次轮询统计：

| 等级 | 条件 |
|------|------|
| excellent | 成功率 ≥95% 且延迟 ≤600ms |
| good | 成功率 ≥95% 或延迟 ≤600ms |
| fair | 成功率 ≥80% 或延迟 ≤1500ms |
| poor | 成功率 ≥50% |
| offline | 连续失败 ≥5 次 |

## 项目结构

```
xjx-toilet-agent/
├── docker-compose.yml          # Docker Compose 配置
├── agent/
│   ├── Dockerfile              # 容器构建文件
│   ├── .env.example            # 环境变量模板
│   ├── requirements.txt        # Python 依赖
│   └── src/
│       └── xjx_toilet_agent/
│           ├── __init__.py
│           ├── __main__.py     # 入口点
│           ├── config.py       # 配置管理
│           ├── toilet.py       # miIO 客户端
│           ├── mqtt_bridge.py  # MQTT 桥接
│           └── service.py      # 服务主循环
└── README.md
```

## 技术栈

- **Python 3.12**：运行时环境
- **python-miio**：小米 miIO 协议库
- **paho-mqtt**：MQTT 客户端
- **pydantic-settings**：配置管理
- **Docker**：容器化部署

## 常见问题

### Token 获取失败

确保马桶已正确配置到米家 APP，且与运行 Agent 的设备在同一局域网内。

### MQTT 连接失败

检查 MQTT Broker 地址、端口、用户名和密码是否正确，确保 Mosquitto 服务正常运行。

### 着坐状态不更新

检查马桶网络连接，可通过 `docker compose logs` 查看 miIO 通信日志。

### 清洗功能无法启动

清洗功能需要着坐才能启动，这是设备的安全设计。

## 许可证

本项目采用 MIT 许可证开源。

## 致谢

- [python-miio](https://github.com/rytilahti/python-miio) - 小米 miIO 协议实现
- [Home Assistant](https://www.home-assistant.io/) - 智能家居平台
