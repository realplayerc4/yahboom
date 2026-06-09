# Yahboom 小车 Gmapping 激光雷达建图指南

## 概述

本文档提供完整的 Gmapping SLAM 建图操作步骤。

## 前置条件

- 小车已开机，IP: `10.42.0.1`
- 电脑已连接小车热点（WiFi: Yahboom 热点）
- SSH 登录凭据: 用户 `pi`，密码 `yahboom`

## 重要提示：ROS_DOMAIN_ID

**必须设置 `ROS_DOMAIN_ID=20` 才能与 ESP32 底板通信！**

每次进入 ROS2 Docker 后，都需要执行：
```bash
export ROS_DOMAIN_ID=20
```

---

## 操作步骤

### 步骤 1：检查 microROS Agent 状态

打开终端 1，连接小车并检查 Agent 状态：

```bash
ssh pi@10.42.0.1
# 密码: yahboom

# 检查 Docker 容器状态
docker ps
```

**期望输出：** 应看到 microROS Agent 容器正在运行（如 `nostalgic_agnesi` 或类似名称）。

如果 Agent 未运行，执行：
```bash
sh ~/start_agent_rpi5.sh
```

然后**按下 microROS 控制板的复位按键**，等待连接成功（日志显示 `session established`）。

---

### 步骤 2：进入 ROS2 Docker 并设置环境

打开终端（或继续使用终端 1），进入 ROS2 Docker：

```bash
# 进入 ROS2 开发容器
sh ~/ros2_humble.sh

# 重要：设置 ROS_DOMAIN_ID
export ROS_DOMAIN_ID=20

# 验证节点连接
ros2 node list
```

**期望输出：** 应看到 `/YB_Car_Node` 节点。

> **注意：** 如果看不到 `/YB_Car_Node`，说明 ESP32 未连接到 Agent，请按下底板复位键。

---

### 步骤 3：启动 bringup 底层程序

在 Docker 终端中执行：

```bash
# 设置环境变量
export ROS_DOMAIN_ID=20

# 启动小车底层数据处理程序
ros2 launch yahboomcar_bringup yahboomcar_bringup_launch.py
```

**期望输出：** 看到 TF 变换、话题发布等信息。

> **注意：** 此终端保持运行，不要关闭。

---

### 步骤 4：启动 Gmapping 建图节点

打开**新终端 2**：

```bash
ssh pi@10.42.0.1
sh ~/ros2_humble.sh

# 重要：设置 ROS_DOMAIN_ID
export ROS_DOMAIN_ID=20

# 启动 Gmapping 建图
ros2 launch yahboomcar_nav map_gmapping_launch.py
```

**期望输出：**
- `/slam_gmapping` 节点启动
- `/map` 和 `/map_metadata` 话题发布

---

### 步骤 5：启动键盘控制

打开**新终端 3**：

```bash
ssh pi@10.42.0.1
sh ~/ros2_humble.sh

# 重要：设置 ROS_DOMAIN_ID
export ROS_DOMAIN_ID=20

# 启动键盘控制
ros2 run yahboomcar_ctrl yahboom_keyboard
```

**期望输出：** 键盘控制程序启动，显示控制说明。

---

### 步骤 6：控制小车移动建图

使用键盘控制小车缓慢移动，遍历需要建图的区域：

| 按键 | 功能 |
|------|------|
| `i` | 前进 |
| `,` | 后退 |
| `j` | 左转 |
| `l` | 右转 |
| `k` | 停止 |
| `u/o/m/.` | 斜向移动 |
| `q/e` | 增加/减少速度 |
| `Ctrl+C` | 退出控制 |

**建图技巧：**
- 缓慢移动，避免快速转弯
- 重复走同一区域可提高地图精度
- 尽量让小车走遍所有区域
- 避免在光滑地面打滑

---

### 步骤 7：保存地图

建图完成后，打开新终端：

```bash
ssh pi@10.42.0.1
sh ~/ros2_humble.sh
export ROS_DOMAIN_ID=20
ros2 launch yahboomcar_nav save_map_launch.py
```

**地图保存位置：**
```
/root/yahboomcar_ws/src/yahboomcar_nav/maps/
├── yahboom_map.pgm  # 地图图像
└── yahboom_map.yaml # 地图配置
```

