---
name: yahboom-ros2-dev
description: |
  Yahboom MicroROS-Pi5 机器人 ROS2 开发助手。

  当用户进行以下操作时自动激活：
  - 开发 Yahboom MicroROS-Pi5 机器人相关功能
  - 使用 ROS2 Humble 控制机器人
  - 配置 microROS 控制板 (ESP32-S3)
  - 进行激光雷达建图或导航
  - 开发计算机视觉功能 (OpenCV/Mediapipe)
  - 调试电机、IMU、舵机等硬件
  - 设置多机器人协同

  提供完整的话题列表、控制命令、配置方法和开发提示。
---

# Yahboom MicroROS-Pi5 机器人开发指南

## 快速启动

### SSH 连接

```bash
ssh pi@10.42.0.1
# 密码: yahboom
# 备用用户: yahboom (密码相同)
```

### 启动流程

```bash
# 终端1: 启动 microROS Agent
cd ~
sh start_agent_rpi5.sh

# 终端2: 进入 ROS2 Docker 容器
cd ~
./ros2_humble.sh

# 验证连接
ros2 node list  # 应显示 /YB_Car_Node
```

## ROS2 话题速查

### 控制话题 (订阅)

| 话题 | 类型 | 说明 |
|------|------|------|
| `/cmd_vel` | `geometry_msgs/msg/Twist` | 速度控制 (linear.x, angular.z) |
| `/beep` | `std_msgs/msg/UInt16` | 蜂鸣器 1=响 0=停 |
| `/servo_s1` | `std_msgs/msg/Int32` | 水平舵机 [-90, 90]° |
| `/servo_s2` | `std_msgs/msg/Int32` | 垂直舵机 [-90, 20]° |

### 状态话题 (发布)

| 话题 | 类型 | 说明 |
|------|------|------|
| `/odom` | `nav_msgs/msg/Odometry` | 融合里程计 (EKF) |
| `/imu` | `sensor_msgs/msg/Imu` | IMU 数据 |
| `/scan` | `sensor_msgs/msg/LaserScan` | 激光雷达 |

### 速度控制示例

```bash
# 前进 0.2 m/s
ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.2}}"

# 旋转 0.5 rad/s
ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{angular: {z: 0.5}}"

# 停止
ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{}"
```

## 控制方式

```bash
# 键盘控制
ros2 run yahboomcar_ctrl yahboom_keyboard
# i前进 ,,后退 j左转 l右转 k停止

# 手柄控制
ros2 run joy joy_node
ros2 run yahboomcar_ctrl yahboom_joy
```

## 导航与建图

### Gmapping SLAM 建图

```bash
ros2 launch yahboomcar_bringup yahboomcar_bringup_launch.py
ros2 launch yahboomcar_nav display_launch.py
ros2 launch yahboomcar_nav map_gmapping_launch.py

# 保存地图
ros2 launch yahboomcar_nav save_map_launch.py
```

### Navigation2 导航

```bash
ros2 launch yahboomcar_nav navigation_dwb_launch.py
```

## 计算机视觉

```bash
# 颜色追踪 (按 R 框选颜色, Space 开始)
ros2 run yahboomcar_astra colorHSV
ros2 run yahboomcar_astra colorTracker

# 人脸追踪
ros2 run yahboomcar_astra face_fllow

# 手势控制 (5指前进, 握拳后退, 1指左转, 2指右转)
ros2 run yahboomcar_mediapipe HandCtrl
```

## 激光雷达应用

```bash
ros2 run yahboomcar_laser laser_Avoidance  # 避障
ros2 run yahboomcar_laser laser_Tracking    # 跟踪
ros2 run yahboomcar_laser laser_Guard       # 看守
ros2 run yahboomcar_laser laser_Patrol      # 巡逻
```

## microROS 板配置

```python
from config_robot import MicroROS_Robot

robot = MicroROS_Robot(port='/dev/ttyUSB0')

# WiFi 配置
robot.set_wifi_config("ssid", "password")

# 小车类型
robot.set_car_type(robot.CAR_TYPE_RPI5)  # 串口模式

# ROS 配置
robot.set_ros_domain_id(20)
robot.set_ros_namespace("")  # 多机用 "robot1"/"robot2"

# PID 参数
robot.set_motor_pid_parm(1.0, 0.2, 0.2)    # P, I, D
robot.set_imu_yaw_pid_parm(1.0, 0, 0.2)    # P, I, D

# 查看配置
robot.print_all_firmware_parm()
```

## 硬件接口

### 电机引脚

| 电机 | PWM | 编码器 |
|------|-----|--------|
| M1 左前 | GPIO4,5 | GPIO6,7 |
| M2 左后 | GPIO15,16 | GPIO47,48 |
| M3 右前 | GPIO9,10 | GPIO11,12 |
| M4 右后 | GPIO13,14 | GPIO1,2 |

### IMU (ICM42670P)

- I2C: GPIO39(SCL), GPIO40(SDA)
- 加速度: ±4g, 陀螺仪: ±2000°/s
- 输出频率: 400Hz

### 激光雷达 (MS200)

- 测量范围: 0.03m-12m
- 串口波特率: 230400

### 舵机

- S1 水平: GPIO8, 范围 [-90, 90]°
- S2 垂直: GPIO21, 范围 [-90, 20]°

## 开发提示

### ROS_DOMAIN_ID

**关键:** Pi5、Docker、microROS 板的 DOMAIN_ID 必须一致！

```bash
export ROS_DOMAIN_ID=20
```

### 多机协同

```python
# 每个机器人设置唯一命名空间
robot.set_ros_namespace("robot1")
```

话题自动添加前缀: `/robot1/cmd_vel`

### PID 调参

| 参数 | 默认值 | 调参顺序 |
|------|--------|----------|
| P | 1.0 | 先调，增大到响应快但不震荡 |
| I | 0.2 | 最后调，消除稳态误差 |
| D | 0.2 | 再调，抑制震荡 |

### 工作空间

| 工作空间 | 路径 | 内容 |
|----------|------|------|
| yahboomcar_ws | `/root/yahboomcar_ws/` | 主控制包 |
| gmapping_ws | `/root/gmapping_ws/` | SLAM 建图 |
| imu_ws | `/root/imu_ws/` | IMU 功能 |

### 常见问题

| 问题 | 解决方案 |
|------|----------|
| 看不到 /YB_Car_Node | 检查 ROS_DOMAIN_ID 是否一致 |
| 电机不动 | 确认 microROS Agent 已启动 |
| 导航不准 | 调整 IMU PID 和 EKF 参数 |

## 参考文档

完整开发文档: `docs/yahboom-dev-guide.md`
