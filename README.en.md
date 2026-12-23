[简体中文](https://github.com/chengshu228/awesome-robotics-ee-opensource/blob/main/README.md)　|　[**English**](https://github.com/chengshu228/awesome-robotics-ee-opensource/blob/main/README.en.md)

# Open-source robotics, embedded systems and AI

This fork indexes **130 projects** from the Chinese-language and Chinese-led open-source community. Each entry links to the original project and credits the developer or team listed in the [YF Robotics Lab directory](https://github.com/yfrobotics/awesome-robotics-ee-opensource). The summaries describe the projects as listed in the upstream snapshot of July 4, 2026.

[Robots](#1-robots) · [Embedded systems](#2-embedded-systems) · [Architecture and operating systems](#3-architecture-and-operating-systems) · [Machine learning](#4-machine-learning)

[Wide-screen directory](https://automaticdai.github.io/awesome-robotics-ee-opensource/) · [Suggest a project](https://github.com/yfrobotics/awesome-robotics-ee-opensource/issues) · [Lab blog](https://yfrobotics.github.io/) · [Bilibili](https://space.bilibili.com/493264461) · [Zhihu](https://www.zhihu.com/column/yfworld) · [YouTube](https://www.youtube.com/@yfrobotics) · [Instagram](https://www.instagram.com/yfrobotics/)

## 1. Robots

[Embodied AI](#11-embodied-ai-and-vlas) · [Legged robots](#12-humanoids-and-legged-robots) · [Manipulation](#13-manipulation-and-grasping) · [Drones](#14-aerial-robots) · [Driving](#15-autonomous-driving) · [SLAM](#16-slam-and-state-estimation) · [Simulation](#17-simulation-datasets-and-teleoperation) · [SDKs](#18-sdks-tools-and-maker-projects)

### 1.1 Embodied AI and VLAs

| Project | Creator or team | Source | Focus |
| --- | --- | --- | --- |
| XR-1 | Beijing Humanoid Robot Innovation Center | [GitHub](https://github.com/Open-X-Humanoid/XR-1) | Cross-platform vision-language-action model with RoboMIND 2.0 data and ArtVIP assets. |
| DexVLA | Joint research team | [GitHub](https://github.com/juruobenruo/DexVLA) | Qwen2-VL-based control for single arms, dual arms and dexterous hands. |
| ManiFoundation | NUS/Tsinghua University | [GitHub](https://github.com/NUS-LinS-Lab/ManiFM) | Contact synthesis for manipulating rigid, articulated and deformable objects. |
| Robotics Diffusion Transformer | Tsinghua University | [GitHub](https://github.com/thu-ml/RoboticsDiffusionTransformer) | Diffusion Transformer for bimanual manipulation across robot platforms. |
| RoboBrain 2.5 | Beijing Academy of AI (FlagOpen)/Peking University | [GitHub](https://github.com/FlagOpen/RoboBrain2.5) | 3D spatial reasoning, depth-aware coordinate prediction and temporal modeling. |
| WholebodyVLA | Shanghai AI Laboratory (OpenDriveLab) | [GitHub](https://github.com/OpenDriveLab/WholebodyVLA) | A shared latent space for whole-body humanoid locomotion and manipulation. |
| X-VLA | 2toinf and collaborators | [GitHub](https://github.com/2toinf/X-VLA) | Soft prompts for transferring VLA policies across robot embodiments. |
| WALL-OSS | X Square Robot | [GitHub](https://github.com/X-Square-Robot/wall-x) | Training and inference framework for the WALL family of embodied models. |
| Galaxea G0 / GalaxeaVLA | Galaxea AI | [GitHub](https://github.com/OpenGalaxea/GalaxeaVLA) | Dual-system G0 and G0.5 models with over 500 hours of real-world data. |
| GraspVLA | Galbot & Peking University (PKU-EPIC) | [GitHub](https://github.com/PKU-EPIC/GraspVLA) | Grasping model pretrained on the billion-frame SynGrasp-1B synthetic dataset. |
| InternVLA-M1 | InternRobotics | [GitHub](https://github.com/InternRobotics/InternVLA-M1) | Qwen2.5-VL framework coupling spatial grounding with action prediction. |
| DexGraspVLA | PsiBot (PsiBot) & Peking University | [GitHub](https://github.com/Psi-Robot/DexGraspVLA) | A vision-language planner and a diffusion controller for dexterous grasping. |
| MiMo-Embodied | Xiaomi MiMo | [GitHub](https://github.com/XiaomiMiMo/MiMo-Embodied) | A shared foundation model for autonomous driving and robotic tasks. |
| RynnVLA-001 | Alibaba DAMO Academy | [GitHub](https://github.com/alibaba-damo-academy/RynnVLA-001) | Video pretraining and first-person human demonstrations for robot arms. |

### 1.2 Humanoids and legged robots

| Project | Creator or team | Source | Focus |
| --- | --- | --- | --- |
| AgiBot X1 | AgibotTech | [Inference](https://github.com/AgibotTech/agibot_x1_infer) \| [Training](https://github.com/AgibotTech/agibot_x1_train) \| [Hardware](https://github.com/AgibotTech/agibot_x1_hardware) | Humanoid inference, reinforcement learning and hardware resources. |
| OpenLoong | Shanghai Humanoid Robotics Innovation Center / OpenAtom Foundation | [GitHub](https://github.com/loongOpen) | Humanoid hardware, training and dynamics control with MPC and whole-body control. |
| Fourier N1 | FFTAI | [GitHub](https://github.com/FFTAI) | Hardware designs, parts list and assembly guide for a humanoid platform. |
| EngineAI Humanoid | EngineAI | [GitHub](https://github.com/engineai-robotics/engineai_humanoid) | Locomotion algorithms for SA01 and PM01 bipeds. |
| Booster Gym | Booster Robotics | [GitHub](https://github.com/BoosterRobotics) | End-to-end reinforcement learning for Booster T1 and K1 humanoids. |
| Unitree Qmini | Unitree | [GitHub](https://github.com/unitreerobotics/Qmini) | Biped hardware, bill of materials, assembly instructions and RoboTamer4Qmini. |
| Roboto Origin | RoboParty | [GitHub](https://github.com/Roboparty/roboto_origin) | Biped mechanics, electronics, training and ROS 2 deployment. |
| OpenCat | Petoi | [GitHub](https://github.com/PetoiCamp/OpenCat) | An open quadruped robotics platform. |
| Xiaomi CyberDog | Xiaomi | [GitHub](https://github.com/MiRoboticsLab/cyberdog_ros2) | Quadruped robot software and hardware resources. |
| unitree_rl_gym | Unitree | [GitHub](https://github.com/unitreerobotics/unitree_rl_gym) | Isaac Gym reinforcement learning for Unitree quadrupeds and humanoids. |
| unitree_rl_lab | Unitree | [IsaacLab](https://github.com/unitreerobotics/unitree_rl_lab) \| [MuJoCo](https://github.com/unitreerobotics/unitree_rl_mjlab) | Robot policy development with Isaac Lab and MuJoCo. |
| Humanoid-Gym | University consortium (RoboterAX and collaborators) | [GitHub](https://github.com/roboterax/humanoid-gym) | Isaac Gym training for humanoid policies with zero-shot hardware transfer. |
| DreamWaQ | yusongmin1 (Harbin Engineering University) | [GitHub](https://github.com/yusongmin1/Dreamwaq) | Reinforcement learning for wheeled-legged robots using implicit terrain estimation. [Resource 1](https://arxiv.org/abs/2301.10602) · [Resource 2](https://dreamwaqpp.github.io/) |

### 1.3 Manipulation and grasping

| Project | Creator or team | Source | Focus |
| --- | --- | --- | --- |
| ManiSkill | haosulab (Hillbot) | [GitHub](https://github.com/haosulab/ManiSkill) | GPU-parallel manipulation simulation and benchmarks built on SAPIEN. |
| AnyGrasp | Shanghai AI Laboratory | [GitHub](https://github.com/graspnet/anygrasp_sdk) | Six-degree-of-freedom grasp pose estimation for diverse objects. |
| vlm_arm | TommyZihao | [GitHub](https://github.com/TommyZihao/vlm_arm) | Multimodal language model interfaces for robot arms. |
| AgileX Cobot Magic | AgileX | [GitHub](https://github.com/agilexrobotics) | Mobile ALOHA-style dual-arm platform with PiPER manipulators. |
| RoboTwin | HKU / Shanghai AI Lab / AgileX (Tianxing Chen and collaborators) | [GitHub](https://github.com/RoboTwin-Platform/RoboTwin) | Bimanual data generation and evaluation with domain randomization and over 50 tasks. |

### 1.4 Aerial robots

| Project | Creator or team | Source | Focus |
| --- | --- | --- | --- |
| Prometheus | amov-lab | [GitHub](https://github.com/amov-lab/Prometheus) | Drone software for object detection, SLAM navigation and formation control. |
| EGO-Planner | Zhejiang University FAST Lab | [GitHub](https://github.com/ZJU-FAST-Lab/ego-planner) | Gradient-guided local trajectory planning for drones. |
| XTDrone | robin-shaun | [GitHub](https://github.com/robin-shaun/XTDrone) | PX4, ROS and Gazebo simulation for individual drones and swarms. |
| ZJU FAST drone | Zhejiang University FAST Lab | [GitHub](https://github.com/ZJU-FAST-Lab/Fast-Drone-250) | Hardware and software for a 250 mm autonomous drone. |
| HKUST aerial robotics | HKUST | [GitHub](https://github.com/HKUST-Aerial-Robotics/FIESTA) | Incremental Euclidean distance fields for online motion planning. |
| DJI Tello SDK | DJI | [GitHub](https://github.com/dji-sdk/Tello-Python) | Python interfaces for drone control and image processing. |

### 1.5 Autonomous driving

| Project | Creator or team | Source | Focus |
| --- | --- | --- | --- |
| Apollo | Baidu | [GitHub](https://github.com/ApolloAuto/apollo) | Baidu’s autonomous driving software platform. |
| UniAD | OpenDriveLab (Shanghai AI Laboratory) | [GitHub](https://github.com/OpenDriveLab/UniAD) | A planning-oriented framework integrating perception, prediction and driving decisions. |
| BEVFormer | Shanghai AI Laboratory/Nanjing University | [GitHub](https://github.com/fundamentalvision/BEVFormer) | Camera-based bird’s-eye-view features for 3D detection and semantic mapping. |
| DiffusionDrive | HUST & Horizon Robotics (hustvl) | [GitHub](https://github.com/hustvl/DiffusionDrive) | Truncated diffusion policies for real-time end-to-end driving. |

### 1.6 SLAM and state estimation

| Project | Creator or team | Source | Focus |
| --- | --- | --- | --- |
| Visual SLAM in 14 Lectures | Xiang Gao | [GitHub](https://github.com/gaoxiang12/slambook2) | Chinese-language introduction to visual SLAM with companion code. |
| VINS-Mono | HKUST | [GitHub](https://github.com/HKUST-Aerial-Robotics/VINS-Mono) | Monocular visual-inertial state estimation. |
| VINS-Fusion | HKUST | [GitHub](https://github.com/HKUST-Aerial-Robotics/VINS-Fusion) | Optimization-based estimation with monocular or stereo cameras and an IMU. |
| LIO-SAM | TixiaoShan | [GitHub](https://github.com/TixiaoShan/LIO-SAM) | Tightly coupled lidar-inertial odometry with smoothing and mapping. |
| FAST-LIO | HKU MARS Lab | [GitHub](https://github.com/hku-mars/FAST_LIO) | Efficient lidar-inertial odometry from HKU’s MARS Lab. |
| FAST-LIVO2 | HKU MARS Lab | [GitHub](https://github.com/hku-mars/FAST-LIVO2) | Direct, tightly coupled lidar, inertial and visual odometry. |
| R3LIVE | HKU MARS Lab | [GitHub](https://github.com/hku-mars/r3live) | Real-time lidar-inertial-visual estimation and RGB mapping. |
| MYNT EYE | MYNTAI | [GitHub](https://github.com/slightech/MYNT-EYE-S-SDK) | Stereo cameras and software for vision and SLAM. |
| Unitree 4D LiDAR SLAM | Unitree | [GitHub](https://github.com/unitreerobotics/point_lio_unilidar) | Point-LIO adapted for the Unitree L1 point cloud and built-in IMU. |

### 1.7 Simulation, datasets and teleoperation

| Project | Creator or team | Source | Focus |
| --- | --- | --- | --- |
| Genesis | Yuanming Hu and collaborators (CMU) | [GitHub](https://github.com/Genesis-Embodied-AI/Genesis) | Multi-material physics simulation for robotics and embodied AI. |
| AgiBot World | OpenDriveLab (Shanghai AI Laboratory) | [GitHub](https://github.com/OpenDriveLab/AgiBot-World) | A large-scale platform and dataset for manipulation research. |
| EmbodiedGen | Horizon RoboticsHorizon Robotics | [GitHub](https://github.com/HorizonRobotics/EmbodiedGen) | Generate simulation-ready 3D assets and scenes from text and images. |
| Unitree MuJoCo | Unitree | [GitHub](https://github.com/unitreerobotics/unitree_mujoco) | Robot simulation with SDK2, MJCF models and terrain tools. |
| Unitree Isaac Lab | Unitree | [GitHub](https://github.com/unitreerobotics/unitree_sim_isaaclab) | Collect and replay robot data and validate models in simulation. |
| Open-TeleVision | University consortium | [GitHub](https://github.com/OpenTeleVision/TeleVision) | First-person immersive teleoperation of dexterous dual arms using VR. |
| Unitree XR | Unitree | [GitHub](https://github.com/unitreerobotics/xr_teleoperate) | Headset-based teleoperation of H1 and G1 humanoids. |
| OpenWBT | Galbot & Tsinghua University | [GitHub](https://github.com/GalaxyGeneralRobotics/OpenWBT) | Whole-body control of Unitree G1 and H1 robots using Apple Vision Pro. |

### 1.8 SDKs, tools and maker projects

| Project | Creator or team | Source | Focus |
| --- | --- | --- | --- |
| Unitree SDK2 | Unitree | [C++](https://github.com/unitreerobotics/unitree_sdk2) \| [Python](https://github.com/unitreerobotics/unitree_sdk2_python) | Cyclone DDS interfaces for Unitree robots in C++ and Python. |
| Unitree quadruped ROS | Unitree | [GitHub](https://github.com/unitreerobotics/unitree_ros) | ROS drivers for Unitree quadrupeds. |
| Unitree ROS 2 | Unitree | [GitHub](https://github.com/unitreerobotics/unitree_ros2) | ROS 2 interfaces for Go2 and B2 aligned with SDK2. |
| Unitree control tutorials | Unitree | [GitHub](https://github.com/unitreerobotics/unitree_guide) | Introductory quadruped control examples. |
| Dummy Robot | peng-zhihui | [GitHub](https://github.com/peng-zhihui/Dummy-Robot) | A compact maker-built robotic arm. [Resource 1](https://www.bilibili.com/video/BV12341117rG) |
| MiniRover | peng-zhihui | [GitHub](https://github.com/peng-zhihui/MiniRover-Hardware) | Design files for a DIY Mars rover. |
| X-Bot | peng-zhihui | [GitHub](https://github.com/peng-zhihui/X-Bot) | CoreXY writing robot. |
| ONE-Robot | peng-zhihui | [GitHub](https://github.com/peng-zhihui/ONE-Robot) | An STM32 and IMU-based self-balancing unicycle. |
| ElectronBot | peng-zhihui | [Project page](https://github.com/peng-zhihui/ElectronBot) | A miniature desktop robot. |
| Rubik’s Cube robot | Power Old Boy | [Project page](http://www.diy-robots.com/?page_id=46) | A LEGO-based cube solver. |
| XLeRobot | Gaotian Wang (Rice University) | [GitHub](https://github.com/Vector-Wangel/XLeRobot) | A low-cost dual-arm mobile platform with LeRobot support, printable parts and simulation. |
| Raspberry Pi visual tracking | YF Robotics Lab | [GitHub](https://github.com/automaticdai/rpi-object-detection) | Webcam-based object detection and tracking. |
| RoboWiki | YF Robotics Lab | [GitHub](https://github.com/yfrobotics/robowiki) | A collaborative Chinese-language robotics encyclopedia. |
| Awesome Robotics Foundation Models | robotics-survey | [GitHub](https://github.com/robotics-survey/Awesome-Robotics-Foundation-Models) | Research papers and projects covering RT-1, RT-2, OpenVLA and related work. |
| awesome-3dcv-papers-daily | 3D Vision Workshop | [GitHub](https://github.com/qxiaofan/awesome-3dcv-papers-daily) | Reading list for 3D vision, SLAM, point clouds, grasping and reconstruction. |

## 2. Embedded systems

| Project | Creator or team | Source | Focus |
| --- | --- | --- | --- |
| PocketLCD | peng-zhihui | [GitHub](https://github.com/peng-zhihui/PocketLCD) | Portable display with an integrated power bank. [Resource 1](https://www.bilibili.com/video/BV17D4y1X7AT) |
| L-ink NFC card | peng-zhihui | [GitHub](https://github.com/peng-zhihui/L-ink_Card) | An e-paper NFC card built with STM32L051 and ST25DV. |
| Laser projection keyboard | CSK |  | Two-part guide to building a low-cost virtual keyboard. [Resource 1](http://www.csksoft.net/blog/post/lowcost.laserkbd_part1.html) · [Resource 2](http://www.csksoft.net/blog/post/lowcost.laserkbd_part2.html) |
| 3D laser scanner | CSK | [Google Code](https://code.google.com/archive/p/rp-3d-scanner/) | A two-part DIY laser ranging and 3D scanning project. [Resource 1](http://www.csksoft.net/blog/post/lowcost_3d_laser_ranger_1.html) · [Resource 2](http://www.csksoft.net/blog/post/lowcost_3d_laser_ranger_2.html) |
| NixieClock | Blanboom | [GitHub](https://github.com/blanboom/NixieClock) | A Bluetooth 4.0 Nixie tube clock. |
| 3D8 LED cube | aGuegu | [Project page](http://aguegu.net/?page_id=99) | An LED light cube based on an 8 × 8 array. |
| Gameduino 2/3 | ExCamera / YF Robotics Lab | [Gameduino 2 (KS)](https://www.kickstarter.com/projects/2084212109/gameduino-2-this-time-its-personal?ref=discovery&term=Gameduino) \| [Gameduino 3 (KS)](https://www.kickstarter.com/projects/2084212109/gameduino-3?ref=discovery&term=Gameduino) | Arduino graphics and gaming expansion boards. [Resource 1](http://excamera.com/files/gd2book_cn.pdf) |
| Yaoji | YF Robotics Lab | [GitHub](https://github.com/automaticdai/arduino-yaoji) | An augmented-reality electronic plant built during a 48-hour maker event. |
| YF Smart Home | YF Robotics Lab | [GitHub](https://github.com/yfrobotics/yf-home-iot) | Experiments with home automation and connected devices. |
| Raspberry Pi weather station | YF Robotics Lab | [GitHub](https://github.com/automaticdai/rpi-environmental-sensing) | Environmental sensing for temperature and humidity. |
| ESP32 development boards | Espressif | [GitHub](https://github.com/espressif/esp-idf) | Espressif development framework and connected-home examples. |
| LicheeRV | Sipeed | [GitHub](https://github.com/sipeed/LicheeRV-Nano-Build) | Build tools and development resources for the LicheeRV Nano. |
| MaixPy | Sipeed | [GitHub](https://github.com/sipeed/MaixPy) | MicroPython on RISC-V devices including the K210 and K230. |

## 3. Architecture and operating systems

| Project | Creator or team | Source | Focus |
| --- | --- | --- | --- |
| XiangShan | ICT, CAS | [GitHub](https://github.com/OpenXiangShan/XiangShan) | High-performance open RISC-V processor. |
| RT-Thread | Bernard Xiong | [GitHub](https://github.com/RT-Thread/rt-thread) | Community-developed real-time operating system for connected devices. |
| TencentOS Tiny | Tencent | [GitHub](https://github.com/Tencent/TencentOS-tiny) | A lightweight operating system for IoT endpoints. |
| AimRT | AimRT | [GitHub](https://github.com/AimRT/AimRT) | Runtime framework for modular robotics applications. |
| OpenHarmony | Huawei / OpenAtom Foundation | [Gitee](https://gitee.com/openharmony) | Distributed operating system spanning embedded and mobile devices. |

## 4. Machine learning

| Project | Creator or team | Source | Focus |
| --- | --- | --- | --- |
| UnifoLM world model | Unitree | [GitHub](https://github.com/unitreerobotics/unifolm-world-model-action) | World-model and action architecture for learning across robot embodiments. |
| UnifoLM VLA | Unitree | [GitHub](https://github.com/unitreerobotics/unifolm-vla) | Vision-language-action model for general humanoid manipulation. |
| unitree_IL_lerobot | Unitree | [GitHub](https://github.com/unitreerobotics/unitree_IL_lerobot) | LeRobot-based imitation learning for G1 dual-arm and dexterous-hand data. |
| DeepSeek | DeepSeek-AI | [DeepSeek-V3](https://github.com/deepseek-ai/DeepSeek-V3) \| [DeepSeek-R1](https://github.com/deepseek-ai/DeepSeek-R1) | Language models for natural language processing and reasoning. |
| PaddleOCR | Baidu | [GitHub](https://github.com/PaddlePaddle/PaddleOCR) | Multilingual text detection, recognition and document layout analysis. |
| ncnn | Tencent | [GitHub](https://github.com/Tencent/ncnn) | Neural network inference optimized for mobile and embedded devices. |
| MNN | Alibaba | [GitHub](https://github.com/alibaba/MNN) | Lightweight inference across mobile and edge hardware backends. |
| MiniCPM-o | OpenBMB | [GitHub](https://github.com/OpenBMB/MiniCPM-o) | Multimodal interaction spanning images, speech and text. |
| YOLOX | Megvii | [GitHub](https://github.com/Megvii-BaseDetection/YOLOX) | Anchor-free object detection in the YOLO family. |
| InternVL | Shanghai AI Laboratory | [GitHub](https://github.com/OpenGVLab/InternVL) | Image understanding and multimodal reasoning. |
| Yi | 01.AI | [GitHub](https://github.com/01-ai/Yi) | Bilingual Chinese and English language models. |
| CogVLM2 | Zhipu AI | [GitHub](https://github.com/THUDM/CogVLM2) | Multimodal models for vision-language understanding. |
| Step1X-Edit | StepFun (StepFun) | [GitHub](https://github.com/stepfun-ai/Step1X-Edit) | Image editing guided by natural language. |
| Apache TVM | Tianqi Chen | [GitHub](https://github.com/apache/tvm) | Compiler stack targeting CPUs, GPUs and machine learning accelerators. |
| MXNet | Mu Li | [GitHub](https://github.com/apache/incubator-mxnet) | Deep learning framework with C++, Python and R interfaces. |
| Caffe2 | Yangqing Jia | [GitHub](https://github.com/facebookarchive/caffe2) | Deep learning framework subsequently integrated into PyTorch. |
| PaddlePaddle | Baidu | [GitHub](https://github.com/PaddlePaddle/Paddle) | Deep learning framework and ecosystem developed by Baidu. |
| DeepVision | peng-zhihui | [GitHub](https://github.com/peng-zhihui/DeepVision) | Rapid evaluation of computer vision algorithms on mobile devices. |
| MMDetection | SenseTime | [GitHub](https://github.com/open-mmlab/mmdetection) | Object detection toolbox and benchmarking suite. |
| ChatGLM | Zhipu AI | [GitHub](https://github.com/THUDM/ChatGLM-6B) | Conversational models for Chinese and English. |
| Qwen | Alibaba Cloud | [GitHub](https://github.com/QwenLM/Qwen) | Language model family from Alibaba Cloud. |
| Baichuan | Baichuan AI | [GitHub](https://github.com/baichuan-inc/Baichuan2) | Language models developed by Baichuan AI. |
| InternLM | Shanghai AI Laboratory | [GitHub](https://github.com/InternLM/InternLM) | Language models from Shanghai AI Laboratory. |
| Qwen2-VL | Alibaba Cloud | [GitHub](https://github.com/QwenLM/Qwen2-VL) | Vision-language models used in VLA development. |
| Wan2.1 | Alibaba | [GitHub](https://github.com/Wan-Video/Wan2.1) | Video generation from text prompts. |
| HunyuanVideo | Tencent | [GitHub](https://github.com/Tencent-Hunyuan/HunyuanVideo) | High-resolution video generation from text and images. |
| ControlNet | Lvmin Zhang | [GitHub](https://github.com/lllyasviel/ControlNet) | Condition diffusion models on pose, depth, edges and other signals. |
| AnimateDiff | Yuwei Guo and collaborators | [GitHub](https://github.com/guoyww/AnimateDiff) | Motion modules for animating images with existing diffusion models. |
| CogVideoX | Zhipu AI/Tsinghua University | [GitHub](https://github.com/THUDM/CogVideo) | Text-to-video and image-to-video generation. |
| Janus | DeepSeek | [GitHub](https://github.com/deepseek-ai/Janus) | Separate visual encoders for multimodal understanding and generation. |
| Grounding DINO | IDEA Research | [GitHub](https://github.com/IDEA-Research/GroundingDINO) | Open-set object detection from natural-language descriptions. |
| FunASR | Alibaba DAMO Academy | [GitHub](https://github.com/modelscope/FunASR) | Speech recognition, punctuation restoration and speaker diarization. |
| ChatTTS | 2noise | [GitHub](https://github.com/2noise/ChatTTS) | Conversational Chinese and English speech synthesis with prosody control. |
| Kimi K2 | Moonshot AI | [GitHub](https://github.com/MoonshotAI/Kimi-K2) | Mixture-of-experts language model for coding and agent tasks. |
| MiniMax-M2 | MiniMax | [GitHub](https://github.com/MiniMax-AI/MiniMax-M2) | Sparse mixture-of-experts model with 10 billion active parameters. |
| GLM-4.6V | Zhipu AI (Z.ai) | [GitHub](https://github.com/zai-org/GLM-V) | Multimodal models for visual reasoning and reinforcement learning. |
| Hunyuan3D-2.1 | Tencent Hunyuan | [GitHub](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1) | Image-to-3D asset generation with physically based materials. |
| HunyuanWorld | Tencent Hunyuan | [GitHub](https://github.com/Tencent-Hunyuan/HunyuanWorld-1.0) | Interactive 3D worlds generated from text or images. |

Maintained upstream by [YF Robotics Lab](https://yfrobotics.github.io/). Contributions and corrections are welcome through the [original project](https://github.com/yfrobotics/awesome-robotics-ee-opensource).
