# 机械臂视觉精准抓取
**Vision-Guided Precision Grasping with a Robotic Arm**

[中文](#中文) · [English](#english) · [演示视频 / Demo Videos](https://github.com/LJY-hub4785417/robotic-arm-vision-guided-grasping/releases/tag/v0.1.0-demo)

## 中文

### 项目简介

当夹具在工作台上换位或转向时，NERO 七轴机械臂需要重新找到同一个抓取对位点。本项目使用固定单目相机检测 U 型金属夹具，将图像中的轮廓、边缘和孔位与 CAD 模型匹配，再根据估计出的夹具位姿计算末端目标与接近方向。夹具表面无需粘贴标志，每种摆放姿态也无需单独示教。

### 系统流程

1. **工位标定**：使用桌面棋盘建立相机、工作台与机械臂基座之间的坐标关系。
2. **视觉定位**：用 YOLO11n 检测夹具，再结合 CAD 几何估计夹具的平面位置和偏航角。夹具直立在已知高度的支承面上。
3. **轨迹规划**：以 CAD 模型中的 H02 圆孔为几何基准，计算末端对位目标和水平接近方向。规划阶段检查关节限位、轨迹连续性，以及机械臂和工具与夹具、桌面之间的碰撞。
4. **实机执行**：操作员在 RViz 中预览轨迹后手动触发，机械臂依次完成外侧调姿、直线进给、原路退出和归位。

**技术栈**：AgileX NERO 七轴机械臂、固定单目 RGB 相机、YOLO11n、ROS 2 Jazzy、MoveIt 2、FCL、RViz 2、NERO SDK、CAN。

### 实机演示

[查看并下载 6 段演示视频](https://github.com/LJY-hub4785417/robotic-arm-vision-guided-grasping/releases/tag/v0.1.0-demo)。三种夹具摆放位姿各有两段视频。

| 夹具位姿 | 外部视角 | 相机与 RViz |
| --- | --- | --- |
| 1 | `1.mp4` | `1.Rviz.mp4` |
| 2 | `2.mp4` | `2.Rviz.mp4` |
| 3 | `3.mp4` | `3.Rviz.mp4` |

外部视角展示模型夹爪与夹具的相对运动。相机与 RViz 视角展示视觉定位、规划轨迹和执行状态。视频经过剪辑和加速，播放时长不代表实际作业节拍。

### 验证范围

实机演示覆盖夹具换位后的重新定位、轨迹更新、末端对位、无接触直线进退和归位。末端使用双指模型夹爪，实际夹紧、受力与负载搬运尚未验证。程序中的 **2 mm** 是基于模型和关节反馈计算的位置容差，实机工具中心点（TCP）的绝对定位误差仍待独立测量。

### 仓库资料

- [总体方案](总体方案.md) — 工位标定、夹具位姿求解、H02 目标定义与执行流程。
- [项目实施记录](项目实施记录_2026-12-03.md) — 参数演变、实机调试、离线复测及待验证事项。
- [夹具 STEP 模型](<98氧化锆产品夹具装配 -1(1).STEP>) — 用于定位和末端对位的 CAD 参考模型。

## English

### Project Overview

When a fixture is moved or rotated on the workbench, the NERO 7-axis robotic arm needs to align with the same grasp reference again. This project uses a fixed monocular camera to detect a U-shaped metal fixture and matches its visible contours, edges, and holes against a CAD model. The estimated fixture pose is then used to compute the end-effector target and approach direction. The method requires no markers on the fixture or separate teaching for each placement.

### System Workflow

1. **Workcell calibration.** A checkerboard on the workbench establishes the coordinate relationships between the camera, workbench, and robot base.
2. **Vision-based localization.** YOLO11n detects the fixture. CAD matching then estimates its planar position and yaw, given that the fixture stands upright on a support of known height.
3. **Trajectory planning.** The H02 hole in the CAD model serves as the geometric reference for the end-effector target and horizontal approach direction. Planning checks joint limits, trajectory continuity, and collisions involving the robot, tool, fixture, and workbench.
4. **Hardware execution.** The operator previews the trajectory in RViz and triggers the motion manually. The robot aligns the tool outside the fixture, advances along a straight line, retracts along the same path, and returns to its starting pose.

**Technology stack:** AgileX NERO 7-axis robotic arm, fixed monocular RGB camera, YOLO11n, ROS 2 Jazzy, MoveIt 2, FCL, RViz 2, NERO SDK, and CAN.

### Hardware Demonstrations

[View and download all six demo videos](https://github.com/LJY-hub4785417/robotic-arm-vision-guided-grasping/releases/tag/v0.1.0-demo). Each of the three fixture poses is shown from two perspectives.

| Fixture pose | External view | Camera and RViz view |
| --- | --- | --- |
| 1 | `1.mp4` | `1.Rviz.mp4` |
| 2 | `2.mp4` | `2.Rviz.mp4` |
| 3 | `3.mp4` | `3.Rviz.mp4` |

The external view shows the motion of the mock gripper relative to the fixture. The camera and RViz view shows localization, the planned trajectory, and execution status. The videos were edited and sped up, so playback duration should not be used to estimate cycle time.

### Validation Scope

The hardware demos show fixture relocalization after repositioning, trajectory updates, end-effector alignment, and contact-free approach, retreat, and return. A mock two-finger gripper was used. Physical gripping, operation under load, and payload handling remain untested. The **2 mm** value is a software position tolerance evaluated using the robot model and joint feedback. Absolute tool center point (TCP) positioning error still requires independent measurement on the physical robot.

### Repository Contents

- [System Design](总体方案.md) — Workcell calibration, fixture pose estimation, H02 target definition, and motion execution. Written in Chinese.
- [Implementation Log](项目实施记录_2026-12-03.md) — Parameter changes, hardware debugging, offline checks, and open validation items. Written in Chinese.
- [Fixture STEP Model](<98氧化锆产品夹具装配 -1(1).STEP>) — CAD reference geometry for fixture localization and end-effector alignment.
