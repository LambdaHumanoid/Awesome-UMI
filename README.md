# Awesome UMI

<div align="center">

  A curated collection of resources for the Universal Manipulation Interface (UMI) and related approaches to teaching robots from human demonstrations.

  [**Papers & Technical Blogs**](PAPERS.md) | [**UMI Project**](https://umi-gripper.github.io/) | [**Contribute**](CONTRIBUTING.md) | [**LambdaHumanoid**](https://github.com/LambdaHumanoid)

</div>

## Papers & Technical Blogs

Compare human demonstrations (top) with robot rollouts (bottom). Images link to demos, names to papers.

| [Two-Finger Grippers](PAPERS.md#two-finger-grippers) | [Dexterous Hands](PAPERS.md#dexterous-hands) | [Whole-Body Manipulation](PAPERS.md#whole-body-manipulation) |
| :---: | :---: | :---: |
| [<img src="assets/gallery/umi-live-demo.jpg" width="280" alt="A person holds two UMI-Live grippers over a matchbox">](https://umi-live.github.io/) | [<img src="assets/gallery/dexport-demo.jpg" width="280" alt="A person guides the DexPort hand to place objects on a plate">](https://amberxie88.github.io/dexport/) | [<img src="assets/gallery/pixel-umi-demo.jpg" width="280" alt="A person demonstrates handling a tennis ball canister with Pixel-UMI">](https://pixel-robot.com/pixel-umi/) |
| [<img src="assets/gallery/umi-live-robot.jpg" width="280" alt="Robot grippers manipulate the match and box">](https://umi-live.github.io/) | [<img src="assets/gallery/dexport-robot.jpg" width="280" alt="The robot hand places an object on the plate">](https://amberxie88.github.io/dexport/) | [<img src="assets/gallery/pixel-umi-robot.jpg" width="280" alt="The Pixel robot reaches for the canister">](https://pixel-robot.com/pixel-umi/) |
| **[UMI-Live](https://arxiv.org/abs/2610.39385)** | **[DexPort](https://arxiv.org/abs/2610.32969)** | **[Pixel-UMI](https://arxiv.org/abs/2611.03647)** |

[Browse all papers and technical blogs](PAPERS.md) · [Original UMI paper](https://arxiv.org/abs/2402.10329) · [Pre-UMI works](PAPERS.md#pre-umi-works)

## Contents

- [Hardware & Data Collection](#hardware--data-collection)
- [Datasets & Checkpoints](#datasets--checkpoints)
  - [Large-scale datasets](#large-scale-datasets) · [Wearable hand and body tracking](#wearable-hand-and-body-tracking)
  - [Competition datasets](#competition-datasets) · [Task datasets and samples](#task-datasets-and-samples)
  - [Tactile datasets](#tactile-datasets) · [Original UMI data and checkpoints](#original-umi-data-and-checkpoints)
- [Implementations](#implementations)
- [Tools & Utilities](#tools--utilities)
- [Learning Resources](#learning-resources)
  - [Related reading](#related-reading)
- [Credits](#credits)

## Hardware & Data Collection

- [UMI build and collection guides](https://umi-gripper.github.io/#four) — Hardware plans, 3D printing and assembly videos, and instructions for recording demonstrations.
- [iPhUMI](https://github.com/real-stanford/iPhUMI) — Mount an iPhone on each gripper and optionally add a third for head tracking. The [setup guide](https://github.com/real-stanford/iPhUMI/blob/main/docs/usage.md) covers shared coordinates, jaw calibration and Zarr export.
- [PrintTac](https://inception3d.github.io/PrintTac/) — Build magnetic fingertips with a printed flexure and replaceable contact tip. The [print files](https://github.com/Inception3D/PrintTac/tree/main/guide/prints) cover the fingers and mounts. The guide lists board firmware and some mechanical specifications as pending.
- [Aero UMI](https://chestnut.bot/aero-umi.html) — Matches Aero Hand joint geometry and synchronizes finger motion with tactile measurements.
- [TriMI](https://trimi-hand.github.io/) — A four-finger interface for direct demonstration, haptic teleoperation and robot execution.
- [NVIDIA GEAR UMI](https://research.nvidia.com/labs/gear/hardware-prototypes/GEAR_UMI/hardware.html) — Build a two-finger recorder with the parts list, printed components and assembly guide.
- [NVIDIA GEAR DexUMI](https://research.nvidia.com/labs/gear/hardware-prototypes/GEAR_DexUMI/index.html) — Build and calibrate a wearable interface for dexterous hands.
- [XHAND1 Pro-U](https://github.com/roboterax/xhand1-pro-u) — RobotEra provides left and right hand models for DexUMI, including URDFs and meshes. Each hand has 16 actuated joints and four coupled joints.
- [Xense XTac-UMI G1](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/en/) — Set up the handheld grippers and headset, calibrate the sensors and check the recordings. [Robot models](https://github.com/XenseRobotics-AI/xtac-umi-description) cover the handheld and arm-mounted grippers.
- [Sunday Skill Capture Glove](https://www.sunday.ai/technology) — See how the glove and Memo’s hand share sensing and contact geometry.
- [Orbbec Robot-Free Data Collection](https://www.orbbec.com/robot-free-data-collection/) — Compare head-mounted, wrist-mounted and handheld recording hardware.
- [Actuated UMI Gripper](https://github.com/actuated-umi/actuated-umi-gripper) — Build a motorized UMI gripper with a Dynamixel servo. Both revisions have printable parts and [STEP assemblies](https://github.com/actuated-umi/actuated-umi-gripper/tree/main/assembly).
- [EgoUMI](https://github.com/ravikola02/egoumi) — Build a passive pinch gripper and track one or both grippers using ArUco markers in head-camera video.
- [SROI V2](https://agroboticsresearch.github.io/sroi_v2/) — Build a parallel gripper with a RealSense D405 for strawberry picking. [CAD and parts](https://github.com/AgRoboticsResearch/sroi_v2_hardware) · [Recorder](https://github.com/AgRoboticsResearch/sroi_rasp_system) · [Processing](https://github.com/AgRoboticsResearch/sroi_dataprocess)
- [WAKE UMI Gripper](https://wake.inc/blog/wake-umi-gripper-robot-data-collection/) — Vendor overview of the gripper and calibration package. The [sample](https://huggingface.co/datasets/wake-inc/umi-gripper-sample) includes synchronized head and wrist video and original camera files with IMU data.

## Datasets & Checkpoints

### Large-scale datasets

Sizes refer to released data and come from the providers or file metadata. Some downloads require signing in and accepting the provider’s terms. For human hand poses and body motion, see [wearable datasets](#wearable-hand-and-body-tracking).

| Dataset | Release size and contents |
| --- | --- |
| **YUBI AIRoA-0**<br>[Hugging Face](https://huggingface.co/collections/airoa-org/yubi-a0-16k) · [Checkpoints](https://huggingface.co/airoa-org/AIRoA-0) | **16,151 h** — Bimanual demonstrations with two wrist cameras, gripper poses and opening widths at 30 Hz. The [public release](https://airoa.org/updates/20261214/925/) uses LeRobot v3. Request access separately for each of the five parts. |
| **GenRobot 10Kh RealOmni-Open**<br>[Hugging Face](https://huggingface.co/datasets/genrobot2025/10Kh-RealOmin-OpenData) · [Tools](https://github.com/genrobot-ai/das-datakit) | **13,000+ h** across [three releases](https://www.genrobot.ai/data/open-dataset) — Bimanual GenDAS recordings with fisheye video, IMU readings, jaw widths and end-effector poses in MCAP files. [Pantheon’s quality flags](https://huggingface.co/datasets/sambhav-pantheon/genrobot2025_10Kh-RealOmin-OpenData_pantheon_annotated/blob/main/v1/README.md) cover 454,085 episodes. |
| **OpenNeoData**<br>[Hugging Face](https://huggingface.co/datasets/NeoteAIEmbodied/OpenNeoData) · [ModelScope](https://modelscope.cn/datasets/NeoteAI/OpenNeoData) | **5,000+ h across handheld and robot recordings** — The `umi` and `umi_single` folders contain bimanual and single-hand demonstrations with tracked gripper poses, wrist video and fingertip tactile images. Downloads require approval. |
| **Tencent Hy-Embodied-0.5-VLA**<br>[Hugging Face](https://huggingface.co/datasets/tencent/Hy-Embodied-0.5-VLA-Data) · [ModelScope](https://www.modelscope.cn/datasets/Tencent-HunYuan/Hy-Embodied-0.5-VLA-Data) | **2,163 h** — 250,304 bimanual episodes with optical motion capture, head and wrist views, stored in Lance. |
| **HiFi-UMI-2K**<br>[Hugging Face](https://huggingface.co/datasets/simple-world-lab/HiFi-UMI-2K) · [ModelScope](https://www.modelscope.cn/datasets/simple-world-lab/HiFi-UMI-2K) | **2,000 h** — Six synchronized views, bimanual gripper trajectories and language annotations. The [Lance conversion](https://huggingface.co/datasets/lance-format/hifi-umi-2k-lance) adds task search and indexes the original videos. |
| **XenseRobotics TacVerse**<br>[Hugging Face](https://huggingface.co/datasets/TacVerse/TacVerse) · [ModelScope](https://www.modelscope.cn/datasets/XenseRobotics/TacVerse) | **1,400+ h** — 75,000+ bimanual episodes across 150+ tasks with four fingertip tactile streams. The [Open-X-Tactile release](https://huggingface.co/datasets/Vertax/TacVerse_OXT) contains 66,280 trajectories.<br>The [head-view subset](https://huggingface.co/collections/TacVerse/tacverse-xtac-umi-g1-head-view) covers **181.58 h** in 12,158 episodes across 14 tasks, with stereo head video, two wrist views and model-generated subtask timestamps. |
| **Crobotia iUMI**<br>[Hugging Face](https://huggingface.co/datasets/Crobotia/iUMI) | **1,306.8 h** — 104,634 bimanual garment demonstrations with fisheye wrist video, IMU, audio and step annotations. Each hand uses its own world frame. Actions are next-frame states. |
| **Neocambrian-UMI-1000**<br>[Hugging Face](https://huggingface.co/datasets/neocambrian-ai/Neocambrian-UMI-1000) | **1,002.3 h** — 27,073 bimanual episodes across 256 tasks in LeRobot v3 with 30 Hz wrist video, gripper poses and jaw widths. The [expanded release](https://huggingface.co/datasets/neocambrian-ai/Neocambrian-UMI-1000/tree/e24ca755e47c9dac0e367587789ff281597384d0) includes the original 2,665 episodes with unchanged IDs. |
| **Daimon-Infinity**<br>[Hugging Face](https://huggingface.co/datasets/daimonrobotics/Daimon-Infinity) · [ModelScope](https://www.modelscope.cn/datasets/daimonrobotics/Daimon-Infinity) | **1,000 h** — First release, mostly DM-DataClaw tactile gripper recordings with a smaller DM-DataDex subset. The [Open-X-Tactile release](https://modelscope.cn/datasets/daimonrobotics/DaimonInfinity_OXT) provides DataClaw recordings with deformation, shear and depth measurements. |
| **FastUMI-100K**<br>[Hugging Face](https://huggingface.co/datasets/IPEC-COMMUNITY/FastUMI_100k_lerobot) · [ModelScope](https://modelscope.cn/datasets/RoboFlywheel/FastUMI-100K) | **447.6 h across 31 tasks** — The [Hugging Face snapshot](https://huggingface.co/datasets/IPEC-COMMUNITY/FastUMI_100k_lerobot/tree/4cf7cca8fdc15d6f71ee0055553ce8a5e78aa9a0) lists all wrist videos for 90,227 of 92,823 trajectories (39,403 single-arm and 50,824 bimanual). Hours use frame counts at 20 Hz. All 2,596 missing videos belong to the [microwave task](https://huggingface.co/datasets/IPEC-COMMUNITY/FastUMI_100k_lerobot/tree/4cf7cca8fdc15d6f71ee0055553ce8a5e78aa9a0/single_arm/heat_food_in_microwave/videos). Match [Pantheon’s quality flags](https://huggingface.co/datasets/sambhav-pantheon/IPEC-COMMUNITY_FastUMI_100k_lerobot_pantheon_annotated/blob/main/v1/README.md) by episode ID and align frames by timestamp. |
| **XR-2 UMI & PrimeUMI**<br>[Hugging Face](https://huggingface.co/datasets/challenge-2026/challenge_data/tree/main/official_data/umi_data) | **205 h** — 105 h of UMI and 100 h of PrimeUMI demonstrations in LeRobot v3 format. |
| **XRZero-G1 preview**<br>[Hugging Face](https://huggingface.co/datasets/x-square-robot/XRZero-G1-Data-Preview-100h) · [Viewer](https://github.com/X-Square-Robot/XRZero-G1/tree/main/tools/replay) | **100 h** — 4,871 episodes with head and wrist views, gripper poses, base motion and lift height. The three subsets cover bimanual tasks (82.07 h), mobile manipulation (5.39 h) and tactile interaction (12.54 h). |
| **GenRobot.AI UMI_100h**<br>[ModelScope](https://www.modelscope.cn/datasets/GenRobot.AI/UMI_100h) | **100 h (from the repository name)** — The dataset card provides no duration or task breakdown. |
| **Pantheon DiverseUMI**<br>[Hugging Face](https://huggingface.co/datasets/Pantheon-inc/DiverseUMI-sample100) · [Labels](https://huggingface.co/datasets/Pantheon-inc/DiverseUMI-sample100-annotations) | **99.6 h** — 12,219 bimanual episodes. Request labels separately and join by `episode_id`. Use `completion.outcome` for success, failure or partial completion. The progress score reaches 1.0 in 31 failed episodes. |
| **Soft Yubi 100h**<br>[Hugging Face](https://huggingface.co/datasets/LuteCorp/soft-yubi-100h) | **99.25 h** — 51,118 bimanual episodes collected with handheld soft grippers tracked by Meta Quest. |
| **Contact-Anchored Policies**<br>[Hugging Face](https://huggingface.co/datasets/zavierand/CAPs) | **25,741 video–label pairs** — The [file tree](https://huggingface.co/datasets/zavierand/CAPs/tree/ef6b082c1927f715e106cfebee7fd451efcb0491/dataset_raw) contains 19,982 recordings and 5,759 mirrored copies across picking, opening and closing. The dataset card lists 26,138 trajectories. |
| **Data Scaling Laws**<br>[Hugging Face](https://huggingface.co/datasets/Fanqi-Lin/Processed-Task-Dataset) · [Raw video](https://huggingface.co/datasets/Fanqi-Lin/GoPro-Raw-Videos) | **24,098 demonstrations** — Sum of the six released `count.txt` files across four tasks with varying objects and environments. |
| **OmniViTac**<br>[Hugging Face](https://huggingface.co/datasets/tars-robotics/OmniVitac) | **21,879 trajectories across handheld and robot recordings** — 86 tasks recorded with interchangeable tactile fingertips on the TacUMI gripper and an xArm-7. |
| **UMI-Benchmark-v1**<br>[Hugging Face](https://huggingface.co/datasets/UMIbenchmark/UMI-Benchmark-v1) | **20,000 sessions** — 9,988 single-arm and 10,012 dual-arm recordings across ten tasks, with scenario metadata. |
| **GenRobot (Stanford release)**<br>[Hugging Face](https://huggingface.co/datasets/real-stanford/genrobot_data) | **12,447 episodes** — Cup placement, jacket folding and sewing kit assembly, including 1,108 corrective demonstrations for assembly. |
| **FastUMI**<br>[Hugging Face](https://huggingface.co/datasets/IPEC-COMMUNITY/FastUMI-Data) | **10,000 samples** — Original FastUMI release covering 20 tasks. |
| **FreeTacMan**<br>[Hugging Face](https://huggingface.co/datasets/OpenDriveLab/FreeTacMan) · [ModelScope](https://www.modelscope.cn/datasets/OpenDriveLab/FreeTacMan) | **10,000+ trajectories** — 50 tasks with paired visual and tactile images, tool poses and gripper widths. |

[FTP-1 pretraining data](https://huggingface.co/datasets/MJJJJ1064/FTP-1-Dataset) · [ModelScope](https://www.modelscope.cn/datasets/Eureka1064/FTP-1-Dataset) — A collection of tactile datasets that includes FreeTacMan, exUMI and ViTaMIn. These recordings overlap with the individual releases.

### Wearable hand and body tracking

These datasets track human hands or body motion. Training a robot policy with them may require mapping the recorded poses to robot actions.

| Dataset | Release size and contents |
| --- | --- |
| **NVIDIA Human-1M 100K**<br>[Hugging Face](https://huggingface.co/datasets/nvidia/PhysicalAI-Human-1M-100K) · [Data bucket](https://huggingface.co/buckets/nvidia/human-1m-100k-oss/tree/release-staging/oss_100k_v1) | **98,198 h** across 545 entries in the [batch index](https://huggingface.co/buckets/nvidia/human-1m-100k-oss/resolve/release-staging/oss_100k_v1/batches.json) — Egocentric video, head poses, 21 keypoints per hand, tracking confidence and timed action descriptions in LeRobot v3. |
| **Gen-HumanEgo**<br>[Hugging Face](https://huggingface.co/datasets/genrobot2025/Gen-HumanEgo) | **1,847.7 h** — 44,632 episodes with six synchronized views, 21 keypoints per hand, hand meshes, depth and subtask annotations. |
| **World In Your Hands**<br>[Hugging Face](https://huggingface.co/datasets/tars-robotics/WIYH) | **~1,000 h** — Wearable recordings of human hand manipulation with wrist poses and action annotations across everyday and industrial settings. |
| **EgoDex**<br>[Apple](https://github.com/apple-aiml-research/ml-egodex#dataset-access-and-download) · [Hugging Face conversion](https://huggingface.co/datasets/griffinlabs/EgoDex-LeRobot-v3.0) | **829 h** — Apple Vision Pro video and 3D hand and finger poses across 194 tabletop tasks. The community LeRobot conversion omits tracking confidence scores. |
| **Gen-HumanWholeBody**<br>[Hugging Face](https://huggingface.co/datasets/genrobot2025/Gen-HumanWholeBody) | **600 h** — 15,943 recordings with reconstructed whole-body motion, hand tracking and task annotations, including walking and changes in posture. |
| **RoboMoCap**<br>[Hugging Face](https://huggingface.co/datasets/BitRobot/robomocap) · [Code](https://github.com/MAGICLAB-NUS/RoboMoCap) | **193.0 h across 5,760 sessions** — All sessions include 120 Hz optical body tracking. The [session index](https://huggingface.co/datasets/BitRobot/robomocap/blob/main/metadata/sessions.parquet) flags 4,606 with hand poses. The [train, validation and test splits](https://huggingface.co/datasets/BitRobot/robomocap/tree/main/metadata/splits) cover 5,459 sessions (182.4 h). |
| **Lightwheel EgoStandard**<br>[Hugging Face](https://huggingface.co/datasets/LightwheelAI/EgoStandard) · [Data bucket](https://huggingface.co/buckets/LightwheelAI/EgoStandard) | **327,654 MCAP files** — Head-mounted video with synchronized 3D hand poses. The 26,382 files in `EgoStandard-body` also include body poses. |
| **Lightwheel EgoPro**<br>[Hugging Face](https://huggingface.co/datasets/LightwheelAI/EgoPro) · [Data bucket](https://huggingface.co/buckets/LightwheelAI/EgoPro) | **29,626 MCAP files** — Synchronized head and wrist views with 3D hand poses. The 5,892 files in `EgoProStandard-body` also include body poses. |
| **Ropedia Xperience-10M**<br>[Hugging Face](https://huggingface.co/datasets/ropedia-ai/xperience-10m) · [Sample](https://huggingface.co/datasets/ropedia-ai/xperience-10m-sample) · [Tools](https://github.com/Ropedia/HOMIE-toolkit) | **13,817 episode folders** — Each lists four fisheye videos, a stereo pair and an HDF5 file with hand and body motion. The full dataset requires approval for non-commercial use. |
| **April Glove**<br>[Hugging Face](https://huggingface.co/datasets/aprilrobotics/april-glove) | **52 h** — 44 workplace recordings with head and wrist video and 21 keypoints per hand. Each glove records raw readings from 122 pressure sensors at 120 Hz. Access by request. |
| **Ropedia Xperience 2**<br>[Hugging Face](https://huggingface.co/datasets/ropedia-ai/Ropedia-Xperience-2) · [Registration code](https://github.com/Ropedia/Ropedia-Xperience-2) | **26.8 h of motion capture** — 1,033 task recordings with hand and body poses across 404 scanned scenes. This count excludes 419 mapping walks in the [capture index](https://huggingface.co/datasets/ropedia-ai/Ropedia-Xperience-2/blob/main/metadata/captures.parquet). |
| **Wuji Glove Demo**<br>[Hugging Face](https://huggingface.co/datasets/LIDAR-GT/wuji-glove-demo) | **87 recordings** — 90,052 RGB-D frames of pipette handling and cap twisting. The [retargeted trajectories](https://huggingface.co/datasets/LIDAR-GT/wuji-glove-demo/tree/main/retargeting/dexagent_vega1u_wuji21_glove_v1) contain 100,123 simulated robot frames. Two recordings use estimated wrist motion. |
| **Talos Dataworks**<br>[Wire nuts](https://huggingface.co/datasets/talosdataworks/electrician-wire-nuts-tactile-glove-hand-pose-sample) · [Conduit](https://huggingface.co/datasets/talosdataworks/electrician-conduit-subpanel-two-hand-tactile-glove-sample) · [Sensor removal](https://huggingface.co/datasets/talosdataworks/electrician-sensor-removal-two-hand-tactile-glove-sample) | **5 episodes** — Electrical work with 3D hand poses and force estimates in newtons from 10 pads per glove. The three conduit episodes use the right glove’s calibration curves for both hands. |

### Competition datasets

- [The UMI Arena](https://umi-arena.airoa.io/) (CoRL 2026) — The [initial competition release](https://huggingface.co/datasets/airoa-org/yubi-corl2026-umi-arena) contains 579.9 h of YUBI recordings. Access is restricted to registered competitors under the competition agreement. For the public AIRoA-0 release, see [large-scale datasets](#large-scale-datasets).
- [UMI Arena evaluation recordings](https://huggingface.co/datasets/airoa-org/umi-evaluation-franka_yubi_real) — Franka and G2 trials with one episode per subtask attempt. The dataset card flags swapped left and right gripper values in state and action logs through October 24, 2026. Access requires approval.

### Task datasets and samples

- [HoMMI](https://huggingface.co/datasets/real-stanford/hommi) — 773 raw recordings of box, laundry and picnic tasks. Three iPhones record head and gripper views with timestamped ARKit poses and depth. [Processing code](https://github.com/xxm19/hommi/tree/main/hommi/demonstration_processing)
- [Mixture of Frames Policy](https://huggingface.co/datasets/real-stanford/mofpo) — 431 raw recordings across `cup` (257) and `ice` (174). Align the three iPhone streams (head and wrists) by timestamp because frame counts can differ.
- [OpenHLM](https://huggingface.co/datasets/OpenHLM/OpenHLM-data) · [Checkpoints](https://huggingface.co/OpenHLM/OpenHLM-ckpts) — The released [HLM-12 mix](https://huggingface.co/datasets/OpenHLM/OpenHLM-data/tree/main/g1_HLM-12_humi) contains 160 HuMI and 320 teleoperated episodes. The [fruit mix](https://huggingface.co/datasets/OpenHLM/OpenHLM-data/tree/main/long_g1_5_fruits_humi) contains 163 HuMI and 36 teleoperated episodes. Both reuse the teleoperated files from their respective baselines.
- [HuMI](https://huggingface.co/collections/Richard-Nai/humi) — 827 demonstrations across five tasks. [Raw recordings](https://huggingface.co/datasets/Richard-Nai/HuMI-Raw-Data) pair wrist videos with gripper, pelvis and foot tracks. The [Zarr release](https://huggingface.co/datasets/Richard-Nai/HuMI-Zarrs) adds G1 joint positions computed by inverse kinematics.
- [Workshop UMI Tasks](https://huggingface.co/datasets/autotrust/workshop-umi-tasks) — 38 CortixAI recordings from five handheld setups, packaged by autotrust. Parquet tables separate measured poses from robot targets. Only 25 recordings include target positions.
- [TRumi bimanual](https://huggingface.co/datasets/TrossenRoboticsCommunity/example_trumi_bimanual_dataset) — Two cube pick-and-place demonstrations with raw GoPro video, calibration files and a saved SLAM map. Compare [MCAP, Zarr and LeRobot v3](https://huggingface.co/datasets/TrossenRoboticsCommunity/example_trumi_bimanual_dataset/tree/main/example_trumi_bimanual_generated_dataset) exports. LeRobot contains 1,833 frames at 60 Hz with a pose and jaw width per hand. A [single-gripper example](https://huggingface.co/datasets/TrossenRoboticsCommunity/example_trumi_dataset) includes raw recordings and two MCAP files.
- [UMI-3D](https://github.com/Physical-Intelligence-Laboratory/UMI-3D-Dataset) — 4,603 demonstrations in three Zarr archives. [Cup arrangement](https://huggingface.co/datasets/ZIMBOT/umi-3d-dataset-cup) (3,528) · [Curtain pulling](https://huggingface.co/datasets/ZIMBOT/umi-3d-dataset-curtain) (743) · [Door opening and cup arrangement](https://huggingface.co/datasets/ZIMBOT/umi-3d-dataset-door-cup) (332). The project links each archive to its policy checkpoint and raw ROS bags.
- [Beyond Frontier UMI Indoor](https://huggingface.co/datasets/BeyondFrontier/umi-indoor) — 11.5 h across [90 sessions](https://huggingface.co/datasets/BeyondFrontier/umi-indoor/tree/main/index) with depth, captions and gripper poses relative to the moving head camera. In 11 sessions (1.94 h), each gripper has a full pose in at least 75% of frames.
- [SenseXperience UMI](https://huggingface.co/datasets/ICRA-WBCD/IO-AI-SenseXperience-UMI) — 1,051 demonstrations across 92 tasks with stereo head video, depth, wrist views and tracked gripper poses.
- [Atisbo UMI demos](https://huggingface.co/datasets/Atisbo-ai/umi-demos) — Three bimanual demonstrations of vacuum packing, nail-tip gluing and T-shirt folding. Each MCAP file pairs wrist video and jaw widths with both gripper poses in a shared world frame. Access by request.
- [FastUMI Pro](https://huggingface.co/datasets/LumosRobotics-FastUMIPro/example_data_fastumi_pro_raw) — 615 sessions across six task folders, with 410 bimanual and 205 single-gripper recordings. Each gripper has an RGB video, frame timestamps, fused poses and jaw widths.
- [FastUMI egg cracking](https://huggingface.co/datasets/XixinZhang/fastumi-egg-demos) — 70 demonstrations at 20 Hz. Actions contain the next frame’s pose and jaw width. The final frame repeats its own state. The author documents brief SLAM jumps near impact and an estimated 2.7% scale error.
- [SROI V2](https://agroboticsresearch.github.io/sroi_datasets/) — Strawberry picking with first-person RGB, reconstructed pose and gripper opening at 30 Hz. [Training](https://huggingface.co/datasets/zfff/sroiv2_strawberry_picking_lab_1459_occlusion) (1,459 episodes) · [Validation](https://huggingface.co/datasets/zfff/sroiv2_strawberry_picking_lab_validation) (100).
- [XRZero-G0-3K](https://huggingface.co/datasets/x-square-robot/XRZero-G0-3K) — 3,693 indexed episodes across 20 tasks. The [file tree](https://huggingface.co/datasets/x-square-robot/XRZero-G0-3K/tree/16f52398cf81ee5d6e50d9491138d27e526d89bf) has all three views for 3,329 episodes. Another 363 lack the `faceImg` video and one lacks `leftImg`. A separate [preview](https://huggingface.co/datasets/x-square-robot/XRZero-G0-Data-Preview-100h) requires approval.
- [EgoHumanoid-V2](https://github.com/OpenDriveLab/EgoHumanoid-V2/tree/main/data_alignment/action_alignment/examples) — Four examples pair human SMPL motion with aligned SONIC tokens for closing a drawer or laptop, opening a fridge and pulling a curtain. [Hand and foot response models](https://github.com/OpenDriveLab/EgoHumanoid-V2/tree/main/data_alignment/action_alignment/models/response)
- [EgoHumanoid](https://huggingface.co/datasets/OpenDriveLab/EgoHumanoid) — One wearable human demonstration and 50 teleoperated G1 episodes for testing the data alignment and training pipeline.
- [DexUMI](https://huggingface.co/datasets/real-stanford/DexUMI) — Five task archives for Inspire RH56 and XHAND1 with wrist video, hand motor commands, motor feedback and fingertip force sensor readings.
- [DexWild](https://huggingface.co/datasets/boardd/dexwild-dataset) — 9,505 human and robot episodes across five tasks and 93 environments, totaling over 33 hours.
- [CosmoH2G](https://www.modelscope.cn/datasets/GAP-Lab/CosmoH2G) — 6,189 paired hand and gripper episodes across 1,254 objects for transferring complex 3D motions. Downloads require approval.
- [Grounded in Time](https://huggingface.co/datasets/XGQ12345/GiT_hdf5/tree/main/umi) · [ModelScope](https://www.modelscope.cn/datasets/xgq12345/GiT_hdf5) — The `umi/` subset contains 1,800 bimanual episodes across 18 tasks with front and wrist views, relative hand poses and 16-step action sequences.
- [Hide, Erase, or Replace?](https://huggingface.co/datasets/jgoler/hide-erase-replace) — Raw demonstrations and Zarr replay buffers for cross-gripper and cross-camera transfer, with [policy checkpoints](https://huggingface.co/jgoler/hide-erase-replace-checkpoints) trained on unmodified wrist images.
- [RoboPose](https://huggingface.co/datasets/lihong-cs/robopose) — 1,207 handheld UMI episodes and 362 teleoperated episodes for cup manipulation and tossing.
- [UMI-FT](https://huggingface.co/datasets/real-stanford/UMI-FT) — iPhone RGB-D video and ARKit poses, with separate six-axis force and torque logs for the left and right fingers and processed Zarr replay buffers.
- [VISTA-UMI-5K](https://huggingface.co/datasets/TeleEmbodied/VISTA-UMI-5K) — 5,000 trajectories across 30 tabletop tasks checked for robot replay. [UMI-VQA-8M](https://huggingface.co/datasets/TeleEmbodied/UMI-VQA-8M) provides eight million question–answer pairs for fisheye wrist views.
- [UMI-Live](https://huggingface.co/datasets/brandonyang/umi-live-dataset) — 3,255 bimanual episodes across three tasks in LeRobot v3 format.
- [Intelligence Factory UMI Tactile Preview](https://huggingface.co/datasets/intelligencefactorylabs/umi-tactile-preview) — 123 demonstrations, 115 with tactile readings. Larger samples require approval for [cable insertion](https://huggingface.co/datasets/intelligencefactorylabs/umi-tactile-cable-insertion) (828 episodes), [pick-and-place](https://huggingface.co/datasets/intelligencefactorylabs/umi-tactile-pick-and-place) (795) and [manipulation primitives](https://huggingface.co/datasets/intelligencefactorylabs/umi-tactile-manipulation-primitives) (557).
- [Starpilot Mobile UMI](https://huggingface.co/datasets/starpilot-ai/starpilot-mobile-umi-samples) — Three test recordings and seven household demonstrations with raw IMU streams, head and gripper trajectories, camera calibration and clock synchronization.
- [Annotated UMI Towel Folding](https://huggingface.co/datasets/nishankgite/umi-towel-folding-annotated) — The [December 22, 2026 release](https://huggingface.co/datasets/nishankgite/umi-towel-folding-annotated/tree/main/releases/2026-12-22-vertical-cumulative) adds 28 demonstrations with usable sensor data to the previous 198. The 226 vertical folds have [distinct source IDs](https://huggingface.co/datasets/nishankgite/umi-towel-folding-annotated/blob/main/collection-audits/2026-12-22-vertical.json) from the 592 earlier segments.
- [UMI Towel Unravel, Flatten and Fold](https://huggingface.co/datasets/nishankgite/umi-towel-unravel-flatten-fold) — 24 complete demonstrations with subtask labels. The 20 that passed tracking and sensor checks are available in both LeRobot and π0.5 formats.
- [Nirvana AI Real2Real Towel Folding](https://huggingface.co/datasets/Nirvana-AI/umi-towel-folding-real2real-axes) — 15,044 visual variants of 790 recordings. Two other releases use the same originals to generate [1,540 variants](https://huggingface.co/datasets/Nirvana-AI/umi-towel-folding-real2real) and [1,686 variants that preserve towel color](https://huggingface.co/datasets/Nirvana-AI/umi-towel-folding-real2real-no-recolor).
- [Orbbec UMI F-3](https://huggingface.co/datasets/Orbbec/UMI-Finger-V1) — Bimanual recordings with head and wrist video, IMU readings, gripper state and sensor calibration files.
- UFACTORY handheld demonstrations — [Single gripper](https://huggingface.co/datasets/UFACTORY/ufactory_umi_dataset) (53 episodes) and [dual grippers](https://huggingface.co/datasets/UFACTORY/ufactory_dual_umi_dataset) (101) with 60 Hz fisheye video. In the dual set, each action matches the state five frames later (83 ms). The last five actions repeat the final state.
- UFACTORY UMI teleoperation — [One xArm6](https://huggingface.co/datasets/UFACTORY/ufactory_teleop_dataset) (52 episodes) and [two xArm6 arms](https://huggingface.co/datasets/UFACTORY/ufactory_dual_teleop_dataset) (100) with 60 Hz wrist video and Cartesian commands in LeRobot v3.
- [Xense XTac-UMI G1](https://huggingface.co/datasets/Xense/xtac-umi-g1-pick-place-261207) — 100 pick-and-place episodes with stereo head video, two wrist views and four tactile streams. Xense also released a [two-cube task](https://huggingface.co/datasets/Xense/xtac-umi-g1-pick-place-new-261211) (100 episodes). Community recordings cover [parcel flipping](https://huggingface.co/datasets/m1necgA/xtac-umi-g1-flip-261214) (307) and [whiteboard wiping](https://huggingface.co/datasets/ma2435/xtac-umi-whiteboard) (44).
- [UMI tossing benchmark](https://huggingface.co/datasets/Nirvana-AI/umi-toss-benchmark-v2-results) — 2,300 Isaac Lab evaluation videos with 100 Hz logs of commanded and executed poses, joint torques and contacts. The benchmark code and outcome files are private.
- [RoboTwin-UMI](https://huggingface.co/datasets/zeyuan0611/RoboTwin-UMI-data) — 1,000 simulated Aloha-AgileX demonstrations across 20 tasks. The [benchmark](https://github.com/ZeYuan06/RoboTwin-UMI) tests transfer to ARX-X5 with the same grippers and fisheye wrist cameras.
- [Zoellent PhysAct](https://huggingface.co/datasets/Zoellent-AI/Zoellent-PhysAct-UMI-MP4-Parquet-Public) — 19 bimanual samples. All 11 comparable command fields match the same-frame state across 127,711 rows. Coordinate frames, units and training rights remain unverified.
- [UMI cup pickup pilot](https://huggingface.co/datasets/ASethi04/umi-demos) — One paired recording with a [quality report](https://huggingface.co/datasets/ASethi04/umi-demos/blob/main/quality/collection_review.json) documenting a 3.664 s gap filled by interpolation in one jaw-width stream. Action labels contain only pose changes.
- [Homes of New York](https://dobb-e.com/#dataset) — Dobb·E demonstrations from 22 homes, with 13 h of video, 6-DoF gripper poses and normalized opening angles. The project provides RGB and RGB-D versions and a [pretrained visual encoder](https://huggingface.co/notmahi/dobb-e).
- [ManiWAV](https://real.stanford.edu/maniwav/data/) — Contact audio, wrist video and gripper trajectories for flipping, pouring, wiping and handling hook-and-loop tape. [Bagel-flipping checkpoints](https://real.stanford.edu/maniwav/checkpoints/bagel_in_wild/) cover training in a single setting and in the wild.
- [GI Labs UMI calibration recordings](https://huggingface.co/datasets/nerako/mvis-umi-chessboard) — Eight chessboard recordings, five from a right gripper and three from a headset. ROS bags and MCAP files contain images and IMU readings, with separate YAML calibration files.
- [UMI for Excavators](https://huggingface.co/datasets/amichaelyu/umi-excavator) — Bucket-camera video and IMU recordings from a tabletop excavator. Joint labels are reconstructed and unvalidated. [Code](https://github.com/amichaelyu/excavator-umi) · [Checkpoints](https://huggingface.co/amichaelyu/umi-excavator)

### Tactile datasets

[Open-X-Tactile](https://open-x-tactile.github.io/) provides a shared format for visual, tactile and motion data. Counts below refer to the linked releases.

- [Exo-UMI](https://huggingface.co/datasets/anpengyu/exo_umi_data) — 531 episode folders across plug insertion, food scooping and soft-cube stacking. Each lists RGB video, raw tactile readings from both jaws, gripper angle and exoskeleton pose. Access requires accepting the dataset terms.
- [ViTaMIn-B](https://huggingface.co/datasets/chuanyune/ViTaMIn-B_data_and_ckpt/tree/main) — Bimanual demonstrations and checkpoints for wiping a beaker, scooping beans, storing cubes and placing weights. The [processing scripts](https://github.com/chuanyune/ViTaMIn-B_code/tree/master/vitamin_b_data_collection_pipeline) align pose, wrist video and fingertip images.
- [exUMI](https://huggingface.co/datasets/silicx/exUMI_OXT) and [ViTaMIn](https://huggingface.co/datasets/chuanyune/ViTaMIn_OXT) — exUMI covers 1,452 episodes across seven tasks. ViTaMIn covers 747 across six.
- [UMI Newton](https://huggingface.co/datasets/wangzizhuo/umi-newton-bimanual) — 926 sessions with wrist video, pose, gripper angles and fingertip forces for bottle caps and paper separation. The publisher asks users to request permission before reuse.
- [TAMEn](https://huggingface.co/datasets/OpenDriveLab/BiTacMan) · [Open-X-Tactile on ModelScope](https://www.modelscope.cn/datasets/l0ngyan/BiTacMan_OXT) — 724 bimanual trajectories across four tasks, each with four synchronized camera views. The team publishes these files as BiTacMan.
- [UMI Plus](https://huggingface.co/datasets/xiangxin0923/taco_supplemental_umi_current) — 483 demonstrations across eight tasks. Actions pair the next reconstructed gripper state with XYZ forces from both fingertips.
- [TacGooseBumps](https://huggingface.co/datasets/jeffwli/TacGB) — 400 handheld iPhUMI demonstrations of egg placement and whiteboard drawing with and without raised sensor bumps, plus 410 teleoperated demonstrations.
- [ContactBench 1.0](https://huggingface.co/datasets/jingyi-xiang/ContactBench_v1_OXT) — 399 UMI episodes across four tasks. One door-opening episode was excluded because gripper-width tracking dropped out.
- [SkillUMI](https://huggingface.co/datasets/amirsh1376/SkillUMI_OXT) — 397 demonstrations of bottle capping, bulb replacement and blind search, with subtask labels, wrist video and two GelSight Mini streams.
- [RMtac](https://huggingface.co/datasets/XixinZhang/RMtac_OXT) — 343 handheld demonstrations of cracking eggs, pouring oil and serving eggs on toast, with FlexiTac sensors on both fingertips.
- [Tacinf](https://huggingface.co/datasets/xiangxin0923/Tacinf_OXT) — 175 handheld episodes within a 1,161-episode release that also includes teleoperation and simulated replay. The [handheld data in LeRobot format](https://huggingface.co/datasets/xiangxin0923/taco_pick_and_place_umi_current) contrasts firm and gentle grasps.

### Original UMI data and checkpoints

- [Original UMI datasets on Hugging Face](https://huggingface.co/datasets/real-stanford/universal_manipulation_interface) — Raw GoPro recordings, bimanual SLAM sessions and processed Zarr datasets for cup arrangement, tossing, cloth folding and dishwashing.
- [Example recording session](https://real.stanford.edu/umi/data/example_demo_session/) — Raw inputs for the UMI processing pipeline.
- [Processed datasets](https://real.stanford.edu/umi/data/zarr_datasets/) — Training data in Zarr format.
- [Pretrained models](https://real.stanford.edu/umi/data/pretrained_models/) — Policy checkpoints for deployment.
- [UMI Robot Dataset Community](https://umi-data.github.io/) — A registry of UMI datasets and a guide to raw and processed recording formats.

## Implementations

- [Official UMI implementation](https://github.com/real-stanford/universal_manipulation_interface) — Process recordings, train a policy, and run it on a robot.
- [Whole-Body UMI](https://github.com/WholeBody-UMI/WholeBody-UMI) — Generate G1 motion from two palm poses per frame. Try the [checkpoint](https://huggingface.co/EasonNai/WholeBody-UMI) with [four example trajectories](https://github.com/WholeBody-UMI/WholeBody-UMI/tree/main/examples) in MuJoCo.
- [HuMI](https://github.com/Richard-coder-Nai/HuMI) — Collect whole-body demonstrations, train the high-level policy and low-level controller, and deploy both on a humanoid.
- [HuMI4OpenHLM](https://github.com/OpenHLM-project/OpenHLM/tree/main/src/HuMI4OpenHLM) — Compute G1 joint targets from VIVE tracker poses with inverse kinematics, synchronize wrist GoPro footage and export OpenHLM episodes.
- [SteerUMI](https://github.com/QyroTech/steerumi) — Compare recorded motions with cloud predictions on the headset. The [training guide](https://github.com/QyroTech/steerumi/blob/main/online_dagger/UMI_Online_DAgger_Architecture_and_Setup.md) describes the DAgger loop. The training service is not included.
- [HIL-UMI](https://github.com/HIL-UMI/HIL-UMI-Official) — Train an advantage estimator, label demonstrations and fine-tune π₀.₅ with advantage-conditioned behavior cloning. Live collection requires an external recorder.
- [FastUMI GUI](https://github.com/renshaojie233/data-collection/tree/main/fastumi) — Align the tracked handheld pose with a simulated gripper in MuJoCo, preview camera views and record demonstrations using ROS 1 and `xv_sdk`.
- [MILD X5 recorder](https://github.com/Zjj587/MILD-AprilVINS/tree/main/capture/x5) — Record the Insta360 X5 preview stream, IMU samples and exposure timestamps over USB on Linux. Convert the recording to stereo images and IMU data for AprilVINS.
- [PrintTac Capture](https://github.com/Inception3D/PrintTac) — Record video, ARKit poses and magnetic fingertip readings on an iPhone. The desktop tools recover jaw width from markers and [export Zarr](https://github.com/Inception3D/PrintTac/blob/main/docs/ZARR_EXPORT.md).
- [TRumi](https://github.com/TrossenRobotics/trumi) — Process single or paired GoPro recordings into end-effector poses, jaw widths and images. The [pipeline guide](https://docs.trossenrobotics.com/trumi/dataset_generation.html) covers map initialization, jaw calibration and export.
- [Linkerbot UMI-Dex](https://github.com/linker-bot/umi-dex) — Record stereo video, IMU and hand controller data in ROS bags. Match joint angles and color frames to each ORB-SLAM3 pose.
- [UMI-101](https://github.com/walterjansma/umi-101) — Turn monocular wrist video from a handheld SO-101 gripper into LeRobot demonstrations. An AprilTag sheet supplies metric scale and a [pretrained model](https://huggingface.co/wlter/umi-101-gripper-width) estimates jaw width.
- [SO-101 UMI](https://github.com/CodCodingCode/so101-umi) — Convert handheld demonstrations into joint trajectories for the SO-101. A [gripper controller](https://github.com/CodCodingCode/so101-umi/tree/main/grip) commands extra closure when the jaws stop moving to maintain a grasp.
- [NVIDIA UMIverse](https://github.com/NVlabs/GR00T-DataHardwarePrototypes/tree/main/UMIverse_software) — Calibrate and record GEAR UMI and DexUMI demonstrations. The bimanual gripper setup supports iPhone or Vive tracking.
- [YUBI Go](https://github.com/airoa-org/yubi-go) — Record two YUBI grippers on a Meta Quest 3 or 3S, preview episodes in a browser and export MCAP recordings to LeRobot v2.1.
- [Xense LeRobot](https://github.com/XenseRobotics-AI/xense-taccap-lerobot) — Record one or two XTac-UMI G1 grippers with Pico tracking, wrist video and tactile images. The [gripper SDK](https://github.com/XenseRobotics-AI/taccap-gripper) provides C++ and Python interfaces.
- [UFACTORY LeRobot integration](https://github.com/xArm-Developer/lerobot_robot_ufactory) — Teleoperate an xArm6 with a UMI device and record demonstrations using the supplied LeRobot configuration.
- [VTAM](https://github.com/andnet-deboer/VTAM) — Synchronize gripper video, robot state and eFlesh tactile readings during Stretch 3 teleoperation. [Project](https://andnet-deboer.github.io/projects/VTAM/) · [Coffee task](https://huggingface.co/datasets/andnetdeboer/vtam_start_coffee) (41 episodes at 10 Hz).
- [Solarian UMI](https://github.com/solarian-dev/solarian-umi) — Train and run diffusion policies in Solarian with optional bounding boxes or object masks as targets.

## Tools & Utilities

- [UMI SLAM pipeline](https://github.com/real-stanford/universal_manipulation_interface/tree/main/scripts_slam_pipeline) — Calibrate cameras, recover gripper trajectories, and build replay buffers.
- [ORB-SLAM3 for UMI](https://github.com/cheng-chi/ORB_SLAM3) — The SLAM fork used by the reference pipeline.
- [Specialist](https://github.com/specialist-ai/specialist) — Fuse dual-fisheye video, IMU measurements and AprilTag observations into metric gripper trajectories.
- [Insta360 X3 UMI pipeline](https://github.com/lakers38/umi-data-pipeline) — Estimate pose from fisheye video and IMU readings with OpenVINS, recover jaw width from markers and export synchronized LeRobot or Zarr data.
- [pico_quest_pose](https://github.com/Zjj587/pico_quest_pose) — Record headset and controller poses from PICO or Meta Quest as three TUM trajectories. The host computer timestamps the samples.
- [Embodied Data Lab](https://github.com/xian96xx/umi-gripper-lab) — Simulate bimanual UMI recordings in MuJoCo to compare camera placements and test data quality checks with sensor timing offsets.
- [UMI Visualizer](https://github.com/umi-3d/umi-data-visualizer) — Inspect wrist video, end-effector motion and jaw width together in Rerun. Pass the parent directory of `dataset.zarr` and use `--episode 1` for the first episode.
- [RoboCheck](https://github.com/wangshilei23/RoboCheck) — Inspect UMI, MCAP and LeRobot recordings for position jumps, gripper range violations and drift against a reference trajectory. [Interactive demo](https://wangshilei23.github.io/RoboCheck/)
- [UMI Gripper Dataset Audit](https://github.com/berlin088/umi-gripper-dataset-audit) — Check video quality and ArUco marker visibility, then flag duplicate and near-duplicate recordings before pose estimation.
- [TeleUMI to LeRobot](https://github.com/DDDB479/embodied-data-intelligence-processing-platform/blob/main/tools/umi_convert.py) — Align VIVE poses and gripper openings to RGB timestamps. The converter uses the next recorded state as the action and repeats the final state at the end.
- [Wrist tracking on a handheld UMI rig](https://github.com/cnpcshangbo/wrist-20mm-mobile-rig) — Reconstruct wrist motion across gaps in visual tracking and compare fixed and adaptive IMU weights on Starpilot recordings.

## Learning Resources

- [Process a demonstration](https://github.com/real-stanford/universal_manipulation_interface#running-umi-slam-pipeline) — Follow the example session from video to training data.
- [Train a diffusion policy](https://github.com/real-stanford/universal_manipulation_interface#training-diffusion-policy) — Run training on a single GPU or multiple GPUs.
- [Deploy on a robot](https://github.com/real-stanford/universal_manipulation_interface#-real-world-deployment) — Set up a robot and reproduce the cup arrangement task.
- [Training with UMI data in LeRobot](https://huggingface.co/blog/zfff/umi-lerobot) — Prepare UMI demonstrations and train policies with LeRobot.
- [Tracking a handheld gripper with the DS80](https://en.xvisiotech.com/CompanyNews/ds80-6dof-pose-tracking-robot-learning) — Xvisio describes how Eucalyptus and Koala track tool poses and how to check alignment with video and gripper state at contact and release.
- [UMI Pipeline and Residual SLAM](https://dzhange.github.io/projects/umi-capture) — A developer’s account of recovering gripper trajectories and correcting tracking errors.

### Related reading

- [Whole-Body Coordination in Mobile Manipulation](https://arxiv.org/abs/2612.37522) — [Section 4](https://arxiv.org/html/2612.37522v1#S4.SS1.SSS2) compares handheld and wearable demonstrations, then covers time alignment, base motion and feasibility checks. [Survey and references](https://captain-robotics.github.io/mobile-manipulation-survey/)
- [EgoFusion](https://arxiv.org/abs/2612.28282) — Matches wrist and elbow motion across wearable cameras to estimate head and wrist trajectories and clock offsets. Later observations help correct drift during occlusions.
- [Universal Navigation Interface](https://arxiv.org/abs/2609.20114) — Extends robot-free data collection to navigation by mounting a phone on a four-wheeled walker that constrains the paths a demonstrator can take.
- [Rethinking Camera Choice](https://robo-fisheye.github.io/) — Isolates the effects of wrist-camera field of view and distortion on localization and policy transfer using simulation and robot teleoperation.
- [SwapBot In The Wild](https://arxiv.org/abs/2612.00125) — Extends handheld recording to rigid and articulated utensils with synchronized images, motion and touch.
- [Head2Wrist](https://teamrobi.github.io/projects/head2wrist/) — Generates [252 training episodes](https://huggingface.co/datasets/jkim50104/Head2Wrist-cube-bowl-252ep) with synthetic wrist views from [three Quest demonstrations](https://huggingface.co/datasets/jkim50104/Head2Wrist-quest-demos). [Code](https://github.com/teamROBI/Head2Wrist) · [Checkpoint](https://huggingface.co/jkim50104/Head2Wrist-policy-cube-bowl)
- [Dyna-2](https://www.dyna.co/dyna-2) — Measures scaling on held-out human video and transfer to robots with parallel jaws and dexterous hands.
- [Generalist GEN-1](https://generalistai.com/blog/gen-1) — Tests how a model pretrained on wearable human data transfers to robot skills with limited robot data.
- [Generalist GEN-0](https://generalistai.com/blog/gen-0) — Describes how Generalist compares data collection strategies during large-scale pretraining.
- [DexForce](https://arxiv.org/abs/2501.10356) — Uses contact forces measured during hand-guided demonstrations to shift fingertip position targets for an impedance controller. [Project](https://clairelc.github.io/dexforce.github.io/)
- [ForceMimic](https://arxiv.org/abs/2410.07554) — Records tool motion and contact forces for hybrid force and position control in vegetable peeling.

## Credits

Gallery images come from the [UMI-Live](https://umi-live.github.io/), [DexPort](https://amberxie88.github.io/dexport/) and [Pixel-UMI](https://pixel-robot.com/pixel-umi/) teams. The DexPort frames are from the [collection video](https://amberxie88.github.io/dexport/videos/intro.mp4#t=54) and [robot rollout](https://amberxie88.github.io/dexport/videos/rhpnp_ours.mp4#t=10.25).

Maintained by [LambdaHumanoid](https://github.com/LambdaHumanoid). Thanks to the [UMI team](https://umi-gripper.github.io/) for the original hardware, software, and data. The collection follows the layout of [Awesome 3D Gaussian Splatting](https://github.com/MrNeRF/awesome-3D-gaussian-splatting).
