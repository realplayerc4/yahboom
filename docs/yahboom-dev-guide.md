# Yahboom MicroROS-Pi5 机器人开发指南

> 本文档总结了 Yahboom MicroROS-Pi5 机器人的操作方法、ROS2 接口、硬件配置和开发提示，帮助快速上手机器人开发。

## 目录

- [概述](#概述)
- [快速开始](#快速开始)
- [ROS2 接口](#ros2-接口)
- [硬件接口](#硬件接口)
- [导航与建图](#导航与建图)
- [计算机视觉](#计算机视觉)
- [激光雷达应用](#激光雷达应用)
- [配置文件](#配置文件)
- [开发提示](#开发提示)

---

## 概述

**MicroROS-Pi5** 是 Yahboom 基于 Raspberry Pi 5 的教育机器人平台，集成：

- **ROS2 Humble** - 机器人中间件
- **microROS** - ESP32-S3 微控制器通信框架
- **MS200 LiDAR** - dToF 激光雷达 (0.03m-12m)
- **ICM42670P IMU** - 6轴惯性传感器
- **OpenCV + Mediapipe** - 计算机视觉
- **Navigation2** - 自主导航框架

### 系统架构

```
┌─────────────────────────────────────────────────┐
│              Raspberry Pi 5                     │
│  ┌─────────────────────────────────────────┐   │
│  │         Docker Container                │   │
│  │    yahboomtechnology/ros-humble:4.0.3   │   │
│  │  ┌─────────────────────────────────┐    │   │
│  │  │      ROS2 Humble                │    │   │
│  │  │  - yahboomcar_bringup           │    │   │
│  │  │  - yahboomcar_nav               │    │   │
│  │  │  - yahboomcar_ctrl              │    │   │
│  │  │  - yahboomcar_laser             │    │   │
│  │  │  - yahboomcar_astra             │    │   │
│  │  │  - yahboomcar_mediapipe         │    │   │
│  │  └─────────────────────────────────┘    │   │
│  └─────────────────────────────────────────┘   │
│                      │                          │
│              Serial USB (921600 baud)           │
│                      │                          │
│  ┌─────────────────────────────────────────┐   │
│  │      microROS Agent (Docker)            │   │
│  │    microros/micro-ros-agent:humble      │   │
│  └─────────────────────────────────────────┘   │
└─────────────────────────────────────────────────┘
                       │
               Serial /dev/ttyUSB0
                       │
┌─────────────────────────────────────────────────┐
│         microROS Control Board (ESP32-S3)       │
│  ┌─────────────────────────────────────────┐   │
│  │  - 4x DC Motors with Encoders           │   │
│  │  - ICM42670P IMU (I2C)                  │   │
│  │  - MS200 LiDAR (UART)                   │   │
│  │  - 2x PWM Servos                        │   │
│  │  - Buzzer                               │   │
│  │  - Battery Monitor                      │   │
│  └─────────────────────────────────────────┐   │
└─────────────────────────────────────────────────┘
```

---

## 快速开始

### SSH 连接

```bash
ssh pi@10.42.0.1
# 密码: yahboom
```

> 如果 `pi` 用户不存在，尝试 `yahboom` 用户（密码相同）

### 启动流程

```bash
# 步骤 1: 启动 microROS Agent (终端1)
cd ~
sh start_agent_rpi5.sh

# 步骤 2: 进入 ROS2 Docker 容器 (终端2)
cd ~
./ros2_humble.sh

# 步骤 3: 验证连接
ros2 node list
# 应显示: /YB_Car_Node
```

### 控制方式

| 方式 | 命令 | 说明 |
|------|------|------|
| 键盘 | `ros2 run yahboomcar_ctrl yahboom_keyboard` | i前进 ,后退 j左转 l右转 |
| 手柄 | `ros2 run joy joy_node` + `ros2 run yahboomcar_ctrl yahboom_joy` | 需要 USB 手柄接收器 |
| APP | 使用 "ROS Robot" 手机APP | 连接机器人 IP，选择 ROS2 |

**键盘控制按键:**

```
    i          前进
  u   o        左前/右前
    j    k    l    左旋/停止/右旋
  m   .        左后/右后
    ,          后退
```

---

## ROS2 接口

### 主节点: `/YB_Car_Node`

#### 订阅话题 (Subscribed Topics)

| 话题 | 类型 | 用途 |
|------|------|------|
| `/cmd_vel` | `geometry_msgs/msg/Twist` | 速度控制 (linear.x, angular.z) |
| `/beep` | `std_msgs/msg/UInt16` | 蜂鸣器 (1=响, 0=停) |
| `/servo_s1` | `std_msgs/msg/Int32` | 云台水平舵机 [-90, 90]° |
| `/servo_s2` | `std_msgs/msg/Int32` | 云台垂直舵机 [-90, 20]° |

#### 发布话题 (Published Topics)

| 话题 | 类型 | 用途 |
|------|------|------|
| `/odom` | `nav_msgs/msg/Odometry` | 融合里程计 (EKF: 编码器+IMU) |
| `/odom_raw` | `nav_msgs/msg/Odometry` | 原始里程计 (编码器) |
| `/imu` | `sensor_msgs/msg/Imu` | IMU 数据 (加速度、角速度、姿态) |
| `/scan` | `sensor_msgs/msg/LaserScan` | 激光雷达点云 |

### 速度控制示例

```bash
# 前进 0.2 m/s
ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.2}, angular: {z: 0.0}}"

# 旋转 0.5 rad/s
ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 0.5}}"

# 停止
ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{}"
```

### TF 树

```
map
 └── odom (AMCL/SLAM)
      └── base_footprint (EKF)
           └── base_link
                ├── laser_frame (x=-0.0046, z=0.094)
                └── imu_frame (x=-0.003, y=-0.003, z=0.0317)
```

### Launch 文件

```bash
# 基础启动 (IMU滤波、EKF、URDF)
ros2 launch yahboomcar_bringup yahboomcar_bringup_launch.py

# 显示可视化
ros2 launch yahboomcar_nav display_launch.py

# 激光雷达建图 (Gmapping)
ros2 launch yahboomcar_nav map_gmapping_launch.py

# 导航
ros2 launch yahboomcar_nav navigation_dwb_launch.py

# 摄像头
ros2 launch usb_cam camera.launch.py
```

---

## 硬件接口

### microROS 控制板 (ESP32-S3-WROOM)

**主要芯片:** ESP32-S3 @ 240MHz

**通信接口:**

| 接口 | 引脚 | 用途 |
|------|------|------|
| USB Serial | GPIO43(TX), GPIO44(RX) | 与 Pi5 通信 |
| LiDAR UART | GPIO17(TX), GPIO18(RX) | MS200 激光雷达 |

### 电机与编码器

**电机类型:** 310 直流编码器电机

| 电机 | PWM 引脚 | 编码器引脚 | 位置 |
|------|----------|------------|------|
| M1 (左前) | GPIO4, 5 | GPIO6, 7 | 左前 |
| M2 (左后) | GPIO15, 16 | GPIO47, 48 | 左后 |
| M3 (右前) | GPIO9, 10 | GPIO11, 12 | 右前 |
| M4 (右后) | GPIO13, 14 | GPIO1, 2 | 右后 |

**参数:**

- PWM 频率: 25kHz
- 死区补偿: 3-5V 启动电压
- 速度范围: -1.0 ~ 1.0 m/s
- PID 控制: 增量式 PID 算法

### IMU 传感器

**型号:** ICM42670P 6轴传感器

| 参数 | 值 |
|------|-----|
| 加速度量程 | ±4g |
| 陀螺仪量程 | ±2000°/s |
| 输出频率 | 400Hz |
| 接口 | I2C (GPIO39=SCL, GPIO40=SDA) |
| 中断引脚 | GPIO41 |

### 激光雷达

**型号:** MS200 dToF

| 参数 | 值 |
|------|-----|
| 测量范围 | 0.03m - 12m |
| 点数/秒 | 4500 |
| 扫描角度 | 360° |
| 旋转频率 | 10Hz |
| 串口波特率 | 230400 |

### 舵机

**型号:** PWM 舵机

| 舵机 | 引脚 | 角度范围 | 用途 |
|------|------|----------|------|
| S1 (水平) | GPIO8 | [-90, 90]° | 云台左右 |
| S2 (垂直) | GPIO21 | [-90, 20]° | 云台上下 |

### 其他

| 设备 | 引脚 | 说明 |
|------|------|------|
| 蜂鸣器 | GPIO46 | PWM 控制 |
| 电池检测 | GPIO3 | ADC 电压检测 |
| BOOT 按钮 | GPIO0 | 系统按钮 |
| 用户按钮 | GPIO42 | 自定义按钮 |

---

## 导航与建图

### Gmapping SLAM 建图

```bash
# 1. 启动基础服务
ros2 launch yahboomcar_bringup yahboomcar_bringup_launch.py

# 2. 启动可视化
ros2 launch yahboomcar_nav display_launch.py

# 3. 启动 Gmapping
ros2 launch yahboomcar_nav map_gmapping_launch.py

# 4. 控制机器人移动建图
ros2 run yahboomcar_ctrl yahboom_keyboard

# 5. 保存地图
ros2 launch yahboomcar_nav save_map_launch.py
```

**地图保存位置:**

```
/root/yahboomcar_ws/src/yahboomcar_nav/maps/
├── yahboom_map.yaml  # 地图配置
└── yahboom_map.pgm   # 地图图像
```

### Navigation2 导航

```bash
# 建图完成后，启动导航
ros2 launch yahboomcar_nav navigation_dwb_launch.py
```

**Nav2 功能:**

- AMCL 定位
- DWB 局部路径规划
- Costmap 2D (局部/全局代价地图)
- 行为树 (Behavior Trees)
- 恢复行为 (旋转、后退、等待)

**关键参数 (dwb_nav_params.yaml):**

| 参数 | 值 | 说明 |
|------|-----|------|
| robot_radius | 0.22m | 机器人半径 |
| local_costmap_size | 3x3m | 局部地图大小 |
| resolution | 0.05m | 地图分辨率 |
| max_vel_x | 0.30 m/s | 最大前进速度 |
| max_vel_theta | 1.0 rad/s | 最大旋转速度 |
| goal_tolerance_xy | 0.25m | 目标位置容差 |
| goal_tolerance_yaw | 0.25 rad | 目标角度容差 |

---

## 计算机视觉

### 颜色追踪

```bash
ros2 run yahboomcar_astra colorHSV
ros2 run yahboomcar_astra colorTracker
```

**操作步骤:**

1. 按 `R` 进入颜色选择模式
2. 用鼠标框选目标颜色区域
3. 按 `Space` 开始追踪
4. PID 参数可通过 `rqt_reconfigure` 调整

### 人脸识别/追踪

```bash
ros2 run yahboomcar_astra face_fllow
```

- 使用 OpenCV CascadeClassifier 检测人脸
- 云台舵机跟随检测到的面部

### 手势控制

```bash
ros2 run yahboomcar_mediapipe HandCtrl
```

**手势对应动作:**

| 手势 | 动作 |
|------|------|
| 五指张开 (5) | 前进 |
| 握拳 (0) | 后退 |
| 一根手指 (1) | 左转 |
| 两根手指 (2) | 右转 |

**支持的 14 种手势:**

Zero, One, Two, Three, Four, Five, Six, Seven, Eight, Ok, Rock, Thumb_up, Thumb_down, Heart_single

---

## 激光雷达应用

### 避障

```bash
ros2 run yahboomcar_laser laser_Avoidance
```

**参数 (rqt_reconfigure):**

| 参数 | 说明 |
|------|------|
| `linera` | 前进速度 |
| `angular` | 旋转速度 |
| `LaserAngle` | 检测角度范围 |
| `ResponseDist` | 障碍物检测距离阈值 |

### 其他应用

| 功能 | 命令 | 说明 |
|------|------|------|
| 目标跟踪 | `ros2 run yahboomcar_laser laser_Tracking` | 跟随物体 |
| 看守模式 | `ros2 run yahboomcar_laser laser_Guard` | 监控入侵 |
| 自主巡逻 | `ros2 run yahboomcar_laser laser_Patrol` | 自动巡逻 |

---

## 配置文件

### microROS 板配置 (config_robot.py)

```python
from config_robot import MicroROS_Robot

robot = MicroROS_Robot(port='/dev/ttyUSB0')

# WiFi 配置
robot.set_wifi_config("ssid", "password")

# UDP 代理配置 (WiFi 模式)
robot.set_udp_config([192, 168, 2, 103], 8090)

# 小车类型
robot.set_car_type(robot.CAR_TYPE_RPI5)  # 串口模式
# robot.set_car_type(robot.CAR_TYPE_COMPUTER)  # WiFi 模式

# ROS 配置
robot.set_ros_domain_id(20)
robot.set_ros_namespace("")  # 单机为空，多机用 "robot1"/"robot2"

# PID 参数
robot.set_motor_pid_parm(1.0, 0.2, 0.2)   # P, I, D
robot.set_imu_yaw_pid_parm(1.0, 0, 0.2)  # P, I, D

# 舵机偏移
robot.set_pwm_servo_offset(1, 0)  # S1
robot.set_pwm_servo_offset(2, 0)  # S2

# 查看所有配置
robot.print_all_firmware_parm()
```

### 关键配置文件

| 文件 | Docker 路径 | 用途 |
|------|-------------|------|
| `yahboomcar_bringup_launch.py` | `/root/yahboomcar_ws/src/yahboomcar_bringup/launch/` | 启动文件 |
| `dwb_nav_params.yaml` | `/root/yahboomcar_ws/src/yahboomcar_nav/params/` | Nav2 参数 |
| `imu_filter_param.yaml` | `/root/yahboomcar_ws/src/yahboomcar_bringup/param/` | IMU 滤波参数 |
| `slam_gmapping.yaml` | `/root/gmapping_ws/src/slam_gmapping/params/` | SLAM 参数 |
| `MicroROS.urdf` | `/root/yahboomcar_ws/src/yahboomcar_description/urdf/` | 机器人模型 |

### ROS_DOMAIN_ID 配置

**重要:** Pi5、Docker 容器、microROS 板的 ROS_DOMAIN_ID 必须一致才能通信！

```bash
# 在 Pi5 ~/.bashrc 中
export ROS_DOMAIN_ID=20

# 在 Docker 容器中同样设置
export ROS_DOMAIN_ID=20
```

---

## 开发提示

### PID 调参

**电机 PID (默认值):**

| 参数 | 值 | 范围 |
|------|-----|------|
| P | 1.0 | [0.00, 10.00] |
| I | 0.2 | [0.00, 10.00] |
| D | 0.2 | [0.00, 10.00] |

**IMU Yaw PID (默认值):**

| 参数 | 值 |
|------|-----|
| P | 1.0 |
| I | 0 |
| D | 0.2 |

**调参建议:**

1. 先调 P - 增大直到响应足够快但不震荡
2. 再调 D - 增大抑制震荡
3. 最后调 I - 小幅添加消除稳态误差

### 多机协同

**配置要点:**

1. 每个机器人设置唯一 `ROS_NAMESPACE`

```python
robot.set_ros_namespace("robot1")  # 机器人1
robot.set_ros_namespace("robot2")  # 机器人2
```

2. 所有机器人和控制机器使用相同 `ROS_DOMAIN_ID`

3. 话题自动添加命名空间前缀:

```
/robot1/cmd_vel
/robot1/odom
/robot2/cmd_vel
/robot2/odom
```

### ESP32 固件开发

**环境搭建:**

```bash
# 安装 ESP-IDF
source ~/esp/esp-idf/export.sh

# 配置项目
idf.py menuconfig  # 设置 WiFi、Agent IP、Domain ID

# 编译烧录
idf.py build flash monitor
```

**示例代码位置:**

| 类型 | 路径 |
|------|------|
| ESP32 基础 | `~/esp/Samples/esp32_samples/` |
| microROS 示例 | `~/esp/Samples/microros_samples/` |

### VSCode Remote SSH 开发

**推荐开发流程:**

1. 安装 VSCode 扩展: **Remote - SSH**
2. 连接到机器人: `pi@10.42.0.1`
3. 在 Docker 容器内创建工作空间:

```bash
mkdir -p ~/dev_ws/src
cd ~/dev_ws
colcon build
source install/setup.bash
```

### 工作空间位置

| 工作空间 | Docker 路径 | 内容 |
|----------|-------------|------|
| yahboomcar_ws | `/root/yahboomcar_ws/` | 主控制包 |
| yahboomcar_ros2_ws | `/root/yahboomcar_ros2_ws/` | ROS2 基础功能 |
| gmapping_ws | `/root/gmapping_ws/` | SLAM 建图 |
| imu_ws | `/root/imu_ws/` | IMU 功能包 |

### 常见问题

| 问题 | 解决方案 |
|------|----------|
| 无法看到 `/YB_Car_Node` | 检查 ROS_DOMAIN_ID 是否一致 |
| 电机不动 | 检查 microROS Agent 是否启动 |
| 导航不准 | 调整 IMU PID 和 EKF 参数 |
| 手势识别失败 | 确保光线充足，手在摄像头视野内 |

---

## 参考资料

- 教程文件夹: `MicroROS-Pi5 Robot/` (21个章节)
- Yahboom 官网: https://www.yahboom.com
- ROS2 文档: https://docs.ros.org/en/humble/
- microROS 文档: https://micro.ros.org/

---

> 文档版本: 1.0 | 更新日期: 2026-06-08