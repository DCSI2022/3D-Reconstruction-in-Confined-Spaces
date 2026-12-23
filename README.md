<h1 align="center">3D Reconstruction in Confined Spaces:<br>A Survey of Methods, Datasets, and Applications</h1>

## Abstract

Confined spaces are enclosed or partially enclosed environments with restricted access for people and equipment. Their interiors cannot be fully observed from outside, and global navigation satellite system (GNSS) signals are often unreliable. Poor lighting, dust, and occlusion degrade observations. Repetitive structures can lead to false matches and unstable pose estimates. For a robot, the challenge is to turn images, depth measurements, or laser scans into a map that supports localization, planning, inspection, and safe operation.

Drawing on 303 sources, we examine eight approaches to 3D reconstruction: offline geometric reconstruction, simultaneous localization and mapping, neural implicit fields, 3D Gaussian splatting (3DGS), feed-forward reconstruction, active viewpoint planning, semantic reconstruction, and 4D Gaussian splatting (4DGS). We compare their inputs, scene representations, optimization procedures, and outputs. We also examine the scale, sensor data, and ground truth of widely used datasets.

Applications in utility and transport tunnels, mines, caves, collapsed structures, and industrial service spaces show that current methods support surveying, inspection, and operational decisions. Yet accumulated drift and gaps in coverage can compromise map consistency, particularly where surfaces lack texture, objects obscure one another, or communication is intermittent. A detailed reconstruction may still leave a robot unable to judge where it can travel safely. Few benchmarks test long traverses, recovery from degraded sensing, or the effects of mapping errors on task outcomes. Tests of sustained autonomy should reproduce these conditions and include communication outages. Robots also need reliable ways to convert reconstructions into task maps that distinguish traversable areas from hazards.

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

