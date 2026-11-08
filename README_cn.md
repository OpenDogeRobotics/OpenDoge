# OpenDoge

[English](README.md) · [在线仿真](https://opendogerobotics.github.io/) · [开发计划](开发计划.md)

**OpenDoge（OpenDog V1.1）是一台全栈开源的 12 自由度小型四足机器人。** 从 SolidWorks 结构、URDF/MJCF 描述、mjlab 强化学习训练，到 ONNX 策略导出、非 ROS 的 C++ 实机部署和浏览器仿真，所有环节都在这个项目里。

目标不是做一台演示样机，而是把「造一台、训一只、跑起来」的完整路径整理成可复现、可替换、可继续迭代的开源工程。

![OpenDoge V1.1](assets/mmexport1765721320399.jpg)

## 亮点

- **12 DoF，约 4.6 kg**：4 条腿 × 3 个关节，409 个 SolidWorks 零件；3D 打印和 CNC 都能做。
- **训练主线在 mjlab**：MuJoCo-Warp + RSL-RL PPO，不依赖 Isaac Gym；平地、粗糙地形、起身、倒立、跳跃和多技能任务齐备，附带可直接回放的 baseline。
- **训练与实机共用一套契约**：共享 48 维本体感知、12 维动作、`Kp=12`、`action_scale=0.25`；策略从仿真到实机不换接口。
- **实机部署无 ROS**：一个 C++ 进程管理 ONNX 推理、4 路 SocketCAN、EL05 运控帧和安全阻尼；CAN/IMU/手柄由 systemd 守护。
- **打开浏览器就能跑**：MuJoCo WASM + ONNX Runtime Web，零安装遥控。

## 系统架构

```text
OpenDoge_hardware             OpenDoge_description
  CAD · STEP · 3MF     ───►   URDF · MJCF · STL
                                     │
                                     ▼
                           OpenDoge_train (mjlab)
                    PPO · 课程学习 · 域随机化 · baseline
                                     │
                           opendoge-export → ONNX
                                     │
                    ┌────────────────┴────────────────┐
                    ▼                                 ▼
          OpenDoge_deploy (C++)          OpenDogeRobotics.github.io
          ONNX CPU · 4×CAN · 安全阻尼      MuJoCo WASM · ORT Web
                    │
                    ▼
             OpenDoge V1.1 实机
```

`OpenDoge_origin` 是项目总入口：只维护总览、模块导航和跨仓库约定，具体实现分别在子仓库中演进。

## 仓库导航

| 仓库 | 职责 | 关键内容 |
|------|------|----------|
| **OpenDoge_origin**（本仓库） | 项目总览与文档 | README、开发计划、跨仓库契约 |
| [OpenDoge_hardware](https://github.com/OpenDogeRobotics/OpenDoge_hardware) | 机械与器件资料 | V1.1 CAD/STEP/3MF、EL05 / DM-IMU / CHIWU / Orange Pi 5 资料 |
| [OpenDoge_description](https://github.com/OpenDogeRobotics/OpenDoge_description) | 机器人描述包 | URDF、STL、RViz/Gazebo launch、MuJoCo MJCF |
| [OpenDoge_train](https://github.com/OpenDogeRobotics/OpenDoge_train) | 训练、验证与导出 | mjlab 1.6、6 个 OpenDoge 任务、baseline、Viser、ONNX 导出 |
| [OpenDoge_deploy](https://github.com/OpenDogeRobotics/OpenDoge_deploy) | 实机部署运行时 | C++17、ONNX Runtime、4×CAN、systemd、sim2sim、Web 控制台 |
| [OpenDogeRobotics.github.io](https://github.com/OpenDogeRobotics/OpenDogeRobotics.github.io) | 浏览器仿真器 | MuJoCo WASM、ONNX Runtime Web、地形编辑器 |

## 机器人规格

| 项目 | 参数 |
|------|------|
| 型号 | OpenDoge / OpenDog V1.1 |
| 构型 | 12 DoF：4 条腿 ×（hip / thigh / calf），足端固定 |
| 整机质量 | ≈4.6 kg（V1.1 MJCF 建模值） |
| 站立高度 | ≈0.16 m |
| 关节驱动 | 12× EL05（RobStride）6 N·m；小腿 1.5:1 减速，关节侧 9 N·m |
| 机载计算 | Orange Pi 5（RK3588S） |
| 姿态传感 | DM-IMU-L1，USB 虚拟串口 |
| CAN | 赤乌（CHIWU）4×CAN，原生 SocketCAN，经典 CAN 1 Mbps |
| 遥控 | Xbox 兼容 2.4G 手柄 |
| 结构工艺 | 3D 打印（PLA/PETG/尼龙）或 CNC 铝；足端 TPU/橡胶 |

## 技术栈

| 层 | 技术 |
|----|------|
| 机械 | SolidWorks，STEP / 3MF |
| 描述 | URDF、MJCF、STL，ROS 1 catkin |
| 训练 | mjlab 1.6.0（MuJoCo-Warp）、RSL-RL PPO、PyTorch、uv |
| 验证/回放 | MuJoCo、Viser、`opendoge-eval` |
| 导出 | ONNX |
| 部署 | C++17、ONNX Runtime、SocketCAN、systemd |
| 硬件 | EL05、DM-IMU-L1、CHIWU 4×CAN、Orange Pi 5 |
| 前端 | MuJoCo WASM、ONNX Runtime Web、Three.js、Vite |

## 从训练到实机

1. **建模型**：`OpenDoge_description` 提供通用 URDF/STL；训练侧自带 V1.1 的 MJCF 与 STL 资产。
2. **训策略**：`OpenDoge_train` 用 mjlab 训练 PPO，`play` / Viser 回放，`opendoge-export` 导出 ONNX。
3. **验回路**：`OpenDoge_deploy/sim2sim` 在 MuJoCo 中复现 C++ 控制回路，这是上实机前的最后一关。
4. **上实机**：`opendoge_deploy` 以 100 Hz 跑 ONNX、200 Hz 保持目标，CAN 控制环驱动 12 个 EL05。
5. **做演示**：同一份 ONNX 可以放进浏览器仿真器，用于展示或快速对比策略。

**跨仓库契约**：

| 项目 | 约定 |
|------|------|
| 共享观测 | 48 维：`base_lin_vel(3) + base_ang_vel(3) + projected_gravity(3) + joint_pos_rel(12) + joint_vel_rel(12) + last_action(12) + command(3)` |
| 动作 | 12 维；`target = default_pos + 0.25 × action`，按关节符号映射方向 |
| 默认姿态 | 固件约定 `(hip 0, thigh 0.8, calf -1.6)`；训练侧按关节符号镜像 |
| PD | `Kp=12`；`Kd=0.5`（训练/仿真），实机当前 `0.8` 以抑制振动 |
| 频率 | 策略 100 Hz → 目标 200 Hz → CAN 控制环 200 Hz（当前实机配置；更高频率需先验证 CAN 时序） |
| 策略网络 | MLP 48→512→256→128→12（ELU），归一化参数嵌入 ONNX |
| 线速度 | 实机无状态估计：`lin_vel_source=zero / command / imu` |
| 兼容性 | 当前 48 维运行时与 49 维旧策略不兼容 |

> 观测维度随任务扩展：Rough 在 48 维基础上加 165 维高度扫描（213 维）；Skills 在 48 维基础上加 3 维跳跃指令、4 维技能 one-hot 和 2 维相位（57 维）；Jump 单任务为 51 维。

## 快速开始

### 1. 在线体验

打开 <https://opendogerobotics.github.io/>，选择策略，用 WASD / QE 或虚拟摇杆控制。页面内还带地形编辑器和外部推力拖拽，适合先感受一下机器人能做什么。

![OpenDoge 在线仿真器](assets/simulator.png)

### 2. 训练与仿真

```bash
cd OpenDoge_train
uv sync --extra cu128          # 只做 CPU 配置检查时用 --extra cpu
uv run list-envs

# 训练平地速度跟踪
uv run train LainLab-OpenDoge-Flat --env.scene.num-envs 4096

# 直接回放内置 baseline
uv run baseline-play opendoge flat --device cuda:0 --num-envs 1

# 导出 ONNX
uv run opendoge-export LainLab-OpenDoge-Flat --checkpoint <ckpt> --output policy.onnx
```

需要 Python 3.10–3.13；训练要 NVIDIA GPU，CPU 只适合配置检查和 smoke 测试。

### 3. 实机部署

```bash
cd OpenDoge_deploy
./scripts/setup_onnx.sh
export ONNXRUNTIME_ROOT=$(realpath build/deps/onnxruntime)
colcon build --symlink-install --packages-select opendoge_deploy
source install/setup.bash

bash scripts/install_services.sh       # 安装 CAN / IMU / 手柄 systemd 服务
./scripts/start_robot.sh verify        # 检查 can0-3、IMU、手柄
./scripts/start_robot.sh dry           # 无硬件 dry-run
./scripts/start_robot.sh damping       # 实机阻尼/安全保持
POLICY_PATH=policy/opendoge_flat.onnx ./scripts/start_robot.sh policy
```

> ⚠️ **这是实机，不是仿真。** 首次上电按 `dry → damping → low-gain → policy` 的顺序来，先悬挂或抬离地面；确认急停、关节限位、力矩限幅和 CAN watchdog 都有效，再做落地测试。上机前必须核对 `deploy/configs/opendoge_deploy.conf` 中每个关节的 `direction`、`offset`、`lower`、`upper`。

### 4. 制造与描述

V1.1 的 SolidWorks 总装、零件和 3MF 在 `OpenDoge_hardware/mechanical/V1.1/`；描述包提供 URDF、STL 以及 RViz/Gazebo 启动文件，模型也可以直接导入 MuJoCo、Isaac Gym 等仿真器。

## 模块详解

### OpenDoge_hardware

机械结构与外购件资料的单一来源。当前版本 V1.1（2026-09），V1.0 已由它取代，旧版本保留在 git 历史中。

- 409 个 `.SLDPRT` 零件与 `OpenDog.SLDASM` 总装
- `base.STEP`、`base.3mf`，以及 CHIWU PCB、Orange Pi 5、IMU 的 STEP/模型
- `datasheets/`：EL05 使用说明书、DM-IMU-L1 手册/固件/例程、CHIWU 原理图、Orange Pi 5 资料
- 12 DoF 构型；结构件可 3D 打印或 CNC 加工，足端建议 TPU/橡胶

### OpenDoge_description

ROS1（catkin）描述包，目录为 `URDF/`：

- `Opendoge.urdf` + 17 个 STL 网格 + 关节/连杆映射 CSV
- `display.launch`（RViz）与 `gazebo.launch`
- `xml/Opendoge.xml` 与 `scene.xml`（MuJoCo MJCF）
- 12 个驱动关节，命名统一为 `FL/FR/RL/RR_{hip,thigh,calf}_joint`，足端为固定件

训练侧维护 V1.1 的 MJCF；部署仓库内另有一份用于实机参数核对的 URDF 副本。描述包本身采用 BSD 许可。

### OpenDoge_train

训练、验证与导出的主线仓库，默认分支 `mjlab`：

- 基于 **mjlab 1.6.0**（MuJoCo-Warp）+ RSL-RL PPO，不再依赖 Isaac Gym
- 仓库固定框架版本，只维护 OpenDoge 资产、任务差异、验证契约和部署适配
- `isaacgym` 分支保留原 Isaac Gym + HIMLoco 训练栈，用于复现历史结果和对照

| 任务 ID | 能力 | Actor 观测 |
|---------|------|-----------|
| `LainLab-OpenDoge-Flat` | 平地速度跟踪 | 48 |
| `LainLab-OpenDoge-Rough` | 粗糙地形速度跟踪 | 213 |
| `LainLab-OpenDoge-Getup` | 平地起身 | 48 |
| `LainLab-OpenDoge-Handstand` | 前腿倒立 | 48 |
| `LainLab-OpenDoge-Jump` | 原地跳跃 | 51 |
| `LainLab-OpenDoge-Skills-Flat` | walk / handstand / getup / jump 单策略多技能 | 57 |

> `LainLab-` 是历史任务前缀，为兼容已发布的 baseline 和 checkpoint 暂未改名。

内置 baseline 位于 `src/baseline/opendoge/{flat,rough,getup,skills}/`，每个条目带 `baseline.json`、`model.pt` 和 `policy.onnx`。另外提供 `src-workbench` 独立工作台（模型查看、策略选择、训练、ONNX 导出与 Viser 回放）和离线工具链（标定、采集、BC、DAgger、导出）。`mjlab` 分支不包含实机部署代码，导出的 ONNX 交给 `OpenDoge_deploy`。

### OpenDoge_deploy

非 ROS 的 C++ 实机部署运行时。ROS / ros2_control 链路已移除，避免 controller manager、topic queue 和 executor 给实机路径增加耦合。

```text
opendoge_deploy（单进程）
  → ONNX CPU 推理 @ 100 Hz
  → 目标位置保持 @ 200 Hz
  → EL05 q/dq/tau/kp/kd 运控帧 @ 控制环频率（当前 200 Hz）
  → SocketCAN can0 / can1 / can2 / can3
  → CHIWU 4×CAN 适配器
  → 12× EL05（每条 CAN 一条腿）
```

每条 CAN 总线带一条腿，ONNX 的 12 维输出按索引 1:1 对应电机 ID：

| CAN | 腿 | 电机 ID（hip / thigh / calf） |
|-----|----|------------------------------|
| can0 | 左前 FL | 1 / 2 / 3 |
| can1 | 右前 FR | 4 / 5 / 6 |
| can2 | 左后 RL | 7 / 8 / 9 |
| can3 | 右后 RR | 10 / 11 / 12 |

- **输入**：手柄写入的 `command.state`、IMU 写入的 `imu.state`，由 systemd 守护进程维护；也可用文件注入做 dry-run
- **安全**：电机故障、过温、反馈超时、CAN 异常、急停时自动进入阻尼；支持位置斜坡、启动偏差检查、CAN watchdog
- **策略**：默认 `policy/opendoge_flat.onnx`（48 维），旧 49 维 `opendoge_r5.onnx` 不再兼容
- **验证**：`sim2sim/deploy_mujoco.py` 复现 C++ 控制回路；`test/` 下有回归与硬件时序测试
- **工具**：`web_tools/` 提供可选的 Web 控制台；`start_robot.sh` 支持 `dry`、`damping`、`policy`、`low-gain`、`calibrate`、`verify`

### OpenDogeRobotics.github.io

浏览器内的策略仿真器，纯静态站点，可直接部署到 GitHub Pages：

- MuJoCo（WebAssembly）负责物理，ONNX Runtime Web 执行策略，Three.js 渲染
- 已接入平地速度、粗糙地形、起身、多技能（walk / handstand / getup）策略
- 支持摇杆/键盘指令、地形编辑器、外部推力扰动和实时监测
- 观测与动作链路按 mjlab 训练配置复刻；仓库内附 Python 参考实现用于校验

它是演示和快速对比工具，不作为训练验收标准；正式评估仍走 `OpenDoge_train` 的 MuJoCo/Viser 流程。

## 项目状态

截至 **2026-11**：

| 模块 | 状态 |
|------|------|
| 机械 V1.1 | ✅ 409 零件、总装、STEP/3MF、器件资料 |
| 机器人描述 | ✅ URDF/STL/MJCF/ROS1 包 |
| 训练主线 | ✅ mjlab 1.6、6 个任务、4 个 baseline、工作台 |
| Sim2Sim | ✅ 复现 C++ 控制回路 |
| 部署运行时 | ✅ 48 维契约、安全状态机、systemd、Web 控制台 |
| 硬件 bringup | ✅ CAN / 12 电机 / IMU / 手柄；零位与方向标定 |
| 实机行走 | 🟡 PD 站立通过，RL 行走仍在调试 |
| 浏览器仿真 | ✅ 已上线 |
| BOM / 装配文档 | ⬜ 整理中 |

实机已经完成 CAN、12 个 EL05、DM-IMU-L1 和手柄的 bringup，以及零位与方向标定；PD 站立可以保持。RL 行走还在处理高频振荡、CAN 反馈时序和 IMU 噪声等问题，相关现象、根因和修改都记录在部署仓库的上机文档里。

## 路线图

- [x] V1.1 机械结构与器件资料
- [x] 12-DoF URDF/STL/MJCF 与 RViz/Gazebo 支持
- [x] mjlab 训练主线：速度、起身、倒立、跳跃、多技能
- [x] 4 个可直接回放的 OpenDoge baseline
- [x] MuJoCo Sim2Sim 部署回路验证
- [x] 非 ROS C++ 实机运行时与安全状态机
- [x] 48 维训练/部署契约迁移
- [x] 浏览器 MuJoCo + ONNX 仿真器
- [ ] 实机稳定行走与速度跟踪
- [ ] 实机起身 / 倒立 / 跳跃
- [ ] 步态库（trot / walk / bound / pace）与切换
- [ ] 楼梯、斜坡、不平整地形
- [ ] 视觉/状态估计与自主导航
- [ ] 完整 BOM、装配教程与 v1.0 发布

## 安全提示

12 个 EL05 在关节侧可以输出 6–9 N·m，足以把 3D 打印结构别断。请把下面几条当成硬性流程：

1. 先 `dry`，再 `damping`，再悬挂/抬离地面做 `low-gain`，最后才跑 `policy`。
2. 上电前确认急停可用、关节限位和力矩限幅已配置、CAN watchdog 已开启。
3. 修改 `direction` / `offset` / 减速比后，先单电机、再单腿、最后整机。
4. 不要让机器人带着未验证的策略直接落地；仿真里站得住不等于实机站得住。

## 文档索引

| 文档 | 内容 |
|------|------|
| [硬件 README](https://github.com/OpenDogeRobotics/OpenDoge_hardware/blob/main/README.md) | CAD、器件资料与制造建议 |
| [描述包 README](https://github.com/OpenDogeRobotics/OpenDoge_description/blob/main/README.md) | URDF 结构、关节命名、RViz/Gazebo 用法 |
| [训练 README](https://github.com/OpenDogeRobotics/OpenDoge_train/blob/mjlab/README.md) | mjlab 安装、任务、baseline、工作台、多技能 |
| [部署 README](https://github.com/OpenDogeRobotics/OpenDoge_deploy/blob/main/README.md) | 构建、运行、配置、安全策略 |
| [部署调试与上机手册](https://github.com/OpenDogeRobotics/OpenDoge_deploy/blob/main/docs/调试与上机操作手册.md) | 上机流程、标定、排障 |
| [上机问题与代码修改记录](https://github.com/OpenDogeRobotics/OpenDoge_deploy/blob/main/docs/上机问题与代码修改记录.md) | 真实故障、根因与逐项修改 |
| [48 维契约迁移说明](https://github.com/OpenDogeRobotics/OpenDoge_deploy/blob/main/docs/lainlab_deploy_migration.md) | 49→48 维、符号映射、增益与动作缩放 |
| [多技能设计](https://github.com/OpenDogeRobotics/OpenDoge_train/blob/mjlab/docs/opendoge_multiskill.md) | 单策略多技能的观测、训练与验收 |
| [工作台文档](https://github.com/OpenDogeRobotics/OpenDoge_train/blob/mjlab/docs/workbench.md) | 工作台模块边界与前端开发 |
| [仿真器 README](https://github.com/OpenDogeRobotics/OpenDogeRobotics.github.io/blob/main/README.md) | 浏览器仿真器的策略接入与参考实现 |

## 致谢

OpenDoge 建立在大量开源工作之上：

- [mjlab](https://github.com/mujocolab/mjlab) — MuJoCo-Warp 训练框架
- [RSL-RL](https://github.com/leggedrobotics/rsl_rl) — PPO 实现基础
- [HIMLoco](https://github.com/InternRobotics/HIMLoco) — `isaacgym` 分支的训练框架来源
- [unitree_rl_mjlab](https://github.com/unitreerobotics/unitree_rl_mjlab) — 项目组织与任务划分参考
- [MuJoCo](https://github.com/google-deepmind/mujoco)、[ONNX Runtime](https://github.com/microsoft/onnxruntime)、[Three.js](https://threejs.org/)、ROS / Gazebo 社区

也感谢所有把四足机器人做得更便宜、更开放的开源项目。

## 许可

各子仓库独立授权：`OpenDoge_train`、`OpenDoge_deploy`、`OpenDogeRobotics.github.io` 使用 Apache-2.0，`OpenDoge_description` 使用 BSD；硬件 CAD 的使用请先阅读对应仓库说明。引用本项目内容时，请遵循来源仓库的许可证。
