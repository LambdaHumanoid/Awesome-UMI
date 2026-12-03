# Awesome UMI

<div align="center">

  A curated collection of resources for the Universal Manipulation Interface (UMI) and related approaches to teaching robots from human demonstrations.

  [**Browse Papers**](PAPERS.md) | [**UMI Project**](https://umi-gripper.github.io/) | [**Contribute**](CONTRIBUTING.md) | [**LambdaHumanoid**](https://github.com/LambdaHumanoid)

</div>

## Contents

- [Papers](#papers)
- [Hardware & Data Collection](#hardware--data-collection)
- [Datasets & Checkpoints](#datasets--checkpoints)
- [Implementations](#implementations)
- [Tools & Utilities](#tools--utilities)
- [Learning Resources](#learning-resources)
- [Credits](#credits)

## Papers

[Paper list](PAPERS.md) · [Suggest a paper](https://github.com/LambdaHumanoid/Awesome-UMI/issues/new/choose)

## Hardware & Data Collection

- [UMI build and collection guides](https://umi-gripper.github.io/#four) — Hardware plans, 3D printing and assembly videos, and instructions for recording demonstrations.

## Datasets & Checkpoints

- [Example recording session](https://real.stanford.edu/umi/data/example_demo_session/) — Raw inputs for the UMI processing pipeline.
- [Processed datasets](https://real.stanford.edu/umi/data/zarr_datasets/) — Training data in Zarr format.
- [Pretrained models](https://real.stanford.edu/umi/data/pretrained_models/) — Policy checkpoints for deployment.

## Implementations

- [Official UMI implementation](https://github.com/real-stanford/universal_manipulation_interface) — Process recordings, train a policy, and run it on a robot.

## Tools & Utilities

- [UMI SLAM pipeline](https://github.com/real-stanford/universal_manipulation_interface/tree/main/scripts_slam_pipeline) — Calibrate cameras, recover gripper trajectories, and build replay buffers.
- [ORB-SLAM3 for UMI](https://github.com/cheng-chi/ORB_SLAM3) — The SLAM fork used by the reference pipeline.

## Learning Resources

- [Process a demonstration](https://github.com/real-stanford/universal_manipulation_interface#running-umi-slam-pipeline) — Follow the example session from video to training data.
- [Train a diffusion policy](https://github.com/real-stanford/universal_manipulation_interface#training-diffusion-policy) — Run training on a single GPU or multiple GPUs.
- [Deploy on a robot](https://github.com/real-stanford/universal_manipulation_interface#-real-world-deployment) — Set up a robot and reproduce the cup arrangement task.

## Credits

Maintained by [LambdaHumanoid](https://github.com/LambdaHumanoid). Thanks to the [UMI team](https://umi-gripper.github.io/) for the original hardware, software, and data. The collection follows the layout of [Awesome 3D Gaussian Splatting](https://github.com/MrNeRF/awesome-3D-gaussian-splatting).
