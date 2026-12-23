# Datasets and evaluation

[Survey overview](README.md) · [Field datasets](README.md#field-datasets) · [Evaluation metrics](README.md#evaluation-metrics) · [References](references.md)

These seven tables follow Section 4. The same resource can support several tasks. The reference column distinguishes ground truth from estimates, labels and data held by a benchmark server.

- [Multiview geometry](#multiview-geometry)
- [Novel view synthesis](#novel-view-synthesis)
- [SLAM and RGB-D mapping](#slam-and-rgb-d-mapping)
- [Training data for 3D vision](#training-data-for-3d-vision)
- [Active exploration](#active-exploration)
- [Dynamic scenes and 4DGS](#dynamic-scenes-and-4dgs)
- [Semantic reconstruction](#semantic-reconstruction)

<details>
<summary><strong>Dataset overview</strong></summary>

![Common 3D reconstruction benchmarks grouped by task.](figures/fig-11.png)

<p align="center"><em>Common 3D reconstruction benchmarks grouped by task.</em></p>

</details>

## Multiview geometry

DTU changes the lighting at the same camera positions. ETH3D and Tanks and Temples extend evaluation to larger scenes captured in the field.

| Dataset and access | Inputs and scale | Reference data and evaluation |
| --- | --- | --- |
| **[DTU](https://roboimagedata.compute.dtu.dk/?page_id=36)** [\[234\]](references.md#ref-234)<br>[Paper](<https://doi.org/10.1007/s11263-016-0902-9>)<br>Indoor objects | 1600 × 1200 RGB images, camera intrinsics and extrinsics, calibration data<br><em>124 scenes, 49 or 64 views each, 7 lighting conditions</em> | Structured-light scans and reference surfaces<br><strong>Evaluation:</strong> Accuracy, completeness, overall score, F-score |
| **[ETH3D](https://www.eth3d.net/datasets)** [\[235\]](references.md#ref-235)<br>[Paper](<https://openaccess.thecvf.com/content_cvpr_2017/html/Schops_A_Multi-View_Stereo_CVPR_2017_paper.html>)<br>Real indoor and outdoor scenes | High-resolution DSLR images, camera calibration, laser scans<br><em>High-resolution MVS: 13 training and 12 test scenes, 898 images</em> | Laser-scanned geometry and calibrated cameras<br><strong>Evaluation:</strong> Accuracy, completeness, precision, recall, F-score |
| **[Tanks and Temples](https://www.tanksandtemples.org/download/)** [\[236\]](references.md#ref-236)<br>[Paper](<https://doi.org/10.1145/3072959.3073599>)<br>Large real indoor and outdoor scenes | 4K video, extracted frames, camera calibration and alignment files<br><em>7 training scenes, 8 intermediate and 6 advanced test scenes</em> | Training scans available, test geometry held on server<br><strong>Evaluation:</strong> Precision, recall, F-score, completeness at large scales |

## Novel view synthesis

These benchmarks reserve images for testing. Agreement with a held-out photograph measures appearance from that viewpoint, not the accuracy of a tunnel profile.

| Dataset and access | Inputs and scale | Reference data and evaluation |
| --- | --- | --- |
| **[NeRF-Synthetic / Blender](https://www.matthewtancik.com/nerf)** [\[18\]](references.md#ref-18)<br>[Paper](<https://arxiv.org/abs/2003.08934>) · [GitHub](https://github.com/bmild/nerf)<br>Synthetic objects | 800 × 800 RGBA images, exact intrinsics and extrinsics, data splits<br><em>8 scenes, each with 100 training, 100 validation, and 200 test images</em> | Exact poses, foreground opacity, target images<br><strong>Evaluation:</strong> Novel views: PSNR, SSIM, LPIPS |
| **[LLFF](https://bmild.github.io/llff/)** [\[237\]](references.md#ref-237)<br>[Paper](<https://arxiv.org/abs/1905.00889>) · [GitHub](https://github.com/Fyusion/LLFF)<br>Real scenes, forward-facing views | Handheld images, COLMAP poses, depth bounds<br><em>NeRF subset: 8 scenes, 20–62 images per scene</em> | Held-out views, no independent high-accuracy geometry<br><strong>Evaluation:</strong> Forward-facing view synthesis, robustness to sparse input |
| **[Mip-NeRF 360](https://jonbarron.info/mipnerf360/)** [\[128\]](references.md#ref-128)<br>[Paper](<https://openaccess.thecvf.com/content/CVPR2022/html/Barron_Mip-NeRF_360_Unbounded_Anti-Aliased_Neural_Radiance_Fields_CVPR_2022_paper.html>) · [GitHub](https://github.com/google-research/multinerf)<br>Real unbounded scenes | Surrounding views, COLMAP poses, training and test splits<br><em>9 scenes (4 indoor, 5 outdoor), about 100–300 images each</em> | Held-out views, no common geometric ground truth<br><strong>Evaluation:</strong> PSNR, SSIM, LPIPS, training and rendering efficiency |
| **[RealEstate10K](https://google.github.io/realestate10k/)** [\[238\]](references.md#ref-238)<br>[Paper](<https://arxiv.org/abs/1805.09817>) · [GitHub](https://github.com/google/stereo-magnification)<br>Residential properties | Frames, timestamps, intrinsics, trajectories from SLAM and bundle adjustment<br><em>About 80,000 clips and 10 million frames from some 10,000 videos</em> | Target frames, estimated cameras, no consistent high-accuracy geometry<br><strong>Evaluation:</strong> Novel views across scenes, sparse inputs, pose conditioning |
| **[ACID](https://infinite-nature.github.io/)** [\[239\]](references.md#ref-239)<br>[Paper](<https://arxiv.org/abs/2012.09855>) · [GitHub](https://github.com/google-research/google-research/tree/master/infinite_nature)<br>Aerial views of coastlines and landscapes | Drone imagery, continuous camera paths, SfM parameters<br><em>765 videos, about 13,000 tracks and 2.1 million posed frames</em> | Target frames and SfM poses, no survey-grade laser scans<br><strong>Evaluation:</strong> Outdoor synthesis, long camera paths, transfer across scenes |
| **[Deep Blending](https://repo-sam.inria.fr/fungraph/deep-blending/)** [\[240\]](references.md#ref-240)<br>[Paper](<https://doi.org/10.1145/3272127.3275084>)<br>Real interiors | Multiview images, camera parameters, training and target views<br><em>Public subset: Dr Johnson and Playroom</em> | Target images, no independent high-accuracy geometry<br><strong>Evaluation:</strong> PSNR, SSIM, LPIPS under complex lighting |

## SLAM and RGB-D mapping

The first five entries are general benchmarks. The remaining five include field recordings in confined spaces. Check whether a sequence has a continuous reference trajectory before computing absolute trajectory error.

| Dataset and access | Inputs and scale | Reference data and evaluation |
| --- | --- | --- |
| **[TUM RGB-D](https://cvg.cit.tum.de/data/datasets/rgbd-dataset)** [\[241\]](references.md#ref-241)<br>[Paper](<https://doi.org/10.1109/IROS.2012.6385773>)<br>Indoor RGB-D | Synchronized RGB, depth, acceleration, calibration, timestamps<br><em>39 static or dynamic sequences, handheld or robotic</em> | Camera trajectories from motion capture or precision tracking<br><strong>Evaluation:</strong> ATE, RPE, depth error, map quality |
| **[EuRoC MAV](https://projects.asl.ethz.ch/datasets/euroc-mav/)** [\[242\]](references.md#ref-242)<br>[Paper](<https://doi.org/10.1177/0278364915620033>)<br>Industrial halls and tracking rooms | Stereo grayscale images, IMU, synchronization, calibration<br><em>11 visual-inertial sequences in 2 indoor settings</em> | Vicon or laser tracker trajectories<br><strong>Evaluation:</strong> ATE, RPE, rotation error, fast motion |
| **[KITTI Odometry](https://www.cvlibs.net/datasets/kitti/eval_odometry.php)** [\[243\]](references.md#ref-243)<br>[Paper](<https://www.cvlibs.net/publications/Geiger2012CVPR.pdf>)<br>Roads and urban traffic | Mono or stereo images, Velodyne scans, GPS/IMU, calibration<br><em>22 sequences: 00–10 with ground truth, 11–21 for testing</em> | GPS and inertial trajectories for training sequences<br><strong>Evaluation:</strong> Segment drift in position and rotation, long runs, speed |
| **[ScanNet](https://github.com/ScanNet/ScanNet)** [\[244\]](references.md#ref-244)<br>[Paper](<https://openaccess.thecvf.com/content_cvpr_2017/html/Dai_ScanNet_Richly-Annotated_3D_CVPR_2017_paper.html>) · [Tools](https://github.com/ScanNet/ScanNet)<br>Rooms, offices, homes | RGB-D video, trajectories, meshes, classes, instances<br><em>1,513 scans of 707 spaces, about 2.5 million RGB-D frames</em> | Camera poses, meshes, semantic and instance labels<br><strong>Evaluation:</strong> Trajectory, depth, surface and semantic quality |
| **[Replica](https://github.com/facebookresearch/Replica-Dataset)** [\[245\]](references.md#ref-245)<br>[Paper](<https://arxiv.org/abs/1906.05797>) · [Tools](https://github.com/facebookresearch/Replica-Dataset)<br>Simulated interiors | Textured meshes, rendered RGB-D, trajectories, normals, semantics<br><em>18 rooms or buildings</em> | Precise meshes, depth, poses, class and instance labels<br><strong>Evaluation:</strong> ATE, depth error, map and rendering quality |
| **[SubT-MRS](https://sairlab.org/subtmrs/)** [\[16\]](references.md#ref-16)<br>[Paper](<https://doi.org/10.48550/arXiv.2307.07607>)<br>Subsurface, indoor, outdoor, and mixed settings | LiDAR, fisheye images, IMU, thermal data, calibration by sequence<br><em>Over 30 degraded settings, multiple platforms and motion types</em> | Trajectories and 3D maps with varying coverage<br><strong>Evaluation:</strong> ATE, recovery from degradation and sensor failure |
| **[SubT-Tunnel](https://github.com/subtchallenge/tunnel_urban_reference_datasets)** [\[246\]](references.md#ref-246)<br>[Paper](<https://doi.org/10.1109/ICRA40945.2020.9197156>)<br>Mine tunnels | LiDAR, stereo, thermal and inertial data<br><em>5 mine routes</em> | Surveyed targets and site scans, no continuous reference path<br><strong>Evaluation:</strong> Map consistency, target location error |
| **[MIN3D](https://github.com/3DOM-FBK/MIN3D)** [\[247\]](references.md#ref-247)<br>[Paper](<https://doi.org/10.1007/s41064-023-00260-0>)<br>Walim mine workings and campus, Poland | Stereo, RGB-D, thermal, LiDAR, IMU<br><em>8 sequences, 5 recorded underground</em> | Survey-grade terrestrial laser scans<br><strong>Evaluation:</strong> Surface error, coverage, low texture |
| **[UrbanNav-HK-Tunnel-1](https://github.com/IPNL-POLYU/UrbanNavDataset/tree/master/UrbanNav-HK-Tunnel-1)** [\[248\]](references.md#ref-248)<br>[Paper](<https://doi.org/10.33012/navi.602>)<br>Subsea road tunnel, Hong Kong | Multiple LiDARs, stereo, IMU, GNSS<br><em>1 sequence, 3.15 km</em> | Postprocessed trajectory checked against survey maps<br><strong>Evaluation:</strong> Tracking loss, degeneracy, drift |
| **[SIAR](https://robotics.upo.es/datasets/echord/)** [\[249\]](references.md#ref-249)<br>[Paper](<https://doi.org/10.1002/rob.21976>)<br>Barcelona sewers | Multiple RGB-D streams, wheel odometry, attitude<br><em>Several public wheeled robot sequences</em> | Manhole locations and sewer GIS<br><strong>Evaluation:</strong> Junctions and local error, not full-route ATE |

## Training data for 3D vision

The amount of supervision depends on the label. For example, only a subset of CO3D videos have point clouds.

| Dataset and access | Inputs and scale | Reference data and evaluation |
| --- | --- | --- |
| **[ShapeNetCore v2](https://huggingface.co/ShapeNet)** [\[250\]](references.md#ref-250)<br>[Paper](<https://arxiv.org/abs/1512.03012>)<br>Synthetic CAD objects | CAD meshes, voxels, point clouds, multiview renderings<br><em>About 51,300 models in 55 categories</em> | Complete CAD models and category labels<br><strong>Evaluation:</strong> IoU, Chamfer distance, EMD, normal consistency |
| **[CO3D](https://github.com/facebookresearch/co3d)** [\[251\]](references.md#ref-251)<br>[Paper](<https://arxiv.org/abs/2109.00512>)<br>Videos of real objects | Video frames, object masks, camera parameters, categories, SfM clouds<br><em>18,619 videos, 50 classes, 1.5 million frames, 5,625 videos with point clouds</em> | Cameras, masks, point clouds for a subset of videos<br><strong>Evaluation:</strong> Category-level reconstruction, novel views, transfer across instances |
| **[MegaDepth](https://www.cs.cornell.edu/projects/megadepth/)** [\[252\]](references.md#ref-252)<br>[Paper](<https://openaccess.thecvf.com/content_cvpr_2018/html/Li_MegaDepth_Learning_Single-View_CVPR_2018_paper.html>)<br>Online landmark photos | Internet photos, SfM cameras, MVS depth, sparse clouds<br><em>196 sites, about 130,000 usable images</em> | SfM and MVS depth and geometry with gaps and noise<br><strong>Evaluation:</strong> Monocular depth, matching, relative pose, scene transfer |
| **[BlendedMVS](https://github.com/YoYo000/BlendedMVS)** [\[253\]](references.md#ref-253)<br>[Paper](<https://openaccess.thecvf.com/content_CVPR_2020/html/Yao_BlendedMVS_A_Large-Scale_Dataset_for_Generalized_Multi-View_Stereo_Networks_CVPR_2020_paper.html>)<br>Real indoor and outdoor scenes at varied scales | Blended RGB renderings, camera parameters, depth maps, reference geometry<br><em>113 scenes, 17,818 images, 20–1,000 per scene</em> | Dense depth maps, point clouds or meshes<br><strong>Evaluation:</strong> Depth error, accuracy, completeness, F-score |
| **[DL3DV-10K](https://dl3dv-10k.github.io/DL3DV-10K/)** [\[254\]](references.md#ref-254)<br>[Paper](<https://arxiv.org/abs/2312.16256>)<br>Large real indoor and outdoor scenes | Long videos, frames, COLMAP poses, scene attributes<br><em>10,510 4K videos, 51.2 million frames, 65 site types, 140 scenes for view synthesis</em> | Estimated cameras, target views, processed geometry<br><strong>Evaluation:</strong> Novel views, effect of training scale, generalization |
| **[SemanticKITTI](https://www.semantic-kitti.org/)** [\[255\]](references.md#ref-255)<br>[Paper](<https://openaccess.thecvf.com/content_ICCV_2019/html/Behley_SemanticKITTI_A_Dataset_for_Semantic_Scene_Understanding_of_LiDAR_Sequences_ICCV_2019_paper.html>)<br>Urban roads | KITTI odometry scans with pointwise class and instance labels<br><em>22 sequences, 43,552 scans, 19 evaluation classes</em> | Pointwise semantic and instance labels<br><strong>Evaluation:</strong> Mean and class IoU, temporal consistency |

## Active exploration

A recorded route cannot supply new observations after the robot chooses a different branch. A simulator can render observations from the poses the robot actually visits. The list distinguishes simulators from the scenes they use.

| Dataset and access | Inputs and scale | Reference data and evaluation |
| --- | --- | --- |
| **[Habitat-Sim](https://github.com/facebookresearch/habitat-sim)** [\[256\]](references.md#ref-256)<br>[Paper](<https://arxiv.org/abs/1904.01201>) · [GitHub](https://github.com/facebookresearch/habitat-sim)<br>Navigable virtual interiors | Scene and navigation meshes, RGB, depth, semantics, pose and action logs<br><em>Depends on the HM3D, Matterport3D, Gibson, or Replica scenes loaded</em> | Simulated poses, depth, labels, free space, collisions<br><strong>Evaluation:</strong> Time, path length, coverage, collisions, success rate, SPL |
| **[Matterport3D](https://github.com/niessner/Matterport)** [\[257\]](references.md#ref-257)<br>[Paper](<https://arxiv.org/abs/1709.06158>)<br>Homes, offices, public buildings | RGB‑D panoramas, poses, textured meshes, floor regions and object labels<br><em>90 buildings, 10,800 panoramas and 194,400 RGB‑D images</em> | 3D scans, regions, object instances and semantics<br><strong>Evaluation:</strong> Success rate, SPL, coverage, semantic discovery rate |
| **[Replica](https://github.com/facebookresearch/Replica-Dataset)** [\[245\]](references.md#ref-245)<br>[Paper](<https://arxiv.org/abs/1906.05797>) · [Tools](https://github.com/facebookresearch/Replica-Dataset)<br>Simulated interiors | Meshes, textures, rendered RGB-D, poses, normals, semantics<br><em>18 rooms or buildings</em> | Precise meshes, depth, poses and labels<br><strong>Evaluation:</strong> Completeness, depth and trajectory errors, map quality |
| **[Gazebo](https://gazebosim.org/)** [\[258\]](references.md#ref-258)<br>[Paper](<https://doi.org/10.1109/IROS.2004.1389727>)<br>Indoor, outdoor and industrial simulations | World and robot models, camera, LiDAR, IMU and RGB-D data<br><em>User-defined worlds, robots and tasks</em> | Simulated poses, maps, obstacles, collisions, sensor states<br><strong>Evaluation:</strong> Path length, time, coverage, collisions, energy use |
| **[DARPA SubT virtual courses](https://github.com/subtchallenge/subt_resources/blob/main/3-Datasets.md#virtual-ground-truth)** [\[259\]](references.md#ref-259)<br>Tunnels, caves, urban subsurface | Scene models and point clouds sampled from meshes<br><em>Scenes released by circuit</em> | Known geometry and target locations<br><strong>Evaluation:</strong> Coverage, targets found, branches visited, travel time |

## Dynamic scenes and 4DGS

A held-out camera tests view synthesis at a given time. Evaluating motion also requires correspondences or reference tracks across frames.

| Dataset and access | Inputs and scale | Reference data and evaluation |
| --- | --- | --- |
| **[D-NeRF](https://github.com/albertpumarola/D-NeRF)** [\[260\]](references.md#ref-260)<br>[Paper](<https://openaccess.thecvf.com/content/CVPR2021/html/Pumarola_D-NeRF_Neural_Radiance_Fields_for_Dynamic_Scenes_CVPR_2021_paper.html>) · [GitHub](https://github.com/albertpumarola/D-NeRF)<br>Synthetic moving objects | 800 × 800 RGB images, poses, timestamps<br><em>8 scenes, about 50–200 frames each</em> | Exact cameras, target images, synthetic timing<br><strong>Evaluation:</strong> Dynamic view synthesis and deformation |
| **[HyperNeRF](https://hypernerf.github.io/)** [\[261\]](references.md#ref-261)<br>[Paper](<https://arxiv.org/abs/2106.13228>) · [GitHub](https://github.com/google/hypernerf)<br>Handheld monocular video | Video, camera parameters, time, splits<br><em>Validation, interpolation and qualitative subsets</em> | Held-out views or times, no common surface reference<br><strong>Evaluation:</strong> Topology changes, motion, interpolation |
| **[Neural 3D Video](https://github.com/facebookresearch/Neural_3D_Video)** [\[262\]](references.md#ref-262)<br>[Paper](<https://openaccess.thecvf.com/content/CVPR2022/html/Li_Neural_3D_Video_Synthesis_From_Multi-View_Video_CVPR_2022_paper.html>)<br>Dynamic interiors | Synchronized videos, calibration, target views<br><em>6 common scenes, 18 cameras, 10 s at 30 fps</em> | Timing, poses, held-out camera images<br><strong>Evaluation:</strong> High-resolution rendering, speed, storage |
| **[PanopticSports](https://github.com/JonathonLuiten/Dynamic3DGaussians)** [\[226\]](references.md#ref-226)<br>[Paper](<https://arxiv.org/abs/2308.09713>) · [GitHub](https://github.com/JonathonLuiten/Dynamic3DGaussians)<br>Human and object motion | 27 training and 4 test views, initial depth, masks<br><em>6 sequences, each with 150 frames from 31 cameras</em> | Synchronized poses, target views, 3D tracks<br><strong>Evaluation:</strong> Tracking, trajectory error, novel views |

## Semantic reconstruction

Semantic labels distinguish categories. Instance labels distinguish individual objects in the same category, such as adjacent lining segments.

| Dataset and access | Inputs and scale | Reference data and evaluation |
| --- | --- | --- |
| **[ScanNet](https://github.com/ScanNet/ScanNet)** [\[244\]](references.md#ref-244)<br>[Paper](<https://openaccess.thecvf.com/content_cvpr_2017/html/Dai_ScanNet_Richly-Annotated_3D_CVPR_2017_paper.html>) · [Tools](https://github.com/ScanNet/ScanNet)<br>Real interiors | RGB-D video, trajectories, mesh, classes, instances<br><em>1,513 scans, 707 spaces, about 2.5 million RGB-D frames</em> | Poses, meshes, semantic and instance labels<br><strong>Evaluation:</strong> mIoU, instances, geometry, generalization |
| **[Replica](https://github.com/facebookresearch/Replica-Dataset)** [\[245\]](references.md#ref-245)<br>[Paper](<https://arxiv.org/abs/1906.05797>) · [Tools](https://github.com/facebookresearch/Replica-Dataset)<br>Simulated interiors | Rendered RGB-D, poses, meshes, normals, labels<br><em>18 rooms or buildings</em> | Exact geometry, depth, poses and semantics<br><strong>Evaluation:</strong> Semantic fusion, geometry, map queries |
| **[LERF](https://www.lerf.io/)** [\[216\]](references.md#ref-216)<br>[Paper](<https://openaccess.thecvf.com/content/ICCV2023/html/Kerr_LERF_Language_Embedded_Radiance_Fields_ICCV_2023_paper.html>) · [GitHub](https://github.com/kerrj/lerf)<br>Real objects and tabletops | Images, COLMAP poses, queries, target labels<br><em>Includes figurines, ramen, and teatime</em> | Relevance, boxes or masks<br><strong>Evaluation:</strong> Open-vocabulary localization, segmentation, query speed |
| **[3D-OVS](https://github.com/Kunhao-Liu/3D-OVS)** [\[263\]](references.md#ref-263)<br>[Paper](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/a76b693f36916a5ed84d6e5b39a0dc03-Abstract-Conference.html>) · [GitHub](https://github.com/Kunhao-Liu/3D-OVS)<br>Real interiors and exteriors | Images, COLMAP poses, class names, test masks<br><em>10 scenes, 5 labeled views each, 305 queries</em> | Test masks by class, text queries<br><strong>Evaluation:</strong> Open-vocabulary segmentation, boundaries |
| **[SemanticKITTI](https://www.semantic-kitti.org/)** [\[255\]](references.md#ref-255)<br>[Paper](<https://openaccess.thecvf.com/content_ICCV_2019/html/Behley_SemanticKITTI_A_Dataset_for_Semantic_Scene_Understanding_of_LiDAR_Sequences_ICCV_2019_paper.html>)<br>Road LiDAR | LiDAR, poses, point labels, moving instances<br><em>22 sequences, 43,552 scans</em> | Pointwise classes and instances<br><strong>Evaluation:</strong> Temporal labels, moving classes, consistency |
| **[Seg2Tunnel](https://github.com/linwei0763/Seg2Tunnel)** [\[264\]](references.md#ref-264)<br>[Paper](<https://doi.org/10.1016/j.tust.2024.105735>) · [Request access](https://github.com/linwei0763/Seg2Tunnel)<br>New and operational shield tunnels | Terrestrial laser scans by ring and segment<br><em>5 tunnels</em> | Hierarchical class and instance labels<br><strong>Evaluation:</strong> Lining classes and instances, not trajectories |

[Back to the survey](README.md) · [Reference index](references.md)
