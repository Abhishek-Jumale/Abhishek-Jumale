<div align="center">

# Abhishek Jumale

**Perception for autonomous systems — computer vision, LiDAR & deep learning**

`M.Sc. Mechatronics` · `Germany 🇩🇪` · `Open to thesis`

<a href="https://www.linkedin.com/in/abhishek-jumale-"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white"/></a>
<a href="https://www.kaggle.com/abhishekjumale"><img src="https://img.shields.io/badge/Kaggle-20BEFF?style=flat-square&logo=kaggle&logoColor=white"/></a>
<a href="mailto:your.email@example.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white"/></a>

</div>

---

## About

I work on the perception side of autonomous driving — the part that has to answer *what is around the vehicle* and *how far away is it*, using cameras and LiDAR.

Most of my hands-on time goes into KITTI: running detection and segmentation networks over camera frames, projecting Velodyne point clouds into image space, clustering the points that land inside a mask, and then watching the metrics quietly collapse the moment a car is occluded or the road stops being flat. That gap between "the model works" and "the model works in this scene" is the part I find genuinely interesting.

I came to this through Mechatronics — robot manipulators, control, ROS 2 — which turned out to be good preparation. Sensor fusion is mostly coordinate frames, calibration matrices, and being honest about your error sources. Deep learning just gave me better features to put in the pipeline.

**Currently:** going deeper into point-cloud networks and BEV-space fusion, and getting more rigorous about evaluation than "the bounding boxes look about right."

---

## What I focus on

| Area | What that means in practice |
|---|---|
| **2D/3D Object Detection** | YOLOv8 detection & instance segmentation, IoU matching, AP sweeps across IoU thresholds |
| **LiDAR & Point Clouds** | Velodyne HDL-64E data, 3D→2D projection, depth maps, point clustering, Bird's-Eye-View |
| **Sensor Fusion** | Camera–LiDAR calibration and association; extending toward radar |
| **Depth Estimation** | Monocular depth from pinhole geometry and ground-plane intersection |
| **Deep Learning** | PyTorch, CNNs, transfer learning, dataset handling, evaluation pipelines |
| **Robotics** | ROS 2 Humble, Gazebo, kinematics for manipulators |

---

## Projects

### 🎯 [LiDAR–Camera Fusion for 3D Object Detection](https://github.com/Abhishek-Jumale/Evaluation-of-an-3D-object-detector)
`Python` · `YOLOv8-seg` · `LiDAR` · `KITTI` · `OpenCV`

A full evaluation pipeline that fuses camera and LiDAR to detect and score cars in urban driving scenes. YOLOv8 segmentation masks pick out the cars in the image, Velodyne points are projected into the same frame and assigned to those masks, then clustered and drawn in Bird's-Eye-View against the ground-truth 3D boxes.

Outputs annotated frames, rainbow-coded depth maps, BEV plots, and an AP-vs-IoU curve across thresholds from 0.50 to 0.95 — because a single AP@0.5 number hides most of what a detector actually does. **AP@0.50 ≈ 0.72**, dropping steeply at stricter IoU, which is exactly where the interesting failure modes live.

### 📏 [Monocular Object Detection & Depth Estimation](https://github.com/Abhishek-Jumale/cv-object-detection-depth-estimation)
`Python` · `YOLOv8x` · `Camera Geometry` · `KITTI`

Estimating how far away a car is from a **single** camera — no stereo, no LiDAR. YOLOv8x detects the cars, then the bottom-centre pixel of each box is back-projected through the inverse intrinsic matrix and intersected with the ground plane at the known camera height (1.65 m).

On flat roads with unoccluded cars the error stays under ~2 m. It degrades predictably with occlusion, crowded scenes, slopes, and distance — the write-up documents each failure mode rather than hiding it, which was the more useful half of the project.

### 🤖 [ArduinoBot — 3-DOF Manipulator (ROS 2)](https://github.com/Abhishek-Jumale/arduinobot_ws)
`Python` · `ROS 2 Humble` · `Gazebo` · `URDF`

A 3-DOF robotic arm simulated end to end in ROS 2 Humble and Gazebo — URDF modelling, joint control, and the usual fight with TF trees. The project that taught me transforms properly, which is the same skill perception work runs on.

> More in [**all repositories →**](https://github.com/Abhishek-Jumale?tab=repositories)

---

## Toolbox

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white"/>
  <img src="https://img.shields.io/badge/YOLOv8-111F68?style=flat-square&logo=ultralytics&logoColor=white"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white"/>
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white"/>
  <img src="https://img.shields.io/badge/MATLAB-0076A8?style=flat-square&logo=mathworks&logoColor=white"/>
  <img src="https://img.shields.io/badge/ROS%202-22314E?style=flat-square&logo=ros&logoColor=white"/>
  <img src="https://img.shields.io/badge/Gazebo-F58113?style=flat-square&logo=gazebo&logoColor=white"/>
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"/>
</p>

**Datasets & benchmarks:** KITTI (object detection, Velodyne, calibration) · working toward nuScenes and Waymo Open Dataset

---

## Currently learning

- Point-cloud architectures — PointPillars, CenterPoint, and where voxelisation actually costs you
- BEV-space fusion: lifting camera features into a shared bird's-eye representation alongside LiDAR
- Radar as a third modality — sparse, noisy, and stubbornly useful in bad weather
- Making inference fast enough to matter (ONNX, TensorRT)

---

## GitHub

<div align="center">

<img height="160" src="https://github-readme-stats.vercel.app/api?username=Abhishek-Jumale&show_icons=true&theme=github_dark&hide_border=true&bg_color=0D1117&title_color=00D4FF&icon_color=00D4FF&text_color=C9D1D9" />
&nbsp;
<img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Abhishek-Jumale&layout=compact&theme=github_dark&hide_border=true&bg_color=0D1117&title_color=00D4FF&text_color=C9D1D9" />

<br><br>

<img src="https://streak-stats.demolab.com?user=Abhishek-Jumale&theme=github-dark-blue&hide_border=true&background=0D1117&stroke=00D4FF&ring=00D4FF&fire=FF6E40&currStreakLabel=00D4FF" />

</div>

---

<div align="center">

**Let's talk** if you're working on perception, sensor fusion, or anything that has to make sense of the world at 30 fps.

<sub>Sensors don't lie. Calibration files, on the other hand…</sub>

</div>
