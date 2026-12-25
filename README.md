<h1 align="center">3D Reconstruction in Confined Spaces:<br>A Survey of Methods, Datasets, and Applications</h1>

## Abstract

In tunnels, mines and caves, poor lighting obscures surface detail, while repetitive geometry makes it difficult for robots to track their position. We review eight approaches to 3D reconstruction in confined spaces, the datasets used to evaluate them and their applications in inspection, exploration and rescue. Few benchmarks test whether robots can recover from tracking failures or how gaps in a map affect navigation.

<table align="center"><tr><td align="center" width="25%"><a href="references.md"><strong>303</strong><br>References</a></td><td align="center" width="25%"><a href="#reconstruction-methods"><strong>8</strong><br>Method families</a></td><td align="center" width="25%"><a href="datasets.md"><strong>7</strong><br>Dataset tables</a></td><td align="center" width="25%"><a href="#applications"><strong>5</strong><br>Applications</a></td></tr></table>

<p align="center">
  <a href="#overview">Overview</a> &nbsp; · &nbsp;
  <a href="#field-datasets">Field datasets</a> &nbsp; · &nbsp;
  <a href="#evaluation-metrics">Evaluation</a> &nbsp; · &nbsp;
  <a href="#research-directions">Research directions</a> &nbsp; · &nbsp;
  <a href="#citation">Citation</a> &nbsp; · &nbsp;
  <a href="#contact-and-contributions">Contact</a>
</p>

## Overview

![Taxonomy of the eight 3D reconstruction approaches covered in this survey [17–23].](figures/fig-02.png)

<p align="center"><em>Taxonomy of the eight 3D reconstruction approaches covered in this survey [<a href="references.md#ref-17">17</a>–<a href="references.md#ref-23">23</a>].</em></p>

<details>
<summary><strong>Research timeline</strong> · 2016–2026</summary>

![Evolution of 3D reconstruction research and representative surveys from 2016 to 2026 [1,3,5,8–12].](figures/fig-01.png)

<p align="center"><em>Evolution of 3D reconstruction research and representative surveys from 2016 to 2026 [<a href="references.md#ref-1">1</a>,<a href="references.md#ref-3">3</a>,<a href="references.md#ref-5">5</a>,<a href="references.md#ref-8">8</a>–<a href="references.md#ref-12">12</a>].</em></p>

</details>

## Reconstruction methods

A single inspection in a confined space can involve several of the eight methods below. In a utility tunnel, for example, a robot may use SLAM to track its position, identify a valve on the 3D map and plan another view if a pipe blocks the camera.