---

## 终端总览

| 终端 | 功能 | 关键命令 |
|------|------|----------|
| 终端 1 | bringup 底层程序 | `export ROS_DOMAIN_ID=20 && ros2 launch yahboomcar_bringup yahboomcar_bringup_launch.py` |
| 终端 2 | Gmapping 建图 | `export ROS_DOMAIN_ID=20 && ros2 launch yahboomcar_nav map_gmapping_launch.py` |
| 终端 3 | 键盘控制 | `export ROS_DOMAIN_ID=20 && ros2 run yahboomcar_ctrl yahboom_keyboard` |

---

## 常用调试命令

### 检查节点列表
```bash
export ROS_DOMAIN_ID=20
ros2 node list
```

**期望输出：**
```
/YB_Car_Node
/slam_gmapping
...
```

### 检查话题列表
```bash
export ROS_DOMAIN_ID=20
ros2 topic list
```

**关键话题：**
- `/scan` - 激光雷达数据
- `/odom` - 里程计
- `/imu` - IMU 数据
- `/map` - 地图数据
- `/cmd_vel` - 速度控制

### 检查激光雷达数据频率
```bash
export ROS_DOMAIN_ID=20
ros2 topic hz /scan
```

**期望输出：** 约 10-12 Hz

### 检查 microROS Agent 连接状态
```bash
docker logs <agent_container_name> 2>&1 | grep -E "session established|create_client"
```

---

## 故障排除

### 问题：看不到 /YB_Car_Node 节点

**原因：** ROS_DOMAIN_ID 未设置或 ESP32 未连接

**解决方案：**
1. 确保执行 `export ROS_DOMAIN_ID=20`
2. 检查 microROS Agent 是否运行：`docker ps`
3. 按下 ESP32 底板复位键重新连接
4. 等待 5 秒后再次检查节点列表

### 问题：小车不响应键盘控制

**原因：** 键盘控制节点未设置 ROS_DOMAIN_ID

**解决方案：**
1. 退出当前键盘控制（Ctrl+C）
2. 执行 `export ROS_DOMAIN_ID=20`
3. 重新启动键盘控制

### 问题：激光雷达无数据

**检查步骤：**
```bash
export ROS_DOMAIN_ID=20
ros2 topic hz /scan
```

如果没有数据，检查激光雷达连接和 Agent 日志。

### 问题：地图质量差

**解决方案：**
- 增加行走次数
- 减慢移动速度
- 确保地面不打滑
- 避免快速转弯

---

## 一键启动脚本

创建启动脚本 `start_mapping.sh`：

```bash
#!/bin/bash
# 启动建图环境

# 终端 1：bringup
gnome-terminal -- bash -c "ssh pi@10.42.0.1 'sh ~/ros2_humble.sh && export ROS_DOMAIN_ID=20 && ros2 launch yahboomcar_bringup yahboomcar_bringup_launch.py'; exec bash"

sleep 5

# 终端 2：gmapping
gnome-terminal -- bash -c "ssh pi@10.42.0.1 'sh ~/ros2_humble.sh && export ROS_DOMAIN_ID=20 && ros2 launch yahboomcar_nav map_gmapping_launch.py'; exec bash"

sleep 3

# 终端 3：键盘控制
gnome-terminal -- bash -c "ssh pi@10.42.0.1 'sh ~/ros2_humble.sh && export ROS_DOMAIN_ID=20 && ros2 run yahboomcar_ctrl yahboom_keyboard'; exec bash"
```

---

## 下一步：导航

建图完成后，可以使用 Navigation2 进行自主导航：

```bash
export ROS_DOMAIN_ID=20
ros2 launch yahboomcar_nav navigation_launch.py map:=/root/yahboomcar_ws/src/yahboomcar_nav/maps/yahboom_map.yaml
```

详见官方教程中的 Navigation2 导航部分。

---

## 参考文档

- [Gmapping建图](../MicroROS-Pi5%20Robot/9.激光雷达玩法/5、Gmapping建图/Gmapping建图.md)
- [连接MicroROS代理](../MicroROS-Pi5%20Robot/3.开发前准备/3.连接MicroROS代理/连接microROS代理.md)
