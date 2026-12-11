# Papers & Technical Blogs

[← All resources](README.md) · [Suggest an entry](https://github.com/LambdaHumanoid/Awesome-UMI/issues/new/choose) · [Contribution guide](CONTRIBUTING.md#add-a-paper-or-technical-blog)

[Two-Finger Grippers](#two-finger-grippers) · [Dexterous Hands](#dexterous-hands) · [Whole-Body Manipulation](#whole-body-manipulation) · [Pre-UMI Works](#pre-umi-works)

<details>
<summary>Research topics</summary>

**Sensing and perception** &nbsp; ![Localization] ![SLAM] ![Visual Odometry] ![Pose Estimation] ![Multi-View Learning] ![Active Perception] ![Object Detection] ![Sensor Fusion] ![Audio-Visual Learning]

**Hardware and contact** &nbsp; ![Gripper Design] ![Exoskeletons] ![Haptics] ![Force Sensing] ![Force Control] ![Tactile Sensing] ![Compliant Control]

**Data and demonstrations** &nbsp; ![Data Collection] ![Datasets] ![Data Annotation] ![Data Curation] ![Data Augmentation] ![Motion Capture] ![Action Segmentation] ![Teleoperation] ![Augmented Reality]

**Planning and control** &nbsp; ![Motion Planning] ![Motion Generation] ![Motion Retargeting] ![Trajectory Optimization] ![Whole-Body Control] ![Feedback Control] ![Grasping] ![Bimanual Manipulation] ![Mobile Manipulation] ![Aerial Manipulation]

**Learning and evaluation** &nbsp; ![Imitation Learning] ![Behavior Cloning] ![Human-in-the-Loop] ![Diffusion Policy] ![In-Context Learning] ![Representation Learning] ![World Models] ![Cross-Embodiment Learning] ![Domain Adaptation] ![Generalization] ![Scaling Laws] ![Simulation] ![Benchmarking]

</details>

## Two-Finger Grippers

| Work | Research topics | Links |
| --- | --- | --- |
| **A Portable Data Collection System with Human Gaze toward Coarse-to-Fine Imitation Learning** (2026) — Aligns gaze and head pose with handheld gripper trajectories from onboard SLAM using a shared AprilTag calibration board. | ![Data Collection]<br>![SLAM] | [Paper](https://arxiv.org/abs/2612.12717) |
| **ActionCap** (2026) — Trains motion captioners on teleoperation logs and checks their descriptions against recorded actions on 1,000 FastUMI episodes. | ![Data Annotation]<br>![Benchmarking] | [Paper](https://arxiv.org/abs/2612.10647) |
| **Isaac 0.5** (2026) — Measures how scaling a fixed mix of general, egocentric and handheld UMI video changes the amount of teleoperation data needed to reach a target action loss. | ![Scaling Laws] | [Paper](https://arxiv.org/abs/2612.07098) · [Blog](https://www.perceptron.inc/blog/introducing-isaac-0-5)<br>[Code](https://github.com/perceptron-ai-inc/isaac) · [Weights](https://huggingface.co/PerceptronAI/Isaac-0.5) |
| **MXI-ReTac** (2026) — Decides when to keep, correct or replan an action sequence and tests the method on four real UMI tasks. | ![Tactile Sensing] | [Paper](https://arxiv.org/abs/2611.37034) |
| **SteerUMI** (2026) — Compares policy predictions with demonstrations in the cloud and sends disagreement feedback to handheld collectors. | ![Human-in-the-Loop] | [Paper](https://arxiv.org/abs/2611.35507)<br>[Project](https://qyrotech.github.io/steerumi-website/) |
| **Any2Act** (2026) — Translates prompts from UMI and other sources into the executing robot’s camera views and action space. | ![In-Context Learning] | [Paper](https://arxiv.org/abs/2611.32353)<br>[Project](https://any2act.github.io/) |
| **Tacinf** (2026) — Uses the same tactile gripper for handheld collection and deployment and benchmarks force-aware policies. | ![Tactile Sensing]<br>![Force Control] | [Paper](https://arxiv.org/abs/2611.29240)<br>[Project](https://tacinf.github.io/#tacumi-hardware)<br>[Data](https://huggingface.co/datasets/xiangxin0923/taco_pick_and_place_umi_current) |
| **HandUMI** (2026) — Captures bimanual demonstrations with hand-worn parallel jaws and retargets them to robot grippers. | ![Gripper Design]<br>![Motion Retargeting] | [Paper](https://arxiv.org/abs/2611.22146)<br>[Hardware](https://github.com/murobotics-ai/handumi-hw) · [Code](https://github.com/murobotics-ai/handumi-sw)<br>[Data & Models](https://huggingface.co/collections/murobotics/handumi-towel-folding) |
| **The Missing Integrator** (2026) — Tests how anchoring action chunks to measured or commanded poses changes the behavior of a frozen UMI policy on an imperfect arm. | ![Feedback Control] | [Paper](https://ywang760.github.io/papers/the-missing-integrator.pdf) |
| **Eucalyptus** (2026) — Redesigns the UMI mechanism for extended use and records interaction forces alongside RGB, jaw width and 6-DoF pose. | ![Force Sensing]<br>![Gripper Design] | [Paper](https://rai-inst.com/wp-content/uploads/2026/10/Eucalyptus_CoRL_WorkShop_Updated.pdf)<br>[Project](https://rai-inst.com/resources/workshop/eucalyptus-a-high-fidelity-multimodal-umi/) |
| **RUMI** (2026) — Displays robot reachability during collection and measures force after contact on a Robotiq-matched gripper. | ![Augmented Reality]<br>![Force Sensing] | [Paper](https://arxiv.org/abs/2611.15802) |
| **SWAM** (2026) — Studies how to combine general video, egocentric footage, UMI recordings and robot demonstrations for action prediction. | ![World Models] | [Paper](https://arxiv.org/abs/2611.12870)<br>[Project](https://char-lotte-xia.github.io/swam-official/)<br>[Code](https://github.com/shaaaaron/SWAM)<br>[Data](https://huggingface.co/datasets/FreDERicia/SWAM-Pretrain) |
| **Spatial-UMI-Dream** (2026) — Adds metric 3D supervision to a world action model trained on bimanual RGB-D demonstrations. | ![World Models] | [Paper](https://arxiv.org/abs/2611.07229)<br>[Project](https://weiduoyuan.com/spatial-umi-dream/)<br>[Code](https://github.com/Yewandou7/spatial_umi_dream) |
| **Soft-YUBI** (2026) — Studies how matching soft fingertips and camera views affects transfer from handheld pick-and-place demonstrations. | ![Gripper Design] | [Paper](https://arxiv.org/abs/2611.03779)<br>[Project](https://lute-corp.github.io/soft-yubi-site/)<br>[Code](https://github.com/lute-corp/soft-yubi)<br>[Data](https://huggingface.co/datasets/LuteCorp/soft-yubi-100h) |
| **AIRoA-0** (2026) — Transfers long-horizon bimanual skills from YUBI recordings to a robot in new locations. | ![Cross-Embodiment Learning]<br>![Generalization] | [Paper](https://arxiv.org/abs/2611.03815)<br>[Project](https://a-0.airoa.io/)<br>[Code](https://github.com/airoa-org/AIRoA-0) |
| **UMI-Live** (2026) — Tracks each hand with LiDAR and inertial sensing and synchronizes the streams for policy training. | ![SLAM]<br>![Bimanual Manipulation] | [Paper](https://arxiv.org/abs/2610.39385)<br>[Project](https://umi-live.github.io/)<br>[Code](https://github.com/AfterQuery-Research/umi-live)<br>[Data](https://huggingface.co/datasets/brandonyang/umi-live-dataset) |
| **OpenJaws** (2026) — Tracks a handheld gripper in stereo and benchmarks localization accuracy separately from policy performance. | ![Localization]<br>![Benchmarking] | [Paper](https://arxiv.org/abs/2610.36598)<br>[Project](https://open-jaws.github.io/) |
| **A Head Camera Is (Almost) All You Need** (2026) — Recovers gripper pose and opening from a head camera, printed glove markers and workspace references. | ![Pose Estimation] | [Paper](https://arxiv.org/abs/2610.27622)<br>[Hardware](https://github.com/YosubShin/yam-umi) |
| **TacClaw-Infinity** (2026) — Pairs language and end-effector trajectories with images and fingertip tactile signals from TacClaw. | ![Datasets]<br>![Tactile Sensing] | [Paper](https://arxiv.org/abs/2610.20320) |
| **FOMI** (2026) — Transmits resistance through mechanical linkages so the operator feels contact without a force sensor. | ![Haptics] | [Paper](https://arxiv.org/abs/2610.19839)<br>[Project](https://robbyant-research.github.io/FOMI/) |
| **YUBI-Real2Sim** (2026) — Tests whether Gaussian splatting can reproduce fisheye wrist observations accurately enough to evaluate YUBI policies. | ![Simulation]<br>![Benchmarking] | [Paper](https://arxiv.org/abs/2610.17521)<br>[Project](https://research.airoa.io/publications/yubi-real2sim/) |
| **Exocentric Head Views** (2026) — Tests when a head camera adds useful information beyond two wide-angle wrist cameras. | ![Multi-View Learning]<br>![Benchmarking] | [Paper](https://arxiv.org/abs/2610.14075) |
| **YUBI-STAG** (2026) — Labels which gripper acts, what it touches and how objects move in bimanual demonstrations. | ![Data Annotation] | [Paper](https://arxiv.org/abs/2610.09718) |
| **RoboPace** (2026) — Retimes a policy trained on YUBI data to move faster in free space and slow down near contact without changing its path. | ![Trajectory Optimization] | [Paper](https://arxiv.org/abs/2610.09696)<br>[Project](https://research.airoa.io/publications/robopace/) |
| **MILD** (2026) — Evaluates end-effector tracking on simulated and real sequences and introduces AprilVINS. | ![Localization]<br>![Benchmarking] | [Paper](https://arxiv.org/abs/2610.09857)<br>[Project](https://mild-web.github.io/)<br>[Code](https://github.com/Zjj587/MILD-AprilVINS) |
| **UMI-WM** (2026) — Predicts both wrist videos jointly from relative camera trajectories and gripper widths. | ![World Models] | [Paper](https://arxiv.org/abs/2610.23913)<br>[Project](https://www.lv-lab.org/umi-wm/) |
| **PolyUMI** (2026) — Records vision, touch and audio together and tests their use in robot manipulation. | ![Sensor Fusion]<br>![Data Collection] | [Paper](https://arxiv.org/abs/2609.29760)<br>[Project](https://polyumi-vista.github.io/)<br>[Code](https://github.com/polyumi/PolyUMI-platform) |
| **HIL-UMI** (2026) — Collects more demonstrations when policy and human trajectories disagree, then uses advantage-conditioned behavior cloning. | ![Human-in-the-Loop]<br>![Behavior Cloning] | [Paper](https://arxiv.org/abs/2609.20659)<br>[Project](https://hil-umi.github.io/) |
| **UMI-Bridge** (2026) — Uses action labels from UMI as a bridge between human videos and robot demonstrations. | ![Representation Learning] | [Paper](https://arxiv.org/abs/2609.18232)<br>[Project](https://umi-bridge.github.io/) |
| **XR-2** (2026) — Combines handheld UMI garment demonstrations with robot teleoperation data and studies how performance scales with expert demonstrations and DAgger corrections. | ![Scaling Laws]<br>![Human-in-the-Loop] | [Paper](https://arxiv.org/abs/2609.03591)<br>[Data](https://huggingface.co/datasets/challenge-2026/challenge_data) |
| **Zhenghao Fei · An Empirical Study of Robot Policies Trained on UMI-Style Data** (2026) — Compares ACT, SmolVLA and π0.5 on SROI V2 strawberry picking and examines how well offline errors predict robot performance. | ![Benchmarking]<br>![Imitation Learning] | [Blog](https://huggingface.co/blog/zfff/umi-models)<br>[Data](https://huggingface.co/datasets/zfff/sroiv2_strawberry_picking_lab_1459_occlusion) |
| **Koala Gripper** (2026) — Pairs handheld and motorized grippers to study how mechanics and sensing affect demonstration transfer. | ![Gripper Design] | [Paper](https://arxiv.org/abs/2608.20546)<br>[Blog](https://rai-inst.com/resources/blog/handheld-robotic-data-collection/) |
| **Generalist GEN-1.5** (2026) — Prompts a robot with a demonstration recorded on handheld grippers or on the robot itself. | ![In-Context Learning] | [Blog](https://generalistai.com/blog/gen-1.5) |
| **HiFi-UMI** (2026) — Combines head-mounted stereo tracking and hardware synchronization to recover relative gripper poses in a common frame. | ![SLAM]<br>![Bimanual Manipulation] | [Paper](https://arxiv.org/abs/2607.25895)<br>[Project](https://cloud.simpleai.tech/simple-world-lab/hifi-umi/)<br>[Data](https://huggingface.co/datasets/simple-world-lab/HiFi-UMI-2K) |
| **Pollen Robotics · Grabette** (2026) — Shows how to build a handheld gripper and turn recordings into robot training datasets. | ![Data Collection] | [Blog](https://huggingface.co/blog/grabette)<br>[Code](https://github.com/pollen-robotics/grabette) |
| **Generalist · Towards Machines with a Thousand Hands** (2026) — Explores how changing two-finger gripper geometry, materials and attachments diversifies contact during data collection. | ![Gripper Design] | [Blog](https://generalistai.com/blog/towards-machines-with-a-thousand-hands) |
| **Behavior Prompting Policy (BPP)** (2026) — Uses the iPhUMI handheld interface to demonstrate a new task to a policy at test time. | ![In-Context Learning] | [Paper](https://arxiv.org/abs/2606.30457)<br>[Project](https://behavior-prompting.github.io/)<br>[Code](https://github.com/real-stanford/behavior_prompting)<br>[Hardware](https://github.com/real-stanford/iPhUMI) |
| **Bridging Handheld and Teleoperated Supervision** (2026) — Tests when measured motion is a poor action label and adds teleoperated segments for contact-sensitive phases. | ![Imitation Learning]<br>![Teleoperation] | [Paper](https://arxiv.org/abs/2606.26603)<br>[Project](https://nperi-rai.github.io/bridge-project/) |
| **EgoGuide** (2026) — Guides collection online and uses head-view context to resolve ambiguities in wrist images. | ![Multi-View Learning]<br>![Data Collection] | [Paper](https://arxiv.org/abs/2606.14665)<br>[Project](https://silicx.github.io/EgoGuide/) |
| **EmbodiSteer** (2026) — Guides diffusion sampling in joint space to avoid collisions when deploying one UMI policy on different arms. | ![Motion Planning] | [Paper](https://arxiv.org/abs/2606.12965)<br>[Project](https://frankwang67.github.io/EmbodiSteer-Page) |
| **UMI-Bench 1.0** (2026) — Standardizes real-robot tests of UMI policies, including the timing of observation and execution. | ![Benchmarking] | [Paper](https://arxiv.org/abs/2606.10382) |
| **YUBI** (2026) — Aligns the operator’s fingers with a two-digit gripper for bimanual demonstration collection. | ![Gripper Design]<br>![Bimanual Manipulation] | [Paper](https://arxiv.org/abs/2606.10244)<br>[Project](https://yubi.airoa.io/)<br>[Code](https://github.com/airoa-org/yubi-sw)<br>[Hardware](https://github.com/toyota/yubi-hw) |
| **AetheRock** (2026) — Records pressure at the operator’s fingers and tactile images at the gripper tips on an arm-worn device. | ![Force Sensing]<br>![Tactile Sensing] | [Paper](https://arxiv.org/abs/2606.09777)<br>[Project](https://lihongcs.github.io/aetherock/index.html)<br>[Code](https://github.com/lihongcs/AetheRock)<br>[Data](https://huggingface.co/datasets/lihong-cs/aetherock) |
| **VISTA** (2026) — Adapts vision models to fisheye wrist views and filters demonstrations for collisions and robot motion limits. | ![Data Curation] | [Paper](https://arxiv.org/abs/2606.04708)<br>[Project](https://tele-umi-vista.github.io/)<br>[Code](https://github.com/TeleHuman/umi-vista)<br>[Data](https://huggingface.co/datasets/TeleEmbodied/VISTA-UMI-5K) · [VQA](https://huggingface.co/datasets/TeleEmbodied/UMI-VQA-8M) |
| **UMI-3D** (2026) — Synchronizes cameras and LiDAR to improve trajectory estimates while retaining an image-based policy. | ![SLAM]<br>![Sensor Fusion] | [Paper](https://arxiv.org/abs/2604.14089)<br>[Project](https://umi-3d.github.io/)<br>[Hardware](https://github.com/Physical-Intelligence-Laboratory/UMI-3D-Hardware) |
| **XRZero-G0** (2026) — Combines VR, an overhead view and paired grippers to study demonstration collection and data mixing. | ![Data Collection] | [Paper](https://arxiv.org/abs/2604.13001)<br>[Data](https://huggingface.co/datasets/x-square-robot/XRZero-G0-3K) |
| **OmniUMI** (2026) — Uses coupled grippers to distinguish the operator’s intended closure, actual jaw motion and external contact forces. | ![Haptics]<br>![Force Sensing] | [Paper](https://arxiv.org/abs/2604.10647)<br>[Project](https://baai-aether.github.io/OmniUMI/) |
| **TAMEn** (2026) — Pairs a wearable interface with feasibility checks during demonstration and tactile feedback for collecting corrections. | ![Data Collection]<br>![Tactile Sensing] | [Paper](https://arxiv.org/abs/2604.07335) |
| **UMI-Underwater** (2026) — Transfers grasp affordances learned from handheld demonstrations on land to underwater scenes using depth. | ![Domain Adaptation] | [Paper](https://arxiv.org/abs/2603.27012)<br>[Project](https://umi-under-water.github.io/)<br>[Code](https://github.com/umi-under-water/UMI_underwater) |
| **Influence of Gripper Design** (2026) — Compares two gripper load distributions with bare hands on a bandage-opening task. | ![Gripper Design]<br>![Benchmarking] | [Paper](https://arxiv.org/abs/2603.17189) |
| **FeasibleCap** (2026) — Gives demonstrators real-time feedback on whether the target robot can execute their movements. | ![Motion Planning] | [Paper](https://arxiv.org/abs/2603.07580) |
| **RoboPocket** (2026) — Overlays predicted trajectories on a phone camera view so people can find failure cases and record new demonstrations. | ![Augmented Reality]<br>![Human-in-the-Loop] | [Paper](https://arxiv.org/abs/2603.05504)<br>[Project](https://robo-pocket.github.io/) |
| **Label-UMI** (2026) — Automatically labels objects during handheld collection and conditions a diffusion policy on bounding boxes. | ![Object Detection] | [Paper](https://arxiv.org/abs/2602.11885) |
| **RDT2** (2026) — Trains on over 10,000 hours of UMI demonstrations to transfer manipulation policies across robots. | ![Cross-Embodiment Learning] | [Paper](https://arxiv.org/abs/2602.03310)<br>[Project](https://rdt-robotics.github.io/rdt2/)<br>[Code](https://github.com/thu-ml/RDT2) |
| **TouchGuide** (2026) — Uses a contact model trained on TacUMI demonstrations to refine visually predicted actions at inference time. | ![Sensor Fusion]<br>![Tactile Sensing] | [Paper](https://arxiv.org/abs/2601.20239)<br>[Project](https://martelzhang.github.io/touchguide/)<br>[Code](https://github.com/martelzhang/TouchGuide) |
| **TacUMI** (2026) — Combines tactile, force and pose signals to segment contact-rich demonstrations into task phases. | ![Tactile Sensing]<br>![Action Segmentation] | [Paper](https://arxiv.org/abs/2601.14550)<br>[Project](https://tac-umi.github.io/TacUMI/) |
| **UMI-FT** (2026) — Measures a six-axis wrench at each finger alongside RGB, depth and pose for compliant manipulation. | ![Force Sensing]<br>![Compliant Control] | [Paper](https://arxiv.org/abs/2601.09988)<br>[Project](https://umi-ft.github.io/)<br>[Code](https://github.com/real-stanford/UMI-FT) |
| **TacThru-UMI** (2025) — Uses a see-through sensor to observe the scene and measure contact deformation simultaneously. | ![Tactile Sensing] | [Paper](https://arxiv.org/abs/2512.09851)<br>[Code](https://github.com/YuyangLee/TacThru) · [Data](https://huggingface.co/datasets/aidenli/tacthru_umi_tasks) |
| **Hoi!** (2025) — Records the same objects under four capture setups, including bare hands, UMI and a force-sensing gripper. | ![Datasets] | [Paper](https://arxiv.org/abs/2512.04884)<br>[Project](https://hoi-dataset.ethz.ch/)<br>[Code](https://github.com/timengelbracht/hoi-dataset-tools) |
| **UMIGen** (2025) — Generates new egocentric point-cloud demonstrations while accounting for which surfaces the wrist camera can see. | ![Data Augmentation] | [Paper](https://arxiv.org/abs/2511.09302) |
| **ViTaMIn-B** (2025) — Tracks both hands with VR controllers and represents compliant sensor deformation as point clouds. | ![Tactile Sensing]<br>![Bimanual Manipulation] | [Paper](https://arxiv.org/abs/2511.05858)<br>[Project](https://chuanyune.github.io/ViTaMIn-B_page/)<br>[Code](https://github.com/chuanyune/ViTaMIn-B_code)<br>[Data](https://huggingface.co/datasets/chuanyune/ViTaMIn-B_data_and_ckpt/tree/main) |
| **FARM** (2025) — Infers force targets from GelSight readings and executes them on a gripper matching the handheld device. | ![Force Control]<br>![Tactile Sensing] | [Paper](https://arxiv.org/abs/2510.13324)<br>[Project](https://tactile-farm.github.io/) |
| **FastUMI-100K** (2025) — Provides over 100,000 multimodal FastUMI trajectories across household tasks and environments. | ![Datasets] | [Paper](https://arxiv.org/abs/2510.08022)<br>[Data](https://huggingface.co/datasets/IPEC-COMMUNITY/FastUMI_100k_lerobot) |
| **ActiveUMI** (2025) — Records deliberate head movements alongside bimanual demonstrations so the robot can learn where to look. | ![Active Perception] | [Paper](https://arxiv.org/abs/2510.01607)<br>[Project](https://activeumi.github.io/) |
| **ManipForce** (2025) — Fuses high-rate force and torque readings with slower RGB observations in a diffusion policy. | ![Force Sensing]<br>![Sensor Fusion] | [Paper](https://arxiv.org/abs/2509.19047)<br>[Project](https://sites.google.com/view/manipforce/) |
| **MV-UMI** (2025) — Adds an external view to wrist images for subtasks that require a wider view of the scene. | ![Multi-View Learning] | [Paper](https://arxiv.org/abs/2509.18757)<br>[Project](https://mv-umi.github.io/) |
| **exUMI** (2025) — Combines AR tracking, a jaw encoder and modular tactile sensors with automatic calibration. | ![Tactile Sensing]<br>![Motion Capture] | [Paper](https://arxiv.org/abs/2509.14688)<br>[Project](https://silicx.github.io/exUMI/)<br>[Code](https://github.com/silicx/exUMI) |
| **Touch in the Wild** (2025) — Learns paired visual and tactile representations from portable gripper demonstrations for fine manipulation. | ![Tactile Sensing]<br>![Representation Learning] | [Paper](https://arxiv.org/abs/2507.15062)<br>[Project](https://binghao-huang.github.io/touch_in_the_wild/)<br>[Code](https://github.com/YolandaXinyueZhu/touch_in_the_wild)<br>[Data](https://huggingface.co/datasets/binghaohuang-robot/touch_in_the_wild-dataset) |
| **RwoR** (2025) — Uses 200 paired human-hand and UMI gripper demonstrations to train a diffusion model that converts wrist videos into gripper views for policy learning. | ![Domain Adaptation]<br>![Imitation Learning] | [Paper](https://arxiv.org/abs/2507.03930)<br>[Project](https://rwor.github.io/) |
| **Agricultural UMI** (2025) — Adapts UMI to agricultural fieldwork by segmenting long recordings and improving pose tracking. | ![Data Collection]<br>![Pose Estimation] | [Paper](https://arxiv.org/abs/2506.09494) |
| **FreeTacMan** (2025) — Fits a gripper with vision-based tactile sensors directly onto the demonstrator’s fingers. | ![Tactile Sensing] | [Paper](https://arxiv.org/abs/2506.01941)<br>[Project](https://opendrivelab.com/FreeTacMan)<br>[Code](https://github.com/OpenDriveLab/FreeTacMan)<br>[Data](https://huggingface.co/datasets/OpenDriveLab/FreeTacMan) |
| **CLAMP** (2025) — Instruments a reacher so non-experts can collect multimodal haptic data during everyday activities. | ![Haptics]<br>![Data Collection] | [Paper](https://arxiv.org/abs/2505.21495)<br>[Project](https://emprise.cs.cornell.edu/clamp/)<br>[Code](https://github.com/empriselab/CLAMP) · [Data](https://doi.org/10.7910/DVN/HNS2Z4) |
| **ViTaMIn** (2025) — Records synchronized images and touch signals with a handheld gripper for contact-rich tasks. | ![Tactile Sensing] | [Paper](https://arxiv.org/abs/2504.06156)<br>[Project](https://chuanyune.github.io/ViTaMIn_page/) |
| **Imitation Learning with Precisely Labeled Human Demonstrations** (2025) — Segments a distinctively colored gripper and fits its pose with RANSAC and ICP to label human demonstrations. | ![Pose Estimation] | [Paper](https://arxiv.org/abs/2504.13803) |
| **SROI** (2025) — Combines a modular handheld tool and a stereo camera to record demonstrations in strawberry fields. | ![Data Collection] | [Paper](https://arxiv.org/abs/2501.16717) |
| **LEGATO** (2024) — Uses a handheld gripper to define common observations and actions for robots with different kinematics. | ![Cross-Embodiment Learning] | [Paper](https://arxiv.org/abs/2411.03682)<br>[Project](https://ut-hcrl.github.io/LEGATO/)<br>[Code](https://github.com/UT-HCRL/LEGATO) |
| **Data Scaling Laws** (2024) — Varies environments, objects and demonstrations independently to measure which forms of data diversity improve generalization. | ![Scaling Laws]<br>![Generalization] | [Paper](https://arxiv.org/abs/2410.18647)<br>[Project](https://data-scaling-laws.github.io/)<br>[Code](https://github.com/Fanqi-Lin/Data-Scaling-Laws)<br>[Data](https://huggingface.co/datasets/Fanqi-Lin/Processed-Task-Dataset) |
| **FastUMI** (2024) — Decouples the handheld recorder from the target robot while keeping the camera view consistent across platforms. | ![Data Collection] | [Paper](https://arxiv.org/abs/2409.19499)<br>[Code](https://github.com/zxzm-zak/FastUMI_Data)<br>[Data](https://huggingface.co/datasets/IPEC-COMMUNITY/FastUMI-Data) |
| **Robot Utility Models** (2024) — Trains reusable manipulation skills on handheld demonstrations from multiple homes and tests them in unseen environments. | ![Generalization] | [Paper](https://arxiv.org/abs/2409.05865)<br>[Project](https://robotutilitymodels.com/)<br>[Code](https://github.com/haritheja-e/robot-utility-models) |
| **ManiWAV** (2024) — Records sound at the gripper so a policy can hear contact events that are hard to see. | ![Audio-Visual Learning] | [Paper](https://arxiv.org/abs/2406.19464)<br>[Project](https://maniwav.github.io/)<br>[Code](https://github.com/real-stanford/maniwav)<br>[Data](https://real.stanford.edu/maniwav/data/) |
| **Universal Manipulation Interface (UMI)** (2024) — Transfers handheld gripper demonstrations to robots using relative actions and latency matching. | ![Imitation Learning] | [Paper](https://arxiv.org/abs/2402.10329)<br>[Project](https://umi-gripper.github.io/)<br>[Code](https://github.com/real-stanford/universal_manipulation_interface)<br>[Data](https://real.stanford.edu/umi/data/zarr_datasets/) |

## Dexterous Hands

| Work | Research topics | Links |
| --- | --- | --- |
| **EXOperation** (2026) — Operators wear the robot hand and guide a gravity-compensated arm, recording 11 finger and seven arm joint angles for direct replay. | ![Data Collection]<br>![Imitation Learning] | [Paper](https://arxiv.org/abs/2612.02910) |
| **WinDEX** (2026) — Reconstructs metric 3D hand motion from egocentric stereo video for offline learning and live teleoperation. | ![Pose Estimation]<br>![Motion Capture] | [Paper](https://arxiv.org/abs/2611.21143)<br>[Project](https://fruitrabbit.github.io/WinDEX/) |
| **Proception · Pro-0** (2026) — Uses touch to refine demonstrated hand poses before training an RGB-only policy for ProHand. | ![Tactile Sensing]<br>![Motion Retargeting] | [Blog](https://www.proception.ai/research/pro-0) |
| **NVIDIA GR00T 2** (2026) — Evaluates transfer from DexUMI to a dexterous hand and from handheld UMI to a YAM robot. | ![Cross-Embodiment Learning] | [Whitepaper](https://research.nvidia.com/labs/gear/gr00t-2/) |
| **CIMI** (2026) — Shares contact surfaces and fingertip views across hands and prioritizes contact alignment during retargeting. | ![Motion Retargeting] | [Paper](https://arxiv.org/abs/2610.41028)<br>[Project](https://nus-lins-lab.github.io/CIMIWeb/)<br>[Code](https://github.com/ariszxxu/CIMI) |
| **DEX-PHD** (2026) — Puts a robot hand on a portable device with continuous finger control and synchronized multimodal recording. | ![Data Collection] | [Paper](https://arxiv.org/abs/2610.35462) |
| **DexPort** (2026) — Records both commanded and measured joints on the same robot hand used for collection and deployment. | ![Data Collection] | [Paper](https://arxiv.org/abs/2610.32969)<br>[Project](https://amberxie88.github.io/dexport/)<br>[Code](https://github.com/amazon-far/dexport) |
| **From Wearable Interfaces to Dexterous Policies** (2026) — Compares how two DexUMI exoskeleton designs change demonstrations and tactile observations under a shared command interface. | ![Benchmarking]<br>![Exoskeletons] | [Paper](https://arxiv.org/abs/2610.08870) |
| **Origami Robotics · A Million Hours of What?** (2026) — Describes how S1 gloves record finger joint angles and contact pressure and how grasps transfer across hand geometries. | ![Tactile Sensing]<br>![Motion Retargeting] | [Blog](https://www.origami-robotics.com/blog/a-million-hours-of-what) |
| **SEED-UMI** (2026) — Uses the same exoskeleton on human and robot hands to align joint readings and wrist views during grasping. | ![Motion Retargeting] | [Paper](https://arxiv.org/abs/2609.11753)<br>[Project](https://tengbo-yu.github.io/SEED-UMI/) |
| **ART-Glove** (2026) — Uses an articulated glove to capture finger motion and contact during dexterous demonstrations. | ![Tactile Sensing]<br>![Motion Capture] | [Paper](https://arxiv.org/abs/2606.16370) |
| **RealDexUMI** (2026) — Uses the same dexterous hand module, in-hand cameras and fingertip sensors for demonstration and deployment. | ![Tactile Sensing]<br>![Data Collection] | [Paper](https://arxiv.org/abs/2606.06033)<br>[Project](https://research.beingbeyond.com/realdexumi) |
| **DexViTac** (2026) — Synchronizes first-person video, dense touch signals, wrist poses and finger kinematics. | ![Tactile Sensing]<br>![Motion Capture] | [Paper](https://arxiv.org/abs/2603.17851)<br>[Project](https://xitong-c.github.io/DexViTac/)<br>[Data](https://huggingface.co/datasets/xitong-c/DexViTac_Dataset) |
| **DexEXO** (2026) — Fits multiple hand sizes and matches the deployed hand’s appearance so policies can use raw wrist images. | ![Exoskeletons] | [Paper](https://arxiv.org/abs/2603.17323)<br>[Project](https://dexexo-research.github.io/) |
| **WHED** (2026) — Allows the operator’s thumb to move within the coupling while mapping its motion to the robot thumb. | ![Exoskeletons] | [Paper](https://arxiv.org/abs/2602.17908) |
| **World In Your Hands** (2025) — Pairs a wearable capture kit with automatic motion labels for over 1,000 hours of hand-object interactions. | ![Motion Capture]<br>![Datasets] | [Paper](https://arxiv.org/abs/2512.24310)<br>[Project](https://wiyh.tars-ai.com/)<br>[Code](https://github.com/tars-robotics/World-In-Your-Hands) · [Data](https://huggingface.co/datasets/tars-robotics/WIYH) |
| **DEXOP** (2025) — Mechanically couples human fingers to a passive robot hand so the demonstrator feels contact directly. | ![Data Collection]<br>![Haptics] | [Paper](https://arxiv.org/abs/2509.04441)<br>[Project](https://dex-op.github.io/) |
| **DexUMI** (2025) — Constrains human finger motion with an exoskeleton and edits wrist images to match the target robot hand. | ![Motion Retargeting]<br>![Exoskeletons] | [Paper](https://arxiv.org/abs/2505.21864)<br>[Project](https://dex-umi.github.io/)<br>[Code](https://github.com/real-stanford/DexUMI)<br>[Hardware](https://dex-umi.github.io/tutorial/hardware.html) · [Data](https://huggingface.co/datasets/real-stanford/DexUMI) |
| **DexWild** (2025) — Co-trains on human hand interactions recorded in the wild and robot demonstrations. | ![Imitation Learning]<br>![Generalization] | [Paper](https://arxiv.org/abs/2505.07813)<br>[Project](https://dexwild.github.io)<br>[Code](https://github.com/dexwild/dexwild) · [Training](https://github.com/dexwild/dexwild-training)<br>[Data](https://huggingface.co/datasets/boardd/dexwild-dataset) |
| **DexCap** (2024) — Combines portable hand tracking with DexIL to train dexterous policies from human motion. | ![Motion Capture]<br>![Imitation Learning] | [Paper](https://arxiv.org/abs/2403.07788)<br>[Project](https://dex-cap.github.io/)<br>[Code](https://github.com/j96w/DexCap)<br>[Data](https://huggingface.co/datasets/chenwangj/DexCap-Data) |

## Whole-Body Manipulation

| Work | Research topics | Links |
| --- | --- | --- |
| **Swim-out-of-Sim** (2026) — Trains a diffusion policy on handheld demonstrations on land and a controller in simulation to steer an underwater vehicle with a fixed gripper. | ![Whole-Body Control]<br>![Diffusion Policy] | [Paper](https://arxiv.org/abs/2612.09232) |
| **HALO** (2026) — Records coordinated base and arm motions as operators push a passive platform and physically guide two robot arms. | ![Mobile Manipulation] | [Paper](https://arxiv.org/abs/2611.16439)<br>[Project](https://robbyant-research.github.io/Lingbot-ALOHA/) |
| **Pixel-UMI** (2026) — Uses reconstructed scene geometry to generate collision-aware joint and base targets, then compensates for execution delay. | ![Motion Planning]<br>![Motion Retargeting] | [Paper](https://arxiv.org/abs/2611.03647)<br>[Project](https://pixel-robot.com/pixel-umi/) |
| **Pixel** (2026) — Unifies teleoperation and robot-free demonstrations on a wheeled humanoid with compliant grippers. | ![Mobile Manipulation]<br>![Whole-Body Control] | [Paper](https://arxiv.org/abs/2611.03648)<br>[Project](https://pixel-robot.com/pixel/) |
| **PanTact** (2026) — Records contacts beyond the hands so a humanoid can use its forearms and knees for support and manipulation. | ![Tactile Sensing]<br>![Whole-Body Control] | [Paper](https://arxiv.org/abs/2610.12558)<br>[Project](https://pantact.github.io/) |
| **Workhorse** (2026) — Trains a planner and a whole-body tracker with separate perturbations that model each other’s execution errors. | ![Data Augmentation]<br>![Whole-Body Control] | [Paper](https://arxiv.org/abs/2610.09117)<br>[Project](https://hybridrobotics.github.io/workhorse/) |
| **VOMMI** (2026) — Reconstructs trajectories from portable RGB recordings and conditions a mobile policy on visual motion at runtime. | ![Mobile Manipulation]<br>![Visual Odometry] | [Paper](https://arxiv.org/abs/2610.08220) |
| **Whole-Body UMI** (2026) — Trains a motion generator on separate motion-capture data to turn a UMI policy’s two hand paths into whole-body motion. | ![Motion Generation] | [Paper](https://arxiv.org/abs/2609.22829) |
| **KIWI** (2026) — Uses opposite lenses of a 360° camera to film manipulation and localize both hands in a shared map. | ![Localization]<br>![Motion Capture] | [Paper](https://arxiv.org/abs/2609.22809)<br>[Project](https://lingfeng.moe/KIWI/)<br>[Code](https://github.com/TToTMooN/KIWI_software)<br>[Hardware](https://github.com/TToTMooN/KIWI_hardware) |
| **Dyna-2.1** (2026) — Maps human demonstrations and robot commands to shared whole-body targets on a wheeled mobile manipulator. | ![Whole-Body Control] | [Report](https://www.dyna.co/dyna-2.1) |
| **Sunday ACT-2** (2026) — Tests whether reliability improvements on in-house robots carry over to unfamiliar homes. | ![Generalization] | [Blog](https://www.sunday.ai/blog/act-2-preview) |
| **Mixture of Frames Policy** (2026) — Fuses action predictions across coordinate frames and evaluates them on bimanual mobile tasks with HoMMI. | ![Bimanual Manipulation]<br>![Diffusion Policy] | [Paper](https://arxiv.org/abs/2607.11884)<br>[Project](https://mofpo.github.io/)<br>[Code](https://github.com/pointW/mofpo) |
| **OpenHLM** (2026) — Compares humanoid teleoperation interfaces and co-trains on HuMI demonstrations converted to joint actions. | ![Whole-Body Control]<br>![Teleoperation] | [Paper](https://arxiv.org/abs/2606.22174)<br>[Project](https://openhlm-project.github.io/)<br>[Code](https://github.com/OpenHLM-project/OpenHLM)<br>[Data](https://huggingface.co/datasets/OpenHLM/OpenHLM-data) |
| **HALOMI** (2026) — Tracks head and hand trajectories together so a walking humanoid can actively choose its view. | ![Active Perception]<br>![Whole-Body Control] | [Paper](https://arxiv.org/abs/2606.18772)<br>[Project](https://halomi-humanoid.github.io/) |
| **WT-UMI** (2026) — Learns from teleoperation how to correct demonstrated pose targets using contact forces and tactile feedback. | ![Force Control]<br>![Tactile Sensing] | [Paper](https://arxiv.org/abs/2606.13232)<br>[Project](https://wt-umi.github.io/WTUMI/)<br>[Hardware](https://github.com/wt-umi/WTUMI-Hardware) |
| **Mobile UMI** (2026) — Separates base motion from hand motion relative to the torso and aligns chest and wrist views. | ![Mobile Manipulation] | [Paper](https://arxiv.org/abs/2605.20894) |
| **BifrostUMI** (2026) — Combines sparse body tracking and handheld grippers to retarget demonstrations to a humanoid. | ![Motion Retargeting] | [Paper](https://arxiv.org/abs/2605.03452)<br>[Project](https://baai-aether.github.io/BifrostUMI/) |
| **HoMMI** (2026) — Learns hand and gaze targets from human demonstrations and coordinates the base and arms to follow them. | ![Mobile Manipulation] | [Paper](https://arxiv.org/abs/2603.03243)<br>[Project](https://hommi-robot.github.io/)<br>[Code](https://github.com/xxm19/hommi) |
| **HuMI** (2026) — Records pelvis, foot and hand motion for a humanoid to learn tasks such as kneeling and tossing. | ![Whole-Body Control] | [Paper](https://arxiv.org/abs/2602.06643)<br>[Project](https://humanoid-manipulation-interface.github.io/) |
| **Sunday ACT-1** (2025) — Maps Skill Capture Glove recordings to Memo’s actions and camera views for household tasks. | ![Motion Retargeting] | [Blog](https://www.sunday.ai/blog/no-robot-data) |
| **EgoMI** (2025) — Retargets synchronized head and hand trajectories and uses visual memory as the viewpoint changes. | ![Active Perception]<br>![Motion Retargeting] | [Paper](https://arxiv.org/abs/2511.00153)<br>[Project](https://egocentric-manipulation-interface.github.io/) |
| **UMI-on-Air** (2025) — Adapts policies learned from handheld UMI demonstrations to the motion constraints of a flying manipulator. | ![Aerial Manipulation] | [Paper](https://arxiv.org/abs/2510.02614)<br>[Project](https://umi-on-air.github.io/)<br>[Code](https://github.com/LeCAR-Lab/UMI-on-Air)<br>[Checkpoints](https://huggingface.co/LeCAR-Lab/umi-on-air_checkpoints) |
| **UMI on Legs** (2024) — Uses a whole-body controller to track a UMI policy’s end-effector targets on a quadruped. | ![Mobile Manipulation]<br>![Whole-Body Control] | [Paper](https://arxiv.org/abs/2407.10353)<br>[Project](https://umi-on-legs.github.io/)<br>[Code](https://github.com/real-stanford/umi-on-legs)<br>[Data](https://real.stanford.edu/umi-on-legs/wbc/data.zip) · [Checkpoints](https://real.stanford.edu/umi-on-legs/wbc/checkpoints.zip) |

## Pre-UMI Works

These handheld teaching tools predate [UMI (2024)](https://arxiv.org/abs/2402.10329). [Section II-C of the UMI paper](https://arxiv.org/html/2402.10329v1#S2.SS3) discusses the challenge of tracking gripper motion accurately enough for dynamic and bimanual tasks.

| Work | Research topics | Links |
| --- | --- | --- |
| **Dobb·E** (2023) — Pairs an iPhone with a reacher to collect demonstrations in homes and adapt a robot to new tasks. | ![Imitation Learning] | [Paper](https://arxiv.org/abs/2311.16098)<br>[Project](https://dobb-e.com/)<br>[Code](https://github.com/notmahi/dobb-e) |
| **On Hand-Held Grippers and the Morphological Gap in Human Manipulation Demonstration** (2023) — Uses head-mounted video to compare how people perform the same tasks with bare hands and hand-operated parallel grippers. | ![Gripper Design]<br>![Data Collection] | [Paper](https://arxiv.org/abs/2311.01832) |
| **Scalable, Intuitive Human to Robot Skill Transfer with Wearable Human Machine Interfaces** (2023) — Tracks wearable robot grippers and hands with markers and transfers their grasp states for writing and drawing tasks. | ![Motion Capture]<br>![Data Collection] | [Paper](https://ieeexplore.ieee.org/document/10341661/)<br>[Project](https://www.ricardovgodoy.com/publication/2023-iros-2) |
| **FISH** (2023) — Refines an imitation policy with a learned residual and tests door opening using demonstrations collected with a phone-equipped reacher. | ![Imitation Learning] | [Paper](https://arxiv.org/abs/2303.01497)<br>[Project](https://fast-imitation.github.io/)<br>[Code](https://github.com/siddhanthaldar/FISH) · [Data](https://github.com/NYU-robot-learning/door-opening-data) |
| **VINN** (2021) — Retrieves actions from visually similar demonstration frames and tests door opening with data recorded using an iPhone mounted on a reacher. | ![Representation Learning]<br>![Imitation Learning] | [Paper](https://arxiv.org/abs/2112.01511)<br>[Project](https://jyopari.github.io/VINN/)<br>[Code](https://github.com/jyopari/VINN/tree/main) · [Data](https://github.com/NYU-robot-learning/door-opening-data) |
| **Manipulator-Independent Representations for Visual Imitation** (2021) — Tests whether a simulated agent can imitate object movements from videos of people using a pick-up stick or their bare hands. | ![Representation Learning]<br>![Imitation Learning] | [Paper](https://arxiv.org/abs/2103.09016) |
| **Visual Imitation Made Easy** (2020) — Uses the same reacher on the human and robot sides and extracts actions from demonstration videos. | ![Imitation Learning] | [Paper](https://arxiv.org/abs/2008.04899) |
| **Grasping in the Wild** (2019) — Learns closed-loop 6-DoF grasps from demonstrations recorded with a low-cost handheld device. | ![Grasping] | [Paper](https://arxiv.org/abs/1912.04344) |
| **Characterizing Input Methods for Human-to-Robot Demonstrations** (2019) — Introduces instrumented tongs and compares ways to demonstrate manipulation tasks for two-finger robot grippers. | ![Gripper Design]<br>![Data Collection] | [Paper](https://graphics.cs.wisc.edu/Papers/2019/PSMG19/psmg19.pdf) |

[Localization]: https://img.shields.io/badge/Localization-1D659D
[Benchmarking]: https://img.shields.io/badge/Benchmarking-546576
[Human-in-the-Loop]: https://img.shields.io/badge/Human--in--the--Loop-7543A1
[Behavior Cloning]: https://img.shields.io/badge/Behavior_Cloning-964377
[Motion Retargeting]: https://img.shields.io/badge/Motion_Retargeting-00786C
[Motion Generation]: https://img.shields.io/badge/Motion_Generation-3561AC
[Generalization]: https://img.shields.io/badge/Generalization-49722E
[SLAM]: https://img.shields.io/badge/SLAM-00786C
[Visual Odometry]: https://img.shields.io/badge/Visual_Odometry-7543A1
[Pose Estimation]: https://img.shields.io/badge/Pose_Estimation-964377
[Multi-View Learning]: https://img.shields.io/badge/Multi--View_Learning-B35618
[Active Perception]: https://img.shields.io/badge/Active_Perception-3561AC
[Object Detection]: https://img.shields.io/badge/Object_Detection-49722E
[Sensor Fusion]: https://img.shields.io/badge/Sensor_Fusion-546576
[Audio-Visual Learning]: https://img.shields.io/badge/Audio--Visual_Learning-036D82
[Gripper Design]: https://img.shields.io/badge/Gripper_Design-7543A1
[Exoskeletons]: https://img.shields.io/badge/Exoskeletons-964377
[Haptics]: https://img.shields.io/badge/Haptics-B35618
[Force Sensing]: https://img.shields.io/badge/Force_Sensing-3561AC
[Force Control]: https://img.shields.io/badge/Force_Control-49722E
[Tactile Sensing]: https://img.shields.io/badge/Tactile_Sensing-546576
[Compliant Control]: https://img.shields.io/badge/Compliant_Control-036D82
[Data Collection]: https://img.shields.io/badge/Data_Collection-B35618
[Datasets]: https://img.shields.io/badge/Datasets-3561AC
[Data Annotation]: https://img.shields.io/badge/Data_Annotation-49722E
[Data Curation]: https://img.shields.io/badge/Data_Curation-546576
[Data Augmentation]: https://img.shields.io/badge/Data_Augmentation-036D82
[Motion Capture]: https://img.shields.io/badge/Motion_Capture-884D27
[Action Segmentation]: https://img.shields.io/badge/Action_Segmentation-60409D
[Teleoperation]: https://img.shields.io/badge/Teleoperation-9B3752
[Augmented Reality]: https://img.shields.io/badge/Augmented_Reality-16664A
[Motion Planning]: https://img.shields.io/badge/Motion_Planning-49722E
[Trajectory Optimization]: https://img.shields.io/badge/Trajectory_Optimization-884D27
[Whole-Body Control]: https://img.shields.io/badge/Whole--Body_Control-60409D
[Feedback Control]: https://img.shields.io/badge/Feedback_Control-9B3752
[Grasping]: https://img.shields.io/badge/Grasping-16664A
[Bimanual Manipulation]: https://img.shields.io/badge/Bimanual_Manipulation-1D659D
[Mobile Manipulation]: https://img.shields.io/badge/Mobile_Manipulation-00786C
[Aerial Manipulation]: https://img.shields.io/badge/Aerial_Manipulation-7543A1
[Imitation Learning]: https://img.shields.io/badge/Imitation_Learning-036D82
[Diffusion Policy]: https://img.shields.io/badge/Diffusion_Policy-9B3752
[In-Context Learning]: https://img.shields.io/badge/In--Context_Learning-16664A
[Representation Learning]: https://img.shields.io/badge/Representation_Learning-1D659D
[World Models]: https://img.shields.io/badge/World_Models-00786C
[Cross-Embodiment Learning]: https://img.shields.io/badge/Cross--Embodiment_Learning-7543A1
[Domain Adaptation]: https://img.shields.io/badge/Domain_Adaptation-964377
[Scaling Laws]: https://img.shields.io/badge/Scaling_Laws-3561AC
[Simulation]: https://img.shields.io/badge/Simulation-49722E
