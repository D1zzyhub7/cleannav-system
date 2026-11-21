# 实车代码结构

[返回实车进展](../J6M_VEHICLE_PROGRESS.md)

实车链路由原车 ROS 1 域控、J6M ROS 2 域控和调试机组成。部署快照包含两端实际使用的源码、配置与安装文件指纹。

```mermaid
flowchart LR
    subgraph U["原车域控 U · ROS 1 Melodic"]
        lidar["车顶与两侧低位雷达"]
        odom["CAN 轮速里程计与底盘模式"]
        chassis["命令转换与底盘接口"]
    end
    subgraph PC["调试机 · 离线"]
        map["点云地图与占据栅格"]
        hmi["地图复核、途经点与足迹扫掠"]
    end
    subgraph J["J6M · ARM64 · ROS 2 Humble"]
        scan["三雷达解码与融合扫描"]
        ndt["原生 NDT 与定位健康"]
        nav["Nav2 FollowPath · MPPI 联调配置"]
        cm["Collision Monitor"]
        safety["Safety Supervisor"]
    end
    lidar --> map --> hmi --> nav
    map --> ndt
    lidar --> scan --> ndt
    odom --> ndt
    ndt --> nav
    ndt --> safety
    nav --> cm
    scan --> cm --> safety --> chassis
    chassis --> odom
```

## 按代码定位

| 所在位置 | 模块或入口 | 用途与当前证据 |
| --- | --- | --- |
| 原车域控 | `autoware_connector/nodes/can_odometry/`、`can_status_translator/`、`xsugv_interface` | CAN 轮速、模式反馈及底盘命令出口。实车状态和速度可回到记录链。 |
| 原车域控 | `capture-five-topic.sh`、`export_roof_scans.py`、`forward_rs16.py`、`pose_bridge_tx_native.py` | 记录三路雷达、IMU、里程计；转发雷达与轮速数据。原生定位模式下，轮速转发使用原车里程计，无需原车域控发布地图变换。 |
| 原车域控 | `nav_twist_rx.py`、`nav_vehicle_bridge.py`、`control_command_adapter.py` | 接收已通过 Safety 的速度，按车体几何映射到原车 `VehicleCmd`；底盘实际运动以轮速回读确认。 |
| J6M 感知 | `rs16_to_scan_selfmargin.py`、`nav2_collision_monitor/` | 融合扫描提供近场停车输入；ARM64 修复候选已在原地对照中验证扫描缺失、过期、旧戳重发和 TF 不可用的零速输出。 |
| J6M 定位 | `pose_bridge_rx_native.py`、`cleannav_ndt_offline/native_online.cpp` | 轮速预测、1 m 地图 NDT 匹配和连续 `map → odom`，可信匹配更新定位健康。 |
| J6M 导航 | `nav2-mppi.yaml`、`follow_saved_path.py`、`controller-lifecycle.yaml` | 场地 MPPI 配置、保存路线的 `nav_msgs/Path` 提交和控制器生命周期。MPPI 完成 ARM64 装载及影子回放，正式速度链全程仍待验证。 |
| J6M 安全 | `safety-field.launch.py`、`safety_supervisor_node.py` | 现有定位健康、租约、急停、限速和候选指令超时检查。底盘桥读取 Safety 的最终输出。 |
| 调试机 | `stream_roof.py`、`occupancy_near.py`、`review_hmi.py` | 点云地图、二维占据栅格及人工地图复核。定位 PCD、导航 PGM/YAML 各司其职。 |
| 调试机 | `course.py`、`check_route.py`、`make_card.py`、`board.py` | 途经点路线、整车几何扫掠及双域控现场编排。地图、路线与起步位姿以当次现场为准。 |

## GitHub 源码入口

定制 MPPI 继承 Navigation 的 R9 代码。以下链接固定到候选来源提交 `66784983`，车端增量由对应现场快照固定。

- [MPPI 优化器](https://github.com/D1zzyhub7/cleannav-navigation/blob/667849830ea02bd182d470f2479adf28f99076dd/vendor/nav2_mppi_controller/src/optimizer.cpp)
- [Ackermann 运动模型](https://github.com/D1zzyhub7/cleannav-navigation/blob/667849830ea02bd182d470f2479adf28f99076dd/vendor/nav2_mppi_controller/include/nav2_mppi_controller/motion_models.hpp)
- [Bounded MPPI 控制器](https://github.com/D1zzyhub7/cleannav-navigation/blob/667849830ea02bd182d470f2479adf28f99076dd/cleannav_navigation/src/bounded_mppi_controller.cpp)
- [路径对齐评分器](https://github.com/D1zzyhub7/cleannav-navigation/blob/667849830ea02bd182d470f2479adf28f99076dd/vendor/nav2_mppi_controller/src/critics/path_align_critic.cpp)
- [Safety Supervisor 源码](https://github.com/D1zzyhub7/cleannav-navigation/blob/667849830ea02bd182d470f2479adf28f99076dd/cleannav_safety_supervisor/cleannav_safety_supervisor/safety_supervisor_node.py)

System 的 [CNVG 协议](../../integration/cnvg_protocol) 和 [ROS 1 Gateway](../../integration/legacy_autoware_gateway_ros1) 保留独立的离线验证记录。上述实车证据对应现场运动桥及原车接口；两条接入路径各有版本和试验范围。

## 实机版本与归档

2026-11-21 从两板拉回的原始源码归档保留在项目内部，发布页提供模块索引和指纹。调试机另有操作卡、栅格与路线工具清单。

| 归档 | 内容 | 本地归档 SHA-256 |
| --- | --- | --- |
| U 域控 | 42 项逐文件校验，覆盖 CAN、雷达、录包、转发、底盘桥和现场记录 | `b57be6f0a8e561c716d9deaf2bc67991f039c1a615fb809074b319dbc779fdc3` |
| J6M 域控 | 54 项逐文件校验，覆盖原生 NDT、碰撞监控、Safety、扫描融合、位姿接收和现场配置 | `a8ad65aace36272a56eb43174eaa696a82fda1b7c44bd53764a83a3543dd060e` |

[ARM64 MPPI 库指纹](evidence/mppi-arm64.sha256) 用于识别 11 月 20 日影子回放核心库、评分库和 Bounded 插件。两板归档与同仓库 Git 提交的身份独立记录。