Each section pairs general methods published in 2025 and 2026 with studies in confined spaces from across the survey. The [application studies](#applications) show how robots and surveyors use the resulting maps. For earlier methods, see Section 3 of the survey and the [reference index](references.md).

*A dash in the Code column means no public implementation was verified.*

### Offline 3D reconstruction

To measure pitting inside a sewer pipe, surveyors reconstruct the pipe wall from overlapping photographs after the inspection. In the scaled model, the intact surface around each pit provides a reference for measuring its depth.

<details>
<summary><strong>Selected studies</strong> · Camera poses, point clouds and meshes · 2 general methods, 6 studies in confined spaces</summary>

**General methods**

| Method or study | Focus | Publication | Code |
| --- | --- | --- | --- |
| **SPE-MVS** [\[45\]](references.md#ref-45)<br>[Project](https://github.com/bdwsq1996/SPE-MVS) | Using monocular depth priors to encode spatial position in multiview stereo | [CVPR 2026](<https://openaccess.thecvf.com/content/CVPR2026/html/Wang_SPE-MVS_Spatial_Position_Encoding_Enhanced_Multi-View_Stereo_with_Monocular_Depth_CVPR_2026_paper.html>) | - |
| **MVSAnywhere** [\[44\]](references.md#ref-44) | Estimating depth in unseen scenes from multiple calibrated views | [CVPR 2025](<https://arxiv.org/abs/2503.22430>) | [GitHub](https://github.com/nianticlabs/mvsanywhere) |

**Studies in confined spaces**

| Method or study | Setting and task | Publication | Code |
| --- | --- | --- | --- |
| **Charbonnier et al.** [\[55\]](references.md#ref-55) | Comparing photogrammetry and terrestrial laser scanning in a canal tunnel | [ISPRS Archives 2013](<https://doi.org/10.5194/isprsarchives-xl-5-w2-171-2013>) | - |
| **Xue et al.** [\[58\]](references.md#ref-58) | Recovering scale and measuring changes in Shanghai metro tunnel profiles with SfM and DLT | [Underground Space 2021](<https://doi.org/10.1016/j.undsp.2020.01.002>) | - |
| **Janiszewski et al.** [\[60\]](references.md#ref-60) | Checking a tunnel model from a 360° camera against laser scans | [Remote Sensing 2022](<https://doi.org/10.3390/rs14215494>) | - |
| **Ma et al.** [\[61\]](references.md#ref-61) | Measuring pit depth, area and perimeter in sewer pipes | [TUST 2023](<https://doi.org/10.1016/j.tust.2023.105345>) | - |
| **Liu et al.** [\[63\]](references.md#ref-63) | Combining robot localization, defect detection and multiview reconstruction in sewers | [Sensors 2024](<https://doi.org/10.3390/s24237557>) | - |
| **Dahanayaka et al.** [\[64\]](references.md#ref-64) | Comparing surveys of a tunnel over time | [TUST 2026](<https://doi.org/10.1016/j.tust.2025.107181>) | - |

</details>

### Simultaneous localization and mapping

In confined spaces such as long, straight mine tunnels, successive LiDAR scans often show nearly identical cross sections. The walls constrain a robot’s lateral position but give little indication of how far it has traveled along the tunnel.

<details>
<summary><strong>Workflow and studies</strong> · Robot trajectory and map · 2 general methods, 5 studies in confined spaces</summary>

![SLAM workflow and commonly used sensors [65–69].](figures/fig-04.png)

<p align="center"><em>SLAM workflow and commonly used sensors [<a href="references.md#ref-65">65</a>–<a href="references.md#ref-69">69</a>].</em></p>

**General methods**

| Method or study | Focus | Publication | Code |
| --- | --- | --- | --- |
| **FAST-LIVO2** [\[89\]](references.md#ref-89) | Direct pose estimation from LiDAR scans, image patches and inertial data | [IEEE T-RO 2025](<https://arxiv.org/abs/2408.14035>) | [GitHub](https://github.com/hku-mars/FAST-LIVO2) |
| **GS-LIVO** [\[101\]](references.md#ref-101) | Updating a Gaussian map online with LiDAR, camera and IMU measurements | [IEEE T-RO 2025](<https://arxiv.org/abs/2501.08672>) | [GitHub](https://github.com/HKUST-Aerial-Robotics/GS-LIVO) |

**Studies in confined spaces**

| Method or study | Setting and task | Publication | Code |
| --- | --- | --- | --- |
| **Zlot and Bosse** [\[110\]](references.md#ref-110) | Mobile laser mapping of more than 17 km of passages at Northparkes mine | [J. Field Robotics 2014](<https://doi.org/10.1002/rob.21504>) | - |
| **LAMP** [\[13\]](references.md#ref-13) | Mapping and localization during exploration of underground passages with few visual cues | [arXiv 2020](<https://doi.org/10.48550/arXiv.2003.01744>) | [GitHub](https://github.com/NeBula-Autonomy/LAMP) |
| **Ramezani et al.** [\[113\]](references.md#ref-113) | Testing LiDAR registration and loop closure on a legged robot at an industrial site | [ICRA 2020](<https://arxiv.org/abs/2001.10249>) | - |
| **CompSLAM** [\[115\]](references.md#ref-115) | Selecting complementary odometry estimates as underground conditions change | [arXiv 2025](<https://doi.org/10.48550/arXiv.2505.06483>) | [GitHub](https://github.com/leggedrobotics/compslam_subt) |
| **R3LIO** [\[90\]](references.md#ref-90) | Reflectivity constraints in corridors and tunnels | [ISPRS JPRS 2026](<https://doi.org/10.1016/j.isprsjprs.2026.06.012>) | [GitHub](https://github.com/zzywhu/R3LIO) |

</details>

### Neural implicit fields

A neural radiance field can reproduce the appearance of a rescue shaft even when it places the wall at the wrong depth. In a [controlled experiment](https://doi.org/10.3390/s26123847), researchers fitted circles to cross sections of the reconstructed shaft and compared the fitted radii with half the measured shaft diameter.

<details>
<summary><strong>Workflow and studies</strong> · Radiance and surface geometry · 1 general method, 2 studies in confined spaces</summary>

![Scene representation and rendering in NeRF [18,116].](figures/fig-05.png)

<p align="center"><em>Scene representation and rendering in NeRF [<a href="references.md#ref-18">18</a>,<a href="references.md#ref-116">116</a>].</em></p>

**General methods**

| Method or study | Focus | Publication | Code |
| --- | --- | --- | --- |
| **NeRFPrior** [\[151\]](references.md#ref-151) | Using radiance field predictions to fit a signed distance field to indoor surfaces | [CVPR 2025](<https://openaccess.thecvf.com/content/CVPR2025/html/Zhang_NeRFPrior_Learning_Neural_Radiance_Field_as_a_Prior_for_Indoor_CVPR_2025_paper.html>) | [GitHub](https://github.com/wen-yuan-zhang/NeRFPrior) |

**Studies in confined spaces**

| Method or study | Setting and task | Publication | Code |
| --- | --- | --- | --- |
| **SiLVR** [\[152\]](references.md#ref-152) | Using LiDAR depth and normals to constrain radiance fields at industrial and simulated disaster sites | [IEEE T-RO 2026](<https://arxiv.org/abs/2502.02657>) | [GitHub](https://github.com/ori-drs/silvr) |
| **Gu et al.** [\[153\]](references.md#ref-153) | Checking fitted cross sections of a rescue shaft against a measured diameter in a controlled experiment | [Sensors 2026](<https://doi.org/10.3390/s26123847>) | - |

</details>

### 3D Gaussian splatting

For leak mapping in a utility tunnel, the centerline and cross sections help constrain Gaussians to the lining. Fusing depth maps rendered from several viewpoints produces a surface mesh on which inspectors can mark leaks and measure their extent.

<details>
<summary><strong>Workflow and studies</strong> · Explicit Gaussian scene representation · 5 general methods, 4 studies in confined spaces</summary>

![Scene representation, optimization, and rendering in 3DGS.](figures/fig-06.png)

<p align="center"><em>Scene representation, optimization, and rendering in 3DGS.</em></p>

**General methods**

| Method or study | Focus | Publication | Code |
| --- | --- | --- | --- |
| **ARGP** [\[166\]](references.md#ref-166) | Pruning low-opacity Gaussians and selectively restoring them during fine-tuning | [IEEE TCSVT 2026](<https://ieeexplore.ieee.org/abstract/document/11421426>) | [GitHub](https://github.com/Sinyo-Liu/ARGP) |
| **SurfaceSplat** [\[163\]](references.md#ref-163) | Refining a signed distance field with views rendered from Gaussians | [ICCV 2025](<https://arxiv.org/abs/2507.15602>) | [GitHub](https://github.com/aim-uofa/SurfaceSplat) |
| **PGSR** [\[160\]](references.md#ref-160) | Recovering surfaces with planar Gaussians and multiview depth constraints | [IEEE TVCG 2025](<https://arxiv.org/abs/2406.06521>) | [GitHub](https://github.com/zju3dv/PGSR) |
| **DN-Splatter** [\[161\]](references.md#ref-161) | Using depth and surface normals to guide Gaussian fitting and mesh extraction | [WACV 2025](<https://arxiv.org/abs/2403.17822>) | [GitHub](https://github.com/DivingFishes/dn-splatter) |
| **Speedy-Splat** [\[165\]](references.md#ref-165) | Limiting the pixels each Gaussian affects and pruning redundant Gaussians | [CVPR 2025](<https://openaccess.thecvf.com/content/CVPR2025/html/Hanson_Speedy-Splat_Fast_3D_Gaussian_Splatting_with_Sparse_Pixels_and_Sparse_CVPR_2025_paper.html>) | [GitHub](https://github.com/j-alex-hanson/speedy-splat) |

**Studies in confined spaces**

| Method or study | Setting and task | Publication | Code |
| --- | --- | --- | --- |
| **DLG-GS** [\[173\]](references.md#ref-173) | Accounting for a moving light source when reconstructing tunnel walls | [Remote Sensing 2026](<https://doi.org/10.3390/rs18111705>) | - |
| **Wu et al.** [\[174\]](references.md#ref-174) | Constraining Gaussians to mine walls with a distance field derived from LiDAR scans | [Remote Sensing 2026](<https://doi.org/10.3390/rs18091386>) | - |
| **GTS-SLAM** [\[175\]](references.md#ref-175) | Registering scans and building dense Gaussian maps from underground mining vehicles | [Vehicles 2026](<https://doi.org/10.3390/vehicles8040079>) | - |
| **Qian et al.** [\[176\]](references.md#ref-176) | Using tunnel profiles to constrain the surface mesh and locate leaks in utility tunnels | [TUST 2026](<https://doi.org/10.1016/j.tust.2026.107920>) | - |

</details>

### Feed-forward reconstruction

Photographs taken far apart in a subway tunnel can show nearly identical stretches of lining. An image-based model may mistake one stretch for another. With mobile LiDAR scans as input, a feed-forward model starts from measured 3D points and uses their local arrangement to reconstruct the tunnel surface.

<details>
<summary><strong>Selected studies</strong> · Point maps, depth and camera estimates · 5 general methods, 1 study in confined spaces</summary>

**General methods**

| Method or study | Focus | Publication | Code |
| --- | --- | --- | --- |
| **Depth Anything 3** [\[189\]](references.md#ref-189) | Predicting consistent depth maps and camera rays across views | [ICLR 2026](<https://arxiv.org/abs/2511.10647>) | [GitHub](https://github.com/ByteDance-Seed/Depth-Anything-3) |
| **VGGT** [\[181\]](references.md#ref-181) | Joint prediction of cameras, depth, point maps and point tracks | [CVPR 2025](<https://openaccess.thecvf.com/content/CVPR2025/html/Wang_VGGT_Visual_Geometry_Grounded_Transformer_CVPR_2025_paper.html>) | [GitHub](https://github.com/facebookresearch/vggt) |
| **CUT3R** [\[180\]](references.md#ref-180) | Updating a persistent scene representation as new images arrive | [CVPR 2025](<https://openaccess.thecvf.com/content/CVPR2025/html/Wang_Continuous_3D_Perception_Model_with_Persistent_State_CVPR_2025_paper.html>) | [GitHub](https://github.com/CUT3R/CUT3R) |
| **MV-DUSt3R+** [\[191\]](references.md#ref-191) | Reconstructing a scene from sparse views in a single forward pass | [CVPR 2025](<https://openaccess.thecvf.com/content/CVPR2025/html/Tang_MV-DUSt3R_Single-Stage_Scene_Reconstruction_from_Sparse_Views_In_2_Seconds_CVPR_2025_paper.html>) | [GitHub](https://github.com/facebookresearch/mvdust3r) |
| **NoPoSplat** [\[186\]](references.md#ref-186) | Gaussian reconstruction from sparse images without known poses | [ICLR 2025](<https://arxiv.org/abs/2410.24207>) | [GitHub](https://github.com/cvg/NoPoSplat) |

**Studies in confined spaces**

| Method or study | Setting and task | Publication | Code |
| --- | --- | --- | --- |
| **Lu et al.** [\[190\]](references.md#ref-190) | Aggregating local point and voxel features to recover subway tunnel surfaces and textures from mobile LiDAR | [ISPRS JPRS 2025](<https://doi.org/10.1016/j.isprsjprs.2025.09.015>) | [GitHub](https://github.com/laitylyyy/ly) |

</details>

### Active reconstruction and viewpoint planning

Where should a robot scan next when it reaches a dead end in a mine? The next useful viewpoint may be back at a junction. A map of the surveyed passages lets the robot plan a return route and approach an unexplored branch.

<details>
<summary><strong>Workflow and studies</strong> · Where to observe next · 1 general method, 3 studies in confined spaces</summary>

![Active reconstruction through next-best-view selection, path planning, and map updates.](figures/fig-08.png)

<p align="center"><em>Active reconstruction through next-best-view selection, path planning, and map updates.</em></p>

**General methods**

| Method or study | Focus | Publication | Code |
| --- | --- | --- | --- |
| **PB-NBV** [\[199\]](references.md#ref-199) | Ranking viewpoints by projecting ellipsoids fitted to clusters of voxels | [IEEE RA-L 2025](<https://arxiv.org/abs/2501.10663>) | [GitHub](https://github.com/dspangpang/pb_nbv) |

**Studies in confined spaces**

| Method or study | Setting and task | Publication | Code |
| --- | --- | --- | --- |
| **Dang et al.** [\[205\]](references.md#ref-205) | Graph-based planning for underground exploration | [IROS 2019](<https://doi.org/10.1109/iros40897.2019.8968151>) | [GitHub](https://github.com/ntnu-arl/gbplanner_ros) |
| **TARE** [\[208\]](references.md#ref-208) | Planning local and global routes in a multilevel garage and a large building at the SubT Challenge | [RSS 2021](<https://doi.org/10.15607/RSS.2021.XVII.018>) | [GitHub](https://github.com/caochao39/tare_planner) |
| **CERBERUS** [\[210\]](references.md#ref-210)<br>[Data](https://github.com/leggedrobotics/cerberus_darpa_subt_datasets) | Merging maps and locating targets in the Tunnel and Urban Circuits of the SubT Challenge | [Field Robotics 2022](<https://arxiv.org/abs/2201.07067>) | - |

</details>

### Semantic 3D reconstruction

A pipe bracket belongs on the equipment map of a utility tunnel but can distort a cross section fitted to the wall. Semantic labels let surveyors exclude the bracket from the fit without removing it from the map.

<details>
<summary><strong>Selected studies</strong> · Labels, instances and language queries · 3 general methods, 3 studies in confined spaces</summary>

**General methods**

| Method or study | Focus | Publication | Code |
| --- | --- | --- | --- |
| **Uni3R** [\[221\]](references.md#ref-221) | Predicting geometry and semantic features together from unposed images | [CVPR 2026](<https://openaccess.thecvf.com/content/CVPR2026/html/Sun_Uni3R_Unified_3D_Reconstruction_and_Semantic_Understanding_via_Generalizable_Gaussian_CVPR_2026_paper.html>) | [GitHub](https://github.com/HorizonRobotics/Uni3R) |
| **GenSplat** [\[222\]](references.md#ref-222)<br>[Project](https://github.com/fawnliu/GenSplat) | Locating objects in new Gaussian scenes from natural language queries | [CVPR 2026](<https://openaccess.thecvf.com/content/CVPR2026/html/Liu_GenSplat_Bridging_the_Generalization_Gap_in_3DGS_Language_Comprehension_CVPR_2026_paper.html>) | - |
| **LangSplatV2** [\[220\]](references.md#ref-220) | Fast rendering of high-dimensional language features | [NeurIPS 2025](<https://proceedings.neurips.cc/paper_files/paper/2025/hash/feb14cd8a37e800f38edba497e847363-Abstract-Conference.html>) | [GitHub](https://github.com/ZhaoYujie2002/LangSplatV2) |

**Studies in confined spaces**

| Method or study | Setting and task | Publication | Code |
| --- | --- | --- | --- |
| **CaveSeg** [\[223\]](references.md#ref-223) | Locating an underwater cave guideline in 3D from image segments and camera poses | [arXiv 2023](<https://doi.org/10.48550/arXiv.2309.11038>) | - |
| **MFPNet** [\[224\]](references.md#ref-224) | Classifying components in an existing tunnel point cloud | [Sensors 2026](<https://doi.org/10.3390/s26030848>) | - |
| **Huang et al.** [\[225\]](references.md#ref-225) | Separating mine tunnel walls from equipment before fitting a centerline and cross sections | [Applied Sciences 2026](<https://doi.org/10.3390/app16063042>) | - |

</details>

### Dynamic reconstruction with 4D Gaussian splatting

As a robot moves through a dim tunnel, its lamp casts shifting shadows on stationary walls. A 4D Gaussian model needs to distinguish these changes in illumination from the motion of workers or vehicles.

<details>
<summary><strong>Selected studies</strong> · Scene geometry over time · 4 general methods, 1 study in confined spaces</summary>

**General methods**

| Method or study | Focus | Publication | Code |
| --- | --- | --- | --- |
| **4C4D** [\[231\]](references.md#ref-231) | Reconstructing dynamic scenes from video captured by four cameras | [CVPR 2026](<https://openaccess.thecvf.com/content/CVPR2026/html/Zhou_4C4D_4_Camera_4D_Gaussian_Splatting_CVPR_2026_paper.html>) | [GitHub](https://github.com/yangzf-1023/4C4D) |
| **4DSurf** [\[232\]](references.md#ref-232)<br>[Meshes](https://github.com/RyansLearning/4DSurf) | Aligning Gaussian motion with a changing surface across video frames | [CVPR 2026](<https://openaccess.thecvf.com/content/CVPR2026/html/Wu_4DSurf_High-Fidelity_Dynamic_Scene_Surface_Reconstruction_CVPR_2026_paper.html>) | - |
| **MoVieS** [\[233\]](references.md#ref-233) | Recovering geometry and motion from monocular video for novel view synthesis | [CVPR 2026](<https://openaccess.thecvf.com/content/CVPR2026/html/Lin_MoVieS_Motion-Aware_4D_Dynamic_View_Synthesis_in_One_Second_CVPR_2026_paper.html>) | [GitHub](https://github.com/chenguolin/MoVieS) |
| **GauSTAR** [\[230\]](references.md#ref-230) | Tracking deforming surfaces by attaching Gaussians to mesh faces | [CVPR 2025](<https://openaccess.thecvf.com/content/CVPR2025/html/Zheng_GauSTAR_Gaussian_Surface_Tracking_and_Reconstruction_CVPR_2025_paper.html>) | [GitHub](https://github.com/eth-ait/GauSTAR) |

**Studies in confined spaces**

| Method or study | Setting and task | Publication | Code |
| --- | --- | --- | --- |
| **ETR-GS** [\[154\]](references.md#ref-154) | Combining event observations and time-varying Gaussians to reconstruct motion under changing tunnel lighting | [Eng. Res. Express 2026](<https://doi.org/10.1088/2631-8695/ae7e42>) | - |

</details>

## Datasets and evaluation

### Field datasets

A laser scan can reveal a distorted tunnel wall but cannot tell us the robot’s position at every instant. A reference trajectory can reveal drift without showing whether the robot mapped the entire wall.

| Dataset and access | Setting | Reference data |
| --- | --- | --- |
| **[SubT-MRS](https://sairlab.org/subtmrs/)** [\[16\]](references.md#ref-16)<br>[Paper](<https://doi.org/10.48550/arXiv.2307.07607>) | Tunnels, caves and mixed terrain | Trajectories and maps vary by sequence. |
| **[SubT-Tunnel](https://github.com/subtchallenge/tunnel_urban_reference_datasets)** [\[246\]](references.md#ref-246)<br>[Paper](<https://doi.org/10.1109/ICRA40945.2020.9197156>) | Mine tunnels | Surveyed targets and site scans, without a continuous reference trajectory. |
| **[MIN3D](https://github.com/3DOM-FBK/MIN3D)** [\[247\]](references.md#ref-247)<br>[Paper](<https://doi.org/10.1007/s41064-023-00260-0>) | Walim mine and campus, Poland | Terrestrial laser scans for surface comparison. Five of eight sequences are underground. |
| **[UrbanNav-HK-Tunnel-1](https://github.com/IPNL-POLYU/UrbanNavDataset/tree/master/UrbanNav-HK-Tunnel-1)** [\[248\]](references.md#ref-248)<br>[Paper](<https://doi.org/10.33012/navi.602>) | Road tunnel, Hong Kong | A postprocessed trajectory for a 3.15 km drive. |
| **[SIAR](https://robotics.upo.es/datasets/echord/)** [\[249\]](references.md#ref-249)<br>[Paper](<https://doi.org/10.1002/rob.21976>) | Sewers, Barcelona | Manhole locations and network maps for checking positions at specific landmarks. |
| **[Seg2Tunnel](https://github.com/linwei0763/Seg2Tunnel)** [\[264\]](references.md#ref-264)<br>[Paper](<https://doi.org/10.1016/j.tust.2024.105735>) · [Request access](https://github.com/linwei0763/Seg2Tunnel) | Segmental tunnel linings | Class and instance labels for individual parts of the lining. |

**[Browse all seven dataset tables](datasets.md)** · [SLAM sequences](datasets.md#slam-and-rgb-d-mapping) · [Exploration platforms](datasets.md#active-exploration) · [Semantic labels](datasets.md#semantic-reconstruction)

### Evaluation metrics

| Question | Measures | What to check |
| --- | --- | --- |
| Does the model capture the surface? | Accuracy, completeness, F-score | State the distance tolerance and the scanned area used as the reference. |
| Does it reproduce a new view? | PSNR, SSIM, LPIPS | Use the same held-out views. Image agreement alone does not establish metric accuracy. |
| Where does the robot lose track? | Absolute trajectory error (ATE), relative pose error (RPE) | Compare motion over fixed intervals and inspect failures near long, repetitive sections. |
| Can the map keep up with the robot? | Tracking rate, update latency, peak memory | Separate tracking speed from the time required to update the map. |
| Was the inspection completed? | Coverage, distance traveled, task success | Specify which branches and surfaces count towards coverage. |

## Applications

<table>
<tr>
<td width="50%" valign="top"><strong>Tunnel inspection</strong><br><br><img src="figures/fig-12.png" alt="Tunnel inspection: (a) RGB image of the site and (b) corresponding colorized point cloud [286]." width="100%"><p align="center"><em>A column near the track appears in both the image and the colorized point cloud. The latter provides a way to measure clearance. <a href="https://doi.org/10.18494/sam.2019.2321">[286]</a></em></p></td>
<td width="50%" valign="top"><strong>Mines and caves</strong><br><br><img src="figures/fig-13.png" alt="Mine surveying with Rhino: (a) the underground survey platform and (b) the resulting LiDAR point cloud map [112]." width="100%"><p align="center"><em>The Rhino robot maps a mine roadway with LiDAR. Its plan view reveals the entrances to side passages. <a href="https://arxiv.org/abs/2305.06958">[112]</a></em></p></td>
</tr>
<tr>
<td width="50%" valign="top"><strong>Search and rescue</strong><br><br><img src="figures/fig-14.png" alt="CERBERUS legged robots in the DARPA Subterranean Challenge: (a) Tunnel Circuit and (b, c) Urban Circuit [210]." width="100%"><p align="center"><em>CERBERUS robots explored the Tunnel and Urban Circuits of the DARPA Subterranean Challenge. Their maps placed detections in a shared frame. <a href="https://arxiv.org/abs/2201.07067">[210]</a></em></p></td>
<td width="50%" valign="top"><strong>Industrial inspection</strong><br><br><img src="figures/fig-15.png" alt="Legged robot equipped for LiDAR SLAM and independent position tracking at an industrial test site [113]." width="100%"><p align="center"><em>At an industrial test site, a total station tracked the prism on the robot. This gave the team an independent check on the LiDAR trajectory. <a href="https://arxiv.org/abs/2001.10249">[113]</a></em></p></td>
</tr>
</table>

<details>
<summary><strong>Inspection, surveying and rescue</strong> · Selected studies by site and task</summary>

| Setting | Study | Use of the 3D model |
| --- | --- | --- |
| Ochang utility tunnel | [Lee et al.](<https://doi.org/10.3390/app13074343>) [\[287\]](references.md#ref-287) | Compare a 1,210 m laser survey with the as-built drawings and correct the model where they disagree. |
| Nanjing metro | [Li et al.](<https://doi.org/10.3390/s25020356>) [\[290\]](references.md#ref-290) | Measure convergence across individual lining rings and compare two mobile survey systems. |
| Mine roadways | [Janus and Ostrogórski](<https://doi.org/10.3390/en15072537>) [\[291\]](references.md#ref-291) | Check estimates of roadway cross-sectional area against six laser-scanned profiles. |
| Badaling underground station | [Li et al.](<https://doi.org/10.1155/2021/8896363>) [\[292\]](references.md#ref-292) | Compare excavated and design profiles to locate overbreak and underbreak. |
| Jenolan Caves | [Zlot and Bosse](<https://doi.org/10.4311/2012EX0287>) [\[293\]](references.md#ref-293) | Use elevation to distinguish passages that cross in plan view without connecting. |
| Amatrice earthquake | [TRADR](<https://doi.org/10.1109/SSRR.2016.7784314>) [\[296\]](references.md#ref-296) | Combine aerial images and indoor video frames to reconstruct two damaged churches. |
| Surfside collapse | [Bal et al.](<https://doi.org/10.1109/IROS55552.2023.10341454>) [\[297\]](references.md#ref-297) | Compare successive surface surveys during debris removal to identify possible voids. |
| Equipment inspection | [Tuomisto et al.](<https://doi.org/10.1016/j.autcon.2025.106571>) [\[300\]](references.md#ref-300) | Replan the view when a fire extinguisher is mounted on the opposite side of a column from its modeled position. |
| Plant piping | [Lee et al.](<https://doi.org/10.1093/jcde/qwaa072>) [\[302\]](references.md#ref-302) | Adjust pipe endpoints to meet fitting ports and preserve connections in the reconstructed network. |

</details>

### Autonomous exploration

At a junction, a robot can estimate how much unknown space each route might reveal. During the [DARPA Subterranean Challenge](https://doi.org/10.1146/annurev-control-062722-100728), [CERBERUS](https://doi.org/10.1126/scirobotics.abp9742) used a [3D occupancy map](https://arxiv.org/abs/2201.07067) to make this decision underground. Inspection poses a different question: which surface has already been observed, but from too few angles to reconstruct it well?

In an outdoor survey of a church, [Plan3D](https://arxiv.org/abs/1705.09314) [\[303\]](references.md#ref-303) used a coarse model to select additional viewpoints for a closer look at the dome.

## Research directions

A small shift between surveys can look like a deformation in the tunnel lining. One research question is how to keep successive maps in a common reference frame when stable control points are scarce.

Another is how to plan the next inspection. A world model could predict whether a change in viewpoint would reveal a hidden pipe joint. A vision-language model could link an inspection instruction to that joint in the map. The test is whether the robot returns with measurements of the requested component.

## References

**[Browse the 303 references by subject or number](references.md)**. The index follows the manuscript and includes articles, datasets, software and sensor documentation.

## Citation

When citing an individual method, dataset or illustration, use the original study linked in the [reference index](references.md). The title of the accompanying survey is *3D Reconstruction in Confined Spaces: A Survey of Methods, Datasets, and Applications*.

## Updates

**23 December 2026** · The [reference index](references.md) groups all 51 studies under **Confined-space studies**. The dataset index includes six field datasets and seven benchmark tables.

## Contact and contributions

For corrections or missing resources, [open an issue](https://github.com/DCSI2022/3D-Reconstruction-in-Confined-Spaces/issues) with the study title, a source link and the relevant method or field setting.

[Back to abstract](#abstract) · [Methods](#reconstruction-methods) · [Datasets](datasets.md) · [References](references.md)
