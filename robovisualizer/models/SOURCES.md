# Robot model credits and evidence

This distribution contains **modified geometry**. All packaged link buffers are in meters. The listed commits identify the source versions. Rotation conventions, visual grouping, presentation poses, color treatment, tessellation, smoothing, fasteners, interface bands and index markings in the viewer can differ from the original descriptions. The modifications are for interactive education. No manufacturer endorsement is implied.

## UFACTORY Lite 6

- [UFACTORY ROS 2 description](https://github.com/xArm-Developer/xarm_ros2/tree/34f6b7667a47d8b2b934411701e85e76b6dab239/xarm_description) from the humble branch. Copyright 2018 UFACTORY Inc. [BSD 3-Clause](lite6/LICENSE.txt).
- Converted the seven visual COLLADA files in meshes/lite6/visual to position and normal buffers using scripts/convert.py. Grouped joints separately for selection and added illustrative seam and cap geometry.
- Used config/kinematics/default/lite6_default_kinematics.yaml and urdf/lite6/lite6.urdf.xacro for the chain, angle bounds and 3.14 rad/s model speed limits. The xacro default inertia file is config/link_inertial/xarm6_type9_HT_BR2.yaml. Its link masses and centers describe the entire rigid link in the ROS model, even when a smaller visual region is selected.
- [Product specifications](https://www.ufactory.cc/products/ufactory-lite-6) cover reach, payload, mass and repeatability. Effort limits are different from continuous rated torque.

## Flexiv Rizon 4

- [Flexiv description 3.2.0](https://github.com/flexivrobotics/flexiv_description/tree/4345ffdffafdd09444564be620d6a577abf906f8). [Apache 2.0](flexiv/LICENSE.txt). Rizon4 visual OBJ groups were triangulated and packed. Accent rings are approximate. Frames and limits are from config/Rizon4, including the fixed flange transform.
- [Rizon manual, product label](https://flexiv.com/uploaded/en/resource/file/2023/09/12/75mpi8f18kq.pdf#page=18) distinguishes 780 mm reach from 955 mm maximum reach. The viewer reports the latter.

## FANUC CRX-5iA

- [FANUC description](https://github.com/FANUC-CORPORATION/fanuc_description/tree/fb40c9803a826ba68c7c8e28ba904a25efa7fcd2/fanuc_crx_description). Copyright 2025–2026 FANUC America Corporation and FANUC CORPORATION. [Apache 2.0](fanuc/LICENSE.txt).
- Converted the CRX-5iA visual COLLADA meshes into joint-local coordinates, split joint regions and added illustrative rings. Used crx5ia_urdf_macro.xacro for the frames and ROS angle and velocity limits. The displayed tool frame is the fixed flange, before the optional fanuc_flange convention conversion.
- [FANUC CRX technical data](https://crx.fanuc.eu/wp-content/uploads/2024/06/MBR-02361-EN.pdf#page=10) provides system mass, payload, reach and repeatability. Joint spans in product literature may differ from the URDF. The simulator follows the ROS description.

## Kinova Gen3, seven axes

- [Kinova ros2_kortex](https://github.com/Kinovarobotics/ros2_kortex/tree/b2aa46b29ae8fadd5b293c57e3500925c61eb8e8/kortex_description/arms/gen3/7dof). Copyright 2018 Kinova Inc. [BSD 3-Clause and repository notices](kinova/LICENSE.txt).
- Converted the seven-axis STL set with the no-vision bracelet and split joint regions. Used gen3_macro.xacro for transforms and joint definitions. The four continuous axes have a finite exploration window.
- [Gen3 technical sheet](https://www.kinovarobotics.com/uploads/Kinova_Onepager_Gen3_2026_EN.pdf#page=2) provides seven-axis mass, reach, sensing and full-range continuous payload. Mid-range payload is a separate rating.

## Rethink Robotics Sawyer

- [Sawyer description 5.3.0](https://github.com/RethinkRobotics/sawyer_robot/tree/d1ef3d0ca83d0a943839783efd9b162e6930f2b7/sawyer_description). [Apache 2.0](sawyer/LICENSE.txt).
- Converted the corresponding STL files from sawyer_mp3, sawyer_pv and sawyer_mp1. Arm transforms and limits follow sawyer_base.urdf.xacro with the non-Gazebo last axis. The model omits the floor pedestal and holds the head pan fixed. J1 through J7 map to right_j0 through right_j6.
- [Sawyer manufacturer datasheet, distributor copy](https://www.rg-group.com/store/Images/Upload/Sawyer_Datasheet_Nov%2715.pdf#page=2) supplies reach and payload.

## Dexmate Vega1P

- [Dexmate URDF collection](https://github.com/dexmate-ai/dexmate-urdf/tree/ffcc62500fea1e2e7600411b4ec9f3b420bb780a) identifies **vega_1p** as the full-body Pro variant. Copyright 2025 Dexmate Inc. [Apache 2.0 and attribution](dexmate/LICENSE.txt).
- [vega_1p_gripper.urdf](https://github.com/dexmate-ai/dexmate-urdf/blob/ffcc62500fea1e2e7600411b4ec9f3b420bb780a/robots/humanoid/vega_1p/vega_1p_gripper.urdf) defines the wrist FT and gripper variant, separate left and right axes, and transforms. The fixed tool readout is the wrist flange. It excludes the gripper tip offset.
- Decimated visual GLBs, combined the head, wheel assemblies, torso and grippers into rigid groups and added camera markers. Torso angles of 0.9, 1.8 and 0.9 radians are a display pose. The camera markers indicate location only. Wheel, torso, head and finger controls are outside the seven-axis per-arm solver. No commercial payload or range rating was inferred from geometry.

## I2RT YAM Bimanual Standard

- [I2RT Standard arm](https://doc.i2rt.com/products/yam-standard.html) supplies the six axis ranges and CAN control information. [Product specifications](https://i2rt.com/products/yam-6-dof-arm) list 750 mm maximum workspace range, 2 kg nominal payload and 5.02 kg including the gripper per arm. Joint velocity and rated torque are unknown. The generic URDF limit values of 1 were excluded.
- [I2RT station MJCF and URDF](https://github.com/i2rt-robotics/i2rt/tree/efd1e43186abfc5a9659d8d50823dbc900198447/i2rt/robot_models/station/yam_station_linear_4310_d405). Copyright I2RT Robotics. [MIT license](yam/LICENSE.txt). The selected pair uses YAM v1 follower arms with linear_4310 grippers. Cameras and station furniture are excluded.
- Converted the nine shared STL meshes to link-local coordinates, simplified dense meshes, separated joint regions and approximated surface finishes. The assembly is centered and rotated 90° about Z. The right mount remains at (0, −0.610, 0) m relative to the left. Fixed rotations use nominal quarter turns. The fingertip center follows the MJCF tool site, 146.773 mm along flange Z with small X and Y offsets. Each finger travels up to 46.95 mm in the station model. The Grip percentage controls this modeled travel independently for each arm.

## Paired layouts and internal parts

The FANUC and Flexiv bimanual configurations use two independent copies of the same specified arm. The common frame, 860 mm mounting separation and yaw angles are illustrative. These are not factory dual-arm assemblies. Ratings are per arm. Shared payload and collision clearance are unknown.

All joint sections, transmission examples and motion diagrams are original procedural teaching geometry. Their construction, tooth counts, efficiencies, colors, materials, movement and failures are examples. None establish the internals or performance of a listed robot.

## Runtime assets

Bundled fonts are Inter and IBM Plex Mono under the SIL Open Font License. React, React DOM, Scheduler, Zustand, Three.js and Lucide React retain their respective notices in [the license directory](../licenses/). Lighting uses Three.js RoomEnvironment. External web requests are unnecessary to load the viewer.