Each section pairs widely cited methods with studies in confined spaces. The [application studies](#applications) show how the resulting maps are used in practice. Section 3 of the survey gives the full comparison. The [reference index](references.md) lists all 303 sources.

*A dash in the Code column means no public implementation was verified.*

### Offline 3D reconstruction

To measure pitting inside a sewer pipe, surveyors reconstruct the pipe wall from overlapping photographs after the inspection. In the scaled model, the intact surface around each pit provides a reference for measuring its depth.

<details>
<summary><strong>Workflow and studies</strong> · Camera poses, point clouds and meshes · 4 general methods, 6 studies in confined spaces</summary>

![Offline reconstruction from multiview imagery.](figures/fig-03.png)

<p align="center"><em>Offline reconstruction from multiview imagery.</em></p>

**General methods**

| Method or study | Focus | Publication | Code |
| --- | --- | --- | --- |
| **COLMAP** [\[26\]](references.md#ref-26) | Camera poses and sparse structure | [CVPR 2016](<https://openaccess.thecvf.com/content_cvpr_2016/html/Schonberger_Structure-From-Motion_Revisited_CVPR_2016_paper.html>) | [GitHub](https://github.com/colmap/colmap) |
| **LoFTR** [\[29\]](references.md#ref-29) | Matching image features without a keypoint detector | [CVPR 2021](<https://openaccess.thecvf.com/content/CVPR2021/html/Sun_LoFTR_Detector-Free_Local_Feature_Matching_With_Transformers_CVPR_2021_paper.html>) | [GitHub](https://github.com/zju3dv/LoFTR) |
| **MVSNet** [\[33\]](references.md#ref-33) | Depth from calibrated images | [ECCV 2018](<https://doi.org/10.48550/arXiv.1804.02505>) | [GitHub](https://github.com/YoYo000/MVSNet) |
| **CasMVSNet** [\[36\]](references.md#ref-36) | Cascaded cost volumes for high-resolution stereo | [CVPR 2020](<https://arxiv.org/abs/1912.06378>) | [GitHub](https://github.com/alibaba/cascade-stereo) |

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
<summary><strong>Workflow and studies</strong> · Robot trajectory and map · 7 general methods, 5 studies in confined spaces</summary>

![SLAM workflow and commonly used sensors [65–69].](figures/fig-04.png)

<p align="center"><em>SLAM workflow and commonly used sensors [<a href="references.md#ref-65">65</a>–<a href="references.md#ref-69">69</a>].</em></p>

**General methods**

| Method or study | Focus | Publication | Code |
| --- | --- | --- | --- |
| **KinectFusion** [\[91\]](references.md#ref-91) | Real-time dense surface mapping and tracking | [ISMAR 2011](<https://www.microsoft.com/en-us/research/publication/kinectfusion-real-time-dense-surface-mapping-tracking/>) | - |
| **LSD-SLAM** [\[73\]](references.md#ref-73) | Direct monocular tracking and mapping | [ECCV 2014](<https://doi.org/10.1007/978-3-319-10605-2_54>) | [GitHub](https://github.com/tum-vision/lsd_slam) |
| **ORB-SLAM2** [\[71\]](references.md#ref-71) | Monocular, stereo and RGB-D cameras | [IEEE T-RO 2017](<https://arxiv.org/abs/1610.06475>) | [GitHub](https://github.com/raulmur/ORB_SLAM2) |
| **ORB-SLAM3** [\[72\]](references.md#ref-72) | Visual and visual-inertial mapping | [IEEE T-RO 2021](<https://arxiv.org/abs/2007.11898>) | [GitHub](https://github.com/UZ-SLAMLab/ORB_SLAM3) |
| **VINS-Mono** [\[83\]](references.md#ref-83) | State estimation with a monocular camera and an IMU | [IEEE T-RO 2018](<https://arxiv.org/abs/1708.03852>) | [GitHub](https://github.com/HKUST-Aerial-Robotics/VINS-Mono) |
| **LIO-SAM** [\[86\]](references.md#ref-86) | LiDAR and inertial measurements | [IROS 2020](<https://arxiv.org/abs/2007.00258>) | [GitHub](https://github.com/TixiaoShan/LIO-SAM) |
| **FAST-LIO2** [\[88\]](references.md#ref-88) | Direct scan-to-map registration | [IEEE T-RO 2022](<https://arxiv.org/abs/2107.06829>) | [GitHub](https://github.com/hku-mars/FAST_LIO) |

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
<summary><strong>Workflow and studies</strong> · Radiance and surface geometry · 4 general methods, 2 studies in confined spaces</summary>

![Scene representation and rendering in NeRF [18,116].](figures/fig-05.png)

<p align="center"><em>Scene representation and rendering in NeRF [<a href="references.md#ref-18">18</a>,<a href="references.md#ref-116">116</a>].</em></p>

**General methods**

| Method or study | Focus | Publication | Code |
| --- | --- | --- | --- |
| **NeRF** [\[18\]](references.md#ref-18) | Continuous radiance fields | [ECCV 2020](<https://arxiv.org/abs/2003.08934>) | [GitHub](https://github.com/bmild/nerf) |
| **Mip-NeRF** [\[117\]](references.md#ref-117) | Antialiasing across image scales | [ICCV 2021](<https://arxiv.org/abs/2103.13415>) | [GitHub](https://github.com/google/mipnerf) |
| **NeuS** [\[121\]](references.md#ref-121) | Signed distance fields for surface recovery | [NeurIPS 2021](<https://doi.org/10.48550/arxiv.2106.10689>) | [GitHub](https://github.com/Totoro97/NeuS) |
| **Instant-NGP** [\[125\]](references.md#ref-125) | Multiresolution hash encoding | [ACM TOG 2022](<https://arxiv.org/abs/2201.05989>) | [GitHub](https://github.com/NVlabs/instant-ngp) |

**Studies in confined spaces**

| Method or study | Setting and task | Publication | Code |
| --- | --- | --- | --- |
| **SiLVR** [\[152\]](references.md#ref-152) | Using LiDAR depth and normals to constrain radiance fields at industrial and simulated disaster sites | [IEEE T-RO 2026](<https://arxiv.org/abs/2502.02657>) | [GitHub](https://github.com/ori-drs/silvr) |
| **Gu et al.** [\[153\]](references.md#ref-153) | Checking fitted cross sections of a rescue shaft against a measured diameter in a controlled experiment | [Sensors 2026](<https://doi.org/10.3390/s26123847>) | - |

</details>

### 3D Gaussian splatting

For leak mapping in a utility tunnel, the centerline and cross sections help constrain Gaussians to the lining. Fusing depth maps rendered from several viewpoints produces a surface mesh on which inspectors can mark leaks and measure their extent.

<details>
<summary><strong>Workflow and studies</strong> · Explicit Gaussian scene representation · 4 general methods, 4 studies in confined spaces</summary>

![Scene representation, optimization, and rendering in 3DGS.](figures/fig-06.png)

<p align="center"><em>Scene representation, optimization, and rendering in 3DGS.</em></p>

**General methods**

| Method or study | Focus | Publication | Code |
| --- | --- | --- | --- |
| **3DGS** [\[19\]](references.md#ref-19) | Real-time novel view synthesis | [SIGGRAPH 2023](<https://doi.org/10.48550/arXiv.2308.04079>) | [GitHub](https://github.com/graphdeco-inria/gaussian-splatting) |
| **Mip-Splatting** [\[155\]](references.md#ref-155) | Aliasing at different sampling scales | [CVPR 2024](<https://arxiv.org/abs/2311.16493>) | [GitHub](https://github.com/autonomousvision/mip-splatting) |
| **2DGS** [\[158\]](references.md#ref-158) | Surface reconstruction with planar Gaussian disks | [SIGGRAPH 2024](<https://arxiv.org/abs/2403.17888>) | [GitHub](https://github.com/hbb1/2d-gaussian-splatting) |
| **SuGaR** [\[159\]](references.md#ref-159) | Mesh extraction from surface-aligned Gaussians | [CVPR 2024](<https://openaccess.thecvf.com/content/CVPR2024/html/Guedon_SuGaR_Surface-Aligned_Gaussian_Splatting_for_Efficient_3D_Mesh_Reconstruction_and_CVPR_2024_paper.html>) | [GitHub](https://github.com/Anttwo/SuGaR) |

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
<summary><strong>Workflow and studies</strong> · Point maps, depth and camera estimates · 5 general methods, 1 study in confined spaces</summary>

![Feed-forward 3D reconstruction from multiple images.](figures/fig-07.png)

<p align="center"><em>Feed-forward 3D reconstruction from multiple images.</em></p>

**General methods**

| Method or study | Focus | Publication | Code |
| --- | --- | --- | --- |
| **DUSt3R** [\[20\]](references.md#ref-20) | Point maps from two views | [CVPR 2024](<https://arxiv.org/abs/2312.14132>) | [GitHub](https://github.com/naver/dust3r) |
| **MASt3R** [\[178\]](references.md#ref-178) | Image matching in 3D | [ECCV 2024](<https://arxiv.org/abs/2406.09756>) | [GitHub](https://github.com/naver/mast3r) |
| **VGGT** [\[181\]](references.md#ref-181) | Cameras, depth, point maps and tracks | [CVPR 2025](<https://openaccess.thecvf.com/content/CVPR2025/html/Wang_VGGT_Visual_Geometry_Grounded_Transformer_CVPR_2025_paper.html>) | [GitHub](https://github.com/facebookresearch/vggt) |
| **Depth Anything 3** [\[189\]](references.md#ref-189) | Geometrically consistent depth across views | [ICLR 2026](<https://doi.org/10.48550/arXiv.2511.10647>) | [GitHub](https://github.com/ByteDance-Seed/Depth-Anything-3) |
| **pixelSplat** [\[183\]](references.md#ref-183) | Gaussian predictions from image pairs | [CVPR 2024](<https://arxiv.org/abs/2312.12337>) | [GitHub](https://github.com/dcharatan/pixelsplat) |

**Studies in confined spaces**

| Method or study | Setting and task | Publication | Code |
| --- | --- | --- | --- |
| **Lu et al.** [\[190\]](references.md#ref-190) | Aggregating local point and voxel features to recover subway tunnel surfaces and textures from mobile LiDAR | [ISPRS JPRS 2025](<https://doi.org/10.1016/j.isprsjprs.2025.09.015>) | [GitHub](https://github.com/laitylyyy/ly) |

</details>

### Active reconstruction and viewpoint planning

Where should a robot scan next when it reaches a dead end in a mine? The next useful viewpoint may be back at a junction. A map of the surveyed passages lets the robot plan a return route and approach an unexplored branch.

<details>
<summary><strong>Workflow and studies</strong> · Where to observe next · 3 general methods, 3 studies in confined spaces</summary>

![Active reconstruction through next-best-view selection, path planning, and map updates.](figures/fig-08.png)

<p align="center"><em>Active reconstruction through next-best-view selection, path planning, and map updates.</em></p>

**General methods**

| Method or study | Focus | Publication | Code |
| --- | --- | --- | --- |
| **RH-NBV** [\[204\]](references.md#ref-204) | Receding-horizon viewpoint selection | [ICRA 2016](<https://doi.org/10.1109/ICRA.2016.7487281>) | [GitHub](https://github.com/ethz-asl/nbvplanner) |
| **FUEL** [\[206\]](references.md#ref-206) | Frontier-based exploration with aerial robots | [IEEE RA-L 2021](<https://arxiv.org/abs/2010.11561>) | [GitHub](https://github.com/HKUST-Aerial-Robotics/FUEL) |
| **ActiveNeRF** [\[195\]](references.md#ref-195) | Selecting views from radiance field uncertainty | [ECCV 2022](<https://arxiv.org/abs/2209.08546>) | [GitHub](https://github.com/LeapLabTHU/ActiveNeRF) |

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
<summary><strong>Workflow and studies</strong> · Labels, instances and language queries · 5 general methods, 3 studies in confined spaces</summary>

![Three ways to incorporate semantics into 3D reconstruction [22,212,213].](figures/fig-09.png)

<p align="center"><em>Three ways to incorporate semantics into 3D reconstruction [<a href="references.md#ref-22">22</a>,<a href="references.md#ref-212">212</a>,<a href="references.md#ref-213">213</a>].</em></p>

**General methods**

| Method or study | Focus | Publication | Code |
| --- | --- | --- | --- |
| **SemanticFusion** [\[22\]](references.md#ref-22) | Fusing pixel labels into a 3D map | [ICRA 2017](<https://arxiv.org/abs/1609.05130>) | [GitHub](https://github.com/dyson-robotics-lab/SemanticFusion) |
| **Kimera** [\[103\]](references.md#ref-103) | Metric and semantic reconstruction | [ICRA 2020](<https://arxiv.org/abs/1910.02490>) | [GitHub](https://github.com/MIT-SPARK/Kimera) |
| **LERF** [\[216\]](references.md#ref-216) | Locating objects by text query | [ICCV 2023](<https://openaccess.thecvf.com/content/ICCV2023/html/Kerr_LERF_Language_Embedded_Radiance_Fields_ICCV_2023_paper.html>) | [GitHub](https://github.com/kerrj/lerf) |
| **ConceptGraphs** [\[107\]](references.md#ref-107) | Open-vocabulary 3D scene graphs | [ICRA 2024](<https://arxiv.org/abs/2309.16650>) | [GitHub](https://github.com/concept-graphs/concept-graphs) |
| **LangSplat** [\[212\]](references.md#ref-212) | Language features for querying a Gaussian scene | [CVPR 2024](<https://openaccess.thecvf.com/content/CVPR2024/html/Qin_LangSplat_3D_Language_Gaussian_Splatting_CVPR_2024_paper.html>) | [GitHub](https://github.com/minghanqin/LangSplat) |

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
<summary><strong>Workflow and studies</strong> · Scene geometry over time · 3 general methods, 1 study in confined spaces</summary>

![Temporal representations and rendering for dynamic reconstruction with 4DGS.](figures/fig-10.png)

<p align="center"><em>Temporal representations and rendering for dynamic reconstruction with 4DGS.</em></p>

**General methods**

| Method or study | Focus | Publication | Code |
| --- | --- | --- | --- |
| **Dynamic 3D Gaussians** [\[226\]](references.md#ref-226) | Tracking persistent scene elements | [3DV 2024](<https://arxiv.org/abs/2308.09713>) | [GitHub](https://github.com/JonathonLuiten/Dynamic3DGaussians) |
| **4D Gaussian Splatting** [\[23\]](references.md#ref-23) | Time-dependent deformation | [CVPR 2024](<https://openaccess.thecvf.com/content/CVPR2024/html/Wu_4D_Gaussian_Splatting_for_Real-Time_Dynamic_Scene_Rendering_CVPR_2024_paper.html>) | [GitHub](https://github.com/hustvl/4DGaussians) |
| **Deformable 3D Gaussians** [\[227\]](references.md#ref-227) | Dynamic scenes from monocular video | [CVPR 2024](<https://openaccess.thecvf.com/content/CVPR2024/html/Yang_Deformable_3D_Gaussians_for_High-Fidelity_Monocular_Dynamic_Scene_Reconstruction_CVPR_2024_paper.html>) | [GitHub](https://github.com/ingra14m/Deformable-3D-Gaussians) |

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

<details>
<summary><strong>Outdoor comparison</strong> · Planning additional views with Plan3D</summary>

![Aerial reconstruction with Plan3D: (a) initial viewpoints, (b) coarse model, (c) additional viewpoints and flight path, and (d) final model [303].](figures/fig-16.jpg)

<p align="center"><em>Aerial reconstruction with Plan3D: (a) initial viewpoints, (b) coarse model, (c) additional viewpoints and flight path, and (d) final model [<a href="references.md#ref-303">303</a>].</em></p>

In this [outdoor church survey](https://arxiv.org/abs/1705.09314), a coarse reconstruction guided the choice of additional viewpoints. The enlarged views of the dome show the detail recovered on the second pass. The example illustrates the planning principle, not an underground deployment.

</details>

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
