# IGV Navigation Team — Preliminary Design Review (PDR)

> **Review status:** Preliminary design draft for team review  
> **System baseline:** ROS 2 Humble  
> **Review purpose:** Establish and review the navigation team’s preliminary architecture, subsystem approaches, interfaces, requirements, and verification plan before detailed design.  
> **Scope:** Navigation-team architecture and the local navigation/DWB, GPS waypoint management, and state-estimation subsystems. This PDR records decisions reached in team discussion and identifies hardware-dependent values that remain TBD. It does not claim completed implementation or validated performance.

## 1\. Introduction

The navigation team is responsible for enabling the IGV to estimate its motion, maintain global position relative to the course GPS coordinates, and select and execute a safe route through the course. The system combines local obstacle and track-boundary information with continuous motion estimates, GPS corrections and ordered waypoint goals. The vehicle drivetrain is confirmed as a two-wheel differential-drive system: each independently driven wheel has a motor-integrated encoder. Wheel geometry, gearbox ratio, encoder scaling, and operating limits remain to be measured or confirmed.

The design direction is to combine depth-derived obstacle detections and RGB-derived white boundary-line detections into one unified obstacle point cloud for local navigation. Ramp recognition is a shared Vision and Navigation responsibility: depth-gradient analysis is the current candidate for recognizing the ramp surface, while boundary lines and separate objects on the ramp remain hazards to avoid. The vehicle will receive GPS course waypoints and traverse them in their supplied order, beginning with the first waypoint rather than selecting the nearest one. A provisional arrival tolerance can be tuned during runs; the vehicle is expected to preserve motion through intermediate waypoints while safe. The separate `igv_global_navigation` package will provide the active waypoint, and a waypoint-to-path component will use it with the GPS-corrected current pose to generate route guidance. DWB will follow that path using local state and the obstacle/boundary costmap directly for local avoidance. Obstacles are unsafe regions to navigate around, not targets to drive over. No prebuilt course map is assumed.

The navigation team is divided into three subteams:

1. Local navigation and DWB controller  
2. GPS and waypoint management  
3. State estimation and IMU

Vision provides camera data and perception outputs in coordination with local navigation. The simulation subsystem uses Gazebo to simulate the vehicle, course, and sensor/drivetrain behavior, with RViz used to visualize the robot state, TF, sensor observations, costmaps, planned path, and controller output.

### 1.1 Project objectives

- Develop the navigation stack for ROS 2 Humble.  
- Establish clear interfaces among perception, state estimation, global inputs, planning, control, and the vehicle drivetrain.  
- Demonstrate the navigation pipeline in simulation before relying on physical testing.  
- Preserve audit traceability while replacing or adapting legacy components.

### 1.2 Scope boundaries

This PDR covers the navigation team's system-level design and its three subteams. Detailed ZED driver implementation and camera fusion belong to vision, while vehicle mechanical design and low-level motor electronics belong to their respective teams. Their interfaces to navigation must still be defined and verified.

## 2\. Project layout

### 2.1 High-level system layout

```mermaid
flowchart TB
    Vision["Unified obstacle and boundary cloud"] --> Costmap["Local costmap"]
    Waypoints["Ordered GPS waypoints"] --> Goal["Active waypoint"]
    GPS["GPS receiver"] --> Global["Global position estimate"]
    IMU["External IMU"] --> Estimator["State estimation"]
    LeftEncoder["Left motor encoder"] --> WheelOdom["Differential-drive wheel odometry"]
    RightEncoder["Right motor encoder"] --> WheelOdom
    WheelOdom --> Estimator
    Estimator --> State["Local pose and velocity"]
    Goal --> Planner["Waypoint-to-path generation"]
    Global --> Planner
    Planner --> Path["Route path"]
    Path --> Controller["Local motion control"]
    State --> Controller
    Costmap --> Controller
    Controller --> Twist["Body speed and yaw-rate command"]
    Twist --> Conversion["Arduino inverse kinematics"]
    Conversion --> Motors["Left and right drive motors"]
    GPS --> Global
    Global --> Goal
```

&nbsp;

This is a functional layout, not a finalized ROS node graph. The planner/controller configuration, working frames, transform ownership and command interface remain to be confirmed. The two encoder feedback signals are separate inputs to wheel odometry; wheel odometry and IMU data contribute to the continuous local state estimate. GPS provides global correction. Waypoints are followed in the supplied order.

### 2.2 Preliminary software package layout

Package names below are proposed responsibilities rather than approved names. The agreed direction is to keep GPS waypoint management in its own package, separate from local navigation. The `igv_global_navigation` package will own the ordered course list, active-waypoint selection, coordinate conversion and goal handoff. GPS receiver drivers remain hardware dependencies; `navsat_transform_node` is provided by `robot_localization` and will be configured within the localization subsystem. Exact ROS interfaces remain to be defined.

| Responsibility | Likely package area | Main contents |
| :---- | :---- | :---- |
| Robot model and frames | `igv_description` or successor | Vehicle geometry, sensor mounts, URDF/Xacro, TF-related description |
| Sensor drivers/configuration | Driver packages and bringup | ZED, IMU, and GNSS driver configuration; may remain external dependencies |
| Perception integration | `igv_perception` or successor | Multi-camera processing that contributes depth obstacles and RGB boundary lines to one unified obstacle point cloud; ramp recognition is coordinated with Navigation |
| State estimation | `igv_localization` or successor | `robot_localization` local EKF fuses wheel odometry and external IMU; publishes local pose/velocity and owns `odom → base_link` |
| GPS/global localization | `igv_localization` or successor, with `navsat_transform_node` from `robot_localization` | Converts `NavSatFix` into Cartesian GPS odometry using filtered odometry and IMU heading; a global filter incorporates that input and owns `map → odom` |
| GPS waypoint management | Separate proposed `igv_global_navigation` package | Ordered GPS waypoint list, starts at the first waypoint, advances sequentially using a tuned arrival tolerance, converts the active waypoint to the agreed planner frame, and hands it to path generation; consumes global pose from localization |
| Shared TF and robot frames | `tf2_ros` plus `robot_state_publisher` in description/bringup | TF2 provides the shared transform transport and lookup tools; `robot_state_publisher` publishes fixed URDF-defined sensor transforms such as `base_link → imu_link` |
| Local navigation | Nav2 packages/configuration plus project integration | Costmap, planner integration, DWB configuration; consumes localization TF and state, does not own `map → odom` or `odom → base_link` |
| Vehicle command interface | `igv_control` or successor | `cmd_vel` interface and Arduino/Controls handoff for converting linear and angular velocity into wheel-speed commands; limits and watchdog |
| System launch/configuration | `igv_bringup` or successor | Simulation, sensor, navigation, and integrated launch entry points |
| Simulation | Existing model package or successor | IGV simulation model, world/course, simulated sensors and motion feedback |

### 2.3 Preliminary data flow

1. Vision launches the cameras and combines depth-derived obstacle points and RGB-derived white boundary-line points into one time-stamped obstacle `PointCloud2` in the agreed navigation frame. Vision and Navigation jointly define ramp recognition so the ramp surface is treated as traversable while boundary lines and distinct objects remain obstacles.  
2. Each driven wheel has a motor-integrated encoder. The left/right wheel measurements are converted into differential-drive odometry and combined with the external IMU for continuous local pose/velocity and odometry transforms.  
3. The GPS receiver and `navsat_transform_node` provide GPS-derived position in the global reference frame through the localization stack. The separate `igv_global_navigation` package stores the ordered GPS course waypoints, starts with the first waypoint, advances sequentially using a provisional arrival tolerance tuned during runs, converts the active waypoint to the agreed path frame, and passes it with the GPS-corrected current pose to path generation.  
4. A waypoint-to-path component generates route guidance toward the active waypoint; this path-generation step does not consume the local obstacle costmap.  
5. The local costmap represents obstacles and track boundaries as unsafe regions.  
6. DWB receives the path, local costmap, and local vehicle state directly, then produces `cmd_vel` for local path following and obstacle/boundary avoidance.  
7. A documented command interface sends bounded commands to the drivetrain and handles stale commands or faults.

**Transform ownership:** The local `robot_localization` filter is the planned single authority for `odom → base_link`; the GPS-corrected global filter is the planned single authority for `map → odom`. `robot_state_publisher` owns fixed URDF-defined sensor transforms. `tf2_ros` makes these transforms available for lookup across nodes; it does not estimate pose or choose transform values. During simulation, configure the Gazebo drivetrain/odometry plugin so it does not publish a competing `odom → base_link` transform when the EKF owns it. The exact filter arrangement and simulator mode must be confirmed in bringup.

## 3\. Preliminary bill of materials

This is a navigation-related BOM inventory, not a purchase list. It includes known project hardware and items that must be confirmed. Exact part numbers, quantities, mounting, and interfaces should be completed with the hardware and vision teams.

### 3.1 Hardware and platform inputs

| Item | Preliminary quantity/status | Navigation use | Details to confirm |
| :---- | ----: | :---- | :---- |
| IGV vehicle platform and drivetrain | 1 vehicle; 2WD differential drive confirmed | Receives wheel-speed commands and provides the physical platform | Wheel radius, wheel separation, gearbox ratio, speed/acceleration limits, low-level controller and safety stop |
| ZED 2i cameras | 3 planned | Depth obstacle observations and RGB track-boundary perception | Serial numbers, mount locations/angles, power/data connections, final coverage and calibration |
| Dedicated external IMU | Planned; exact model/configuration TBD | Angular rate and acceleration for continuous state estimation | Exact model, driver, mounting, output topics, rate, covariance and calibration; camera IMUs are not the primary localization input |
| GPS/GNSS receiver | One receiver will be installed; exact unit TBD | Global position correction and reference for GPS course waypoints | Receiver, antenna, correction service if any, accuracy, update rate and output format |
| Motor-integrated wheel encoders | One encoder integrated into each driven-wheel motor | Left/right wheel-motion feedback for differential-drive odometry, fused with the external IMU | Encoder counts per motor/wheel revolution, gearbox ratio, sign convention, timestamps and driver interface |
| Onboard compute | Required; specification TBD | Runs ROS 2, drivers, perception, state estimation and navigation | CPU/GPU, memory, OS, network interfaces, thermal/power budget |
| Network, mounts and power distribution | Required; details TBD | Connects and powers sensor/compute equipment | Camera bandwidth, cable routing, power budget and mounting rigidity |

### 3.2 Software and development dependencies

| Item | Status / role | Decision or confirmation needed |
| :---- | :---- | :---- |
| Ubuntu 22.04 and ROS 2 Humble | Project development baseline | Confirm target vehicle image and team-supported environments |
| Nav2 and DWB | Expected navigation framework/controller | Confirm Humble package versions, plugin/configuration strategy and integration needs |
| Waypoint-to-path component | Uses GPS-corrected current pose and the ordered active GPS waypoint to provide a route path to DWB | Select/implement the path-generation method and frame; local obstacle costmap is supplied to DWB directly |
| ZED ROS 2 wrapper and SDK | Needed for the three cameras | Confirm Humble-compatible version, licensing/install strategy and compute requirements |
| `robot_localization` | Selected ROS package for state estimation; includes EKF and `navsat_transform_node` | Planned local EKF: wheel odometry + external IMU → local state and `odom → base_link`. GPS conversion: `navsat_transform_node` → GPS-derived Cartesian odometry. Planned global filter: fuse GPS-derived input and local estimate → global state and `map → odom`; tune parameters and confirm sensor/frame configuration |
| `tf2_ros` and `robot_state_publisher` | ROS transform infrastructure and robot-frame publisher | Use TF2 for shared `/tf` lookup/broadcast interfaces. Publish fixed sensor frames from URDF via `robot_state_publisher`; avoid separate dynamic publishers for the EKF-owned transforms |
| Nav2 localization package | Not selected for current GPS-referenced architecture | `nav2_amcl` is intended for localization against a known map; the current `map` is a GPS coordinate frame, with no static course map planned |
| GPS, IMU and encoder drivers | Needed for state estimation and GPS integration | Confirm selected drivers, ROS messages, frame contracts and Humble compatibility |
| Gazebo and ROS integration | Selected for software-in-the-loop simulation | Confirm Gazebo distribution and supported sensor/drivetrain plugins; legacy Gazebo Classic example does not establish the project version |
| RViz | Visualization and debugging alongside Gazebo | Define shared displays for TF, sensor data, costmap, planner path and DWB output |

## 4\. Team focus and organization

### 4.1 Navigation-team focus

The navigation team owns the path from vehicle-state and goal inputs to a safe vehicle command. For the confirmed 2WD differential drive, navigation produces a body-frame motion command; the Arduino applies inverse differential-drive kinematics to calculate left/right wheel-speed setpoints. Controls defines the command interface and operating limits. Per-wheel motor encoders provide motion feedback to state estimation. Navigation coordinates closely with Vision on obstacle/boundary inputs and Controls on command semantics.

The team should establish shared contracts for:

- ROS topics, message types, units, coordinate frames, timestamps and expected rates.  
- Transform ownership and the connected frame tree.  
- Costmap marking and clearing semantics, including how observed free space is represented.  
- Planner goal/path interface and how often paths are refreshed.  
- Body-frame command units, differential-drive wheel-speed conversion, stale-command behavior, command arbitration and stop behavior.  
- Simulation launch and scenario interfaces used for integration reviews.

### 4.2 Team-level roles

| Role | Responsibility |
| :---- | :---- |
| Navigation team lead | Maintain system requirements, resolve cross-subteam interfaces, track decisions/risks, coordinate integration milestones and present team-level design status. |
| Local navigation lead | Coordinate planner, costmap, DWB, command interface and integration with vision/drivetrain. |
| GPS waypoint lead | Coordinate ordered waypoint storage, coordinate conversion, active-goal selection and planner handoff with localization and local navigation. |
| State-estimation/IMU lead | Coordinate IMU and motion-source integration, estimator outputs, local frame and odometry transform. |
| Integration owner(s) | Maintain launch/configuration and end-to-end simulation checks with the simulation and platform teams. |

Specific names and allocation are TBD.

## 5\. Team-lead design discussion

### 5.1 High-level system concept

The navigation system combines two estimates and two planning horizons:

- **Continuous local motion:** `robot_localization` fuses the dedicated external IMU and wheel-encoder odometry to estimate motion in `odom` relative to `base_link`.
- **Global position correction:** the GPS receiver supplies global position. `navsat_transform_node` converts it into the robot’s world coordinate frame using the filtered pose and earth-referenced IMU heading; a `robot_localization` filter uses the converted GPS position to correct the global estimate. The `map` frame is a coordinate reference for GPS and waypoints, not a stored map of the course.
- **Waypoint-guided route:** the separate `igv_global_navigation` package provides the first, then next ordered GPS waypoint. A waypoint-to-path component uses the active goal and GPS-corrected current pose to provide a path segment; waypoint transitions should preserve motion while safe.
- **Local motion and obstacle response:** DWB uses the path, local costmap and robot state directly to evaluate local commands and avoid obstacle/boundary regions. DWB is the current controller choice, subject to configuration and validation.
- **Differential-drive actuation and feedback:** the controller outputs body-frame forward speed and yaw rate. The Arduino applies inverse kinematics to calculate left/right wheel-speed commands; Controls defines the command interface and limits. Each motor-integrated encoder measures its wheel motion; wheel odometry and the external IMU feed the local state estimate used by navigation.

DWB is the local controller and does not choose the course-level route by itself. The waypoint-to-path method and frame remain to be selected and verified; the costmap is used by DWB for local avoidance rather than by the global path-generation step.

### 5.2 Preliminary design baseline and rationale

| Design area | Preliminary baseline for review | Rationale / maturity |
| :---- | :---- | :---- |
| ROS distribution | ROS 2 Humble | Project environment decision; package compatibility remains to be verified. |
| Simulation and visualization | Gazebo for simulation; RViz for visualization and inspection | Both tools have distinct roles in the planned simulation workflow. The Gazebo distribution and ROS integration remain open. |
| Drive model | Confirmed 2WD differential drive with one motor-integrated encoder per driven wheel | Establishes the local motion/feedback model; wheel geometry and encoder scaling remain TBD. |
| Local controller | Nav2 DWB is the intended local controller | Consistent with the project direction; vehicle-specific configuration and compatibility need verification. |
| Global path guidance | Waypoint-to-path component uses GPS-corrected pose and active ordered GPS waypoint to generate route guidance | Path-generation implementation/frame remain open; local obstacle costmap feeds DWB directly. |
| Local safety representation | One unified obstacle cloud contains depth-derived obstacles and RGB-derived white boundary lines | Supports live obstacle-aware path following; cloud rate, filtering and costmap marking/clearing remain open. |
| GPS waypoint management | `igv_global_navigation` is separate from local navigation | Owns the ordered waypoint list, active waypoint, coordinate conversion and planner handoff. |
| State estimation and GPS correction | Dedicated external IMU and wheel encoders feed `robot_localization`; GPS is integrated through `navsat_transform_node` | Continuous local motion estimate comes from IMU and encoder feedback. GPS corrects the global position estimate. Exact filter configuration and sensor models remain TBD. |
| Waypoint sequence | Start at the first supplied GPS waypoint and traverse in order, preserving motion at intermediate transitions while safe | `igv_global_navigation` advances sequentially; use a provisional arrival tolerance and tune it during runs. |
| Ramp and boundary handling | Vision and Navigation share ramp recognition; depth-gradient analysis is the current candidate | Ramp surface is treated as traversable; white boundaries and distinct objects on the ramp remain obstacles. |
| Normal autonomous movement | Avoid complete stops while a safe path is available | The course guarantees at least 5 ft of clear driving passage. Obstacles remain static during each run but may move between runs. The vehicle may vary speed or reverse briefly for braking and local maneuvers. |
| Major navigation fault | Software-controlled stop when the system loses safe navigation | Fault thresholds remain TBD. This response is separate from the hardware emergency stop. |

These are preliminary design positions for review, not final implementation approvals.

### 5.3 High-level requirements

The requirement identifiers below are held stable as N1–N8. They state system needs without prescribing a particular navigation controller, localization package, or node architecture. Implementation choices and sensor-specific details belong in the subsystem design and methodology. Detailed course constraints and success targets remain in Section 5.4.

| ID | High-level requirement | Verification evidence |
| :---- | :---- | :---- |
| N1 | The navigation stack shall target ROS 2 Humble and build in the documented development environment. | Reproducible build record |
| N2 | The system shall accept a planner-generated path and provide it to the DWB controller in an agreed frame. | Path/controller interface inspection and simulated path-following scenarios |
| N3 | The local navigation system shall account for depth-derived physical obstacles and RGB-derived track boundaries as unsafe regions. | Environment representation inspection and obstacle/boundary scenarios |
| N4 | The state-estimation subsystem shall provide time-stamped local pose and velocity in agreed frames using the selected motion sensors. | Topic/TF inspection and motion-validation scenarios |
| N5 | The localization stack shall provide a documented GPS-corrected global pose, while `igv_global_navigation` provides the ordered active waypoint to the planner. | Global-position and ordered-waypoint integration scenarios |
| N6 | The navigation system shall have one authoritative publisher for each TF transform used by the integrated stack. | TF-tree and launch-configuration review |
| N7 | The system shall detect or expose stale/invalid critical sensor or state data and apply an agreed degraded or stop response. | Fault-injection or simulation scenarios |
| N8 | Core navigation integration shall be exercised in Gazebo, with RViz used to inspect the robot state and navigation data. | Reproducible Gazebo scenario and RViz inspection |

The selected sensors, DWB, `robot_localization`, `navsat_transform_node`, and `igv_global_navigation` remain design choices or interface decisions; they are not embedded in these high-level requirement statements.

### 5.4 Course constraints and preliminary success targets

The AutoNav course is approximately 500 ft long, allows six minutes for course traversal, includes ramps up to 15%, and provides at least 5 ft of clear driving passage around obstacles. Obstacles may be repositioned between runs but are treated as static during an autonomous run. The following targets separate competition constraints from navigation-team goals:

| Measure | Preliminary target or constraint | Verification |
| :---- | :---- | :---- |
| Course completion | Traverse the ordered GPS waypoints, starting with the first, and complete the course within the six-minute run limit; pass-through tolerance is tuned during runs. | Timed course run and waypoint-index log |
| Speed | Average speed above 1 mph over the completed course; the vehicle must also average above 1 mph over the initial 44 ft check. Vehicle speed must remain at or below 5 mph under the hardware governor. Controls owns the hardware governor; Navigation respects the agreed command limit. | GNSS/odometry speed log and independent timing; governor inspection/test |
| Obstacle and boundary safety | Target zero obstacle contact and zero boundary crossings in successful runs. | Video review, event log and course inspection |
| Clear passage | The course guarantees at least 5 ft of clear driving passage between obstacles and between an obstacle and a boundary. Navigation should use that available corridor. | Costmap/path inspection and scenario test |
| Ramp | Traverse ramps up to 15% while remaining inside white boundary lines. | Ramp test with measured slope and boundary-crossing review |
| Ramp robustness | As a self-imposed test, place a separate obstacle on the ramp and verify ramp recognition does not suppress it. | Gazebo and physical robustness scenario |
| Route progress | Waypoints must be reached in order, with no sustained travel back along the already traversed course. Brief reverse motion is allowed for braking or local maneuvers. Intermediate waypoint transitions should preserve motion when safe. | Along-route progress analysis using waypoint sequence and pose logs; arrival tolerance and regression threshold TBD |
| Normal motion and fault response | Avoid complete stops during normal operation while a safe path is available. Initiate a controlled software stop after a major loss of safe navigation, independently of the hardware E-stop. | Speed log and fault-injection test; trigger thresholds TBD |

These are targets for design and verification, not measured results. Actual performance values should be added after simulation and vehicle testing.

### 5.5 System-level decisions and risks

| Topic | Current position | Open decision / risk |
| :---- | :---- | :---- |
| Navigation framework | Nav2 is expected; DWB is the intended local controller | Confirm Humble compatibility and planner/controller integration |
| Waypoint-to-path guidance | Generate a path segment from GPS-corrected current pose to the active ordered waypoint | Select/implement path-generation method and frame; the local obstacle costmap feeds DWB directly for avoidance |
| Local representation | One unified obstacle point cloud feeds the local costmap | Agree on point-cloud frame, rate, filtering, marking/clearing behavior and ramp-surface handling with Vision |
| Camera layout | Three ZED 2i cameras have been discussed; nominal combined coverage target is above the 180° minimum | Verify actual mounting, occlusion, overlap, depth range and useful coverage on the vehicle |
| State estimation | Dedicated external IMU and wheel encoders feed `robot_localization`; GPS position is converted with `navsat_transform_node` | Confirm exact sensor models, filter configuration, covariance and transform ownership |
| Global position and heading | GPS provides global position; IMU supplies earth-referenced heading to the GPS transform | Confirm the GPS receiver and IMU models, heading convention and low-speed behavior |
| Simulation | Gazebo is the selected simulation environment; RViz is used for visualization | Confirm Gazebo distribution and ROS integration; do not infer the project version from legacy Gazebo Classic files |
| Safe response | No normal full stop while a safe path remains; major loss of safe navigation triggers a software stop | Define fault thresholds and response timing with the controls team |

## 6\. Subsystem design: Local navigation and differential-drive control

### 6.1 Subsystem description

Local navigation receives one unified obstacle `PointCloud2` from Vision and uses the resulting local costmap and current state estimate to follow route guidance toward the active GPS waypoint. The waypoint-to-path component uses the GPS-corrected current pose and ordered active waypoint; the costmap is supplied directly to DWB for local obstacle and boundary avoidance, not to the global path-generation step. Nav2 DWB is the current local-controller direction. Obstacles and boundaries are unsafe regions to avoid while clearing the course; the vehicle is not expected to drive over obstacle targets. No prebuilt course map is assumed.

The vehicle is confirmed as a 2WD differential drive. DWB expresses desired motion as a robot-body command: forward motion and yaw rate. The Arduino applies inverse differential-drive kinematics to convert this command into separate wheel-speed setpoints. Controls defines the command interface and actuator limits. Wheel geometry, encoder scaling, signs, units, and timeout behavior remain to be confirmed before closed-loop testing.

Each drive motor has an integrated encoder. Encoder feedback is combined with the external IMU to estimate continuous local motion. GPS corrects the global position estimate. The diagram emphasizes how the coordinate frames and command interface relate; it is a functional view, not a statement that all frame ownership and configuration details are finalized.

```mermaid
flowchart LR
  subgraph Global["GLOBAL REFERENCE — map frame"]
    GPS["GPS + global localization"] --> GlobalPose["GPS-corrected global pose"]
    Points["Ordered GPS waypoints"] --> WaypointNode["igv_global_navigation"]
    WaypointNode --> Goal["Active goal in agreed planning frame"]
  end
  subgraph Nav["NAVIGATION — agreed planning frame"]
    Goal --> Planner["Waypoint-to-path component"]
    GlobalPose["GPS-corrected current pose"] --> Planner
    Planner --> Path["Planner-generated path"]
    Path --> DWB["DWB controller"]
    Costmap["Local costmap\nobstacles + boundaries"] --> DWB
    LocalState["Local pose + velocity"] --> DWB
    DWB --> Cmd["cmd_vel\nrobot-body forward + yaw command"]
  end
  subgraph Drive["VEHICLE — differential-drive body"]
    Cmd --> Controls["Arduino: inverse kinematics\nControls: interface + limits"]
    Controls --> WheelSetpoints["Left/right wheel-speed setpoints"]
    WheelSetpoints --> Motors["Drive motors"]
    Motors --> Encoders["Motor-integrated encoders"]
    Encoders --> WheelOdom["Wheel odometry"]
    IMU["External IMU"] --> Estimator["State estimation"]
    WheelOdom --> Estimator
    Estimator --> LocalState
    Estimator --> OdomTF["odom → base_link"]
  end
  GlobalPose -. "global correction" .-> MapTF["map → odom"]
  MapTF -. "TF frame relationship" .-> OdomTF
```

- **Global (`map`) frame:** GPS-corrected position and the reference for course waypoints. The selected waypoint is handed to the planner in the agreed planning frame.
- **Robot (`base_link`) frame:** `cmd_vel` describes the vehicle’s commanded forward and rotational motion. The Arduino converts that body motion into left and right wheel commands; Controls defines the interface and limits.
- **Feedback:** Encoders and the external IMU support the local motion estimate and `odom → base_link`; GPS contributes the global correction represented by `map → odom`.
- **To verify:** Exact waypoint-path and costmap frames, transform publishers, wheel geometry, encoder scaling, command units, and actuator limits.

Ramp recognition is shared between Vision and Navigation. The current candidate is a passive depth filter that estimates surface gradient and identifies a consistent ramp slope. It must classify the ramp surface as traversable without suppressing separate objects on the ramp. White boundary lines remain obstacle points. The exact message/interface for ramp status, if the planner or controller needs one, remains TBD.

### 6.2 Requirement coverage and design details

These subsystem details support the stable system-level requirements; they do not create or renumber high-level requirements.

| Parent requirement | Local-navigation design detail to address |
| :---- | :---- |
| N2 | Accept the generated route path and provide it to DWB in the agreed frame. As a design approach, DWB also receives the local costmap and state to produce `cmd_vel`; the Arduino converts this body command to wheel-speed setpoints. |
| N3 | Represent depth-derived physical obstacles and RGB-derived boundary lines as unsafe regions. Ramp handling must preserve boundaries and distinct obstacles while allowing the ramp surface to be traversed. |
| N4, N6 | Consume current pose/velocity and use the agreed frame tree with one transform owner per transform. |
| N7 | Define behavior for stale or invalid perception/state data, command timeout, and loss of a safe path; coordinate the controlled software stop with Controls. |
| N8 | Demonstrate local path following, obstacle/boundary handling, differential-drive command behavior, and fault cases in Gazebo; use RViz to inspect each interface. |

Costmap resolution, point-cloud rate, footprint, wheel geometry, wheel/track limits, controller tolerances, and fault thresholds remain TBD. Legacy costmap settings of 8 Hz update and 4 Hz publish are prototype references, not new targets. The legacy point-cloud publication rate was not specified.

### 6.3 Methodology

The methodology is organized around the parent requirements and the evidence needed to show that the local-navigation design addresses them.

| Parent requirement | Design activity | Output / verification evidence |
| :---- | :---- | :---- |
| N3 | Agree with Vision on obstacle/boundary cloud meaning, frame, timestamps, validity, filtering, clearing behavior, and ramp treatment. Verify that separate objects remain represented on a ramp. | Interface definition; representative cloud/costmap scenarios inspected in RViz |
| N2, N4 | Define the differential-drive model and measure wheel/encoder scaling; record command/feedback units and limits. Configure the controller for the vehicle motion envelope. | Parameter record; straight, turning, curvature, and limit scenarios in Gazebo |
| N2, N3 | Provide the waypoint-generated path, local costmap, and state directly to DWB; tune local avoidance for obstacle and boundary clearance while following the route. | Path/command logs and obstacle/boundary scenarios |
| N2, N7 | Define the body-command to wheel-setpoint contract with Controls, including signs, units, saturation, watchdog, arbitration, and controlled-stop behavior. | Approved interface; command timeout and limit tests |
| N7 | Specify detection and response for stale cloud/state data, no safe path, and command loss with Controls. | Fault matrix and fault-injection evidence |
| N8 | Exercise the integrated local-navigation loop in Gazebo and inspect perception, costmap, pose, path, command, and wheel response in RViz. | Reproducible scenarios and review records |

The numerical calibration values and acceptance thresholds remain TBD until the drivetrain and sensors are measured.

### 6.4 Trade-study summary

**Camera field-of-view trade (preliminary, shared with vision):** The team discussed three ZED 2i cameras with approximately 110° nominal horizontal field of view each, a minimum forward-relative coverage need of 180°, and a potential combined coverage target around 220–240°. The discussed multi-camera approach provides a wider nominal view than a single forward camera, but effective coverage has not been measured. Mounting angle, body occlusion, overlap, lens behavior and valid depth range must be measured. The camera arrangement is coordinated with vision and is not a local-navigation algorithm trade study.

| Candidate | Preliminary assessment | Status |
| :---- | :---- | :---- |
| One forward-facing camera | Simpler integration, but nominal field of view is below the stated 180° minimum if the 110° camera figure applies to the selected unit/configuration. | Not preferred against current coverage objective; verify actual camera specs and usable FOV. |
| Three cameras arranged for overlapping forward/side coverage | Potentially meets the discussed 220–240° nominal coverage objective and exceeds the 180° minimum. Adds calibration, synchronization, compute and integration work. | Current working direction; placement and effective coverage require measurement. |

**Waypoint path and controller approach:** GPS waypoints provide global route guidance in their supplied order. A waypoint-to-path component uses the GPS-corrected current pose and active waypoint to provide a path segment to DWB. The local costmap, representing obstacles and boundaries as unsafe regions, feeds DWB directly for local avoidance; it is not an input to the global path-generation step. The path-generation method/frame and DWB configuration remain to be selected or tuned and validated in Gazebo. No costmap-aware global obstacle planner is assumed in this working direction.

**Unified point-cloud interface:** Vision will provide one obstacle `PointCloud2` containing depth-derived physical obstacles and RGB-derived white boundary lines. The costmap will use the cloud as its obstacle observation source. Filtering and downsampling must preserve the smallest relevant obstacle and the boundary lines. The legacy blob detector’s compact summary is not the selected navigation interface because it does not provide the spatial obstacle representation needed by the costmap. Cloud rate, marking/clearing behavior and ramp filtering require verification with representative data.

### 6.5 Preliminary subsystem layout

```mermaid
flowchart TB
    Cloud["Unified obstacle and boundary cloud"] --> Costmap["Rolling local costmap"]
    Waypoint["Active route waypoint"] --> Planner["Waypoint-to-path component"]
    GlobalPose["GPS-corrected current pose"] --> Planner
    Planner --> Path["Route path"]
    Path --> Controller["DWB: selected local-controller approach"]
    Costmap --> Controller
    State["Estimated pose and velocity"] --> Controller
    Controller --> Twist["Body command: v and yaw rate"]
    Twist --> Convert["Arduino inverse kinematics\nleft/right wheel speeds"]
    Convert --> Motors["Left and right drive motors"]
    Motors --> Encoders["One motor-integrated encoder per wheel"]
    Encoders --> WheelOdom["Differential-drive wheel odometry"]
    WheelOdom --> Estimator["State estimation with external IMU"]
    Estimator --> State
```

&nbsp;

This is a functional layout. Before implementation, replace generic blocks with selected ROS packages/nodes and record topic/action names, message types, frames, QoS and failure behavior. The body command-to-wheel conversion is owned by Controls; encoder-derived wheel odometry feeds state estimation.

### 6.6 Legacy relevance

The legacy perception code contains reusable examples for ROS subscriptions, point-cloud decoding, TF transformation and visualization, but its detector outputs are not the final costmap contract. The legacy behavior manager is not the intended planner/controller design. The command manager may be useful as a bridge example, but command units and conversion must be explicitly resolved before reuse.

## 7\. Subsystem design: GPS and waypoint management

### 7.1 Subsystem description

The GPS receiver supplies global position. The dedicated external IMU supplies orientation/heading data for state estimation and `navsat_transform_node`; wheel encoders and the IMU provide the continuous local motion estimate. The planned local `robot_localization` EKF fuses wheel odometry and IMU data, publishes local pose/velocity, and is the sole publisher of `odom → base_link`. `navsat_transform_node` uses GPS fixes, filtered odometry, and IMU heading to produce GPS-derived Cartesian odometry; it is an input conversion node, not the owner of `map → odom`. A global `robot_localization` filter is the planned owner of `map → odom` and the GPS-corrected global pose. TF2 (`tf2_ros`) distributes and resolves these published relationships across nodes. The `map` frame is a coordinate reference, not a stored course map. The two-filter arrangement is the proposed design; exact topics, frames, sensor behavior, and filter parameters must be confirmed during implementation.

### 7.2 Requirement coverage and design details

| Parent requirement | GPS/waypoint design detail to address |
| :---- | :---- |
| N5 | Relate the vehicle’s global position to the GPS waypoint reference, convert each waypoint to the agreed navigation frame, and preserve the supplied sequence. The separate `igv_global_navigation` package is the current architecture choice. |
| N6 | Define ownership of global/local frame transforms and coordinate conversion so each transform has one publisher. |
| N7 | Define how invalid/degraded GPS fixes or heading inputs are reported and how the navigation system responds. |
| N8 | Exercise coordinate conversion, ordered goal handoff, GPS loss, and recovery in Gazebo; inspect pose, frames, and goals in RViz. |

Receiver accuracy, update rates, fix-quality thresholds, heading error, coordinate projection and reacquisition behavior remain TBD pending hardware specifications and course requirements.

### 7.3 Methodology

| Parent requirement | Design activity | Output / verification evidence |
| :---- | :---- | :---- |
| N5 | Confirm GPS and IMU interfaces, define the geographic datum and coordinate conventions, and specify the ordered waypoint data/interface and planner-frame conversion. | Documented coordinate/frame contract; known-coordinate tests |
| N5, N6 | Configure localization and ordered waypoint handoff; assign one owner to each transform and verify pass-through progression without skipping or routine intermediate stops while safe. | TF/launch review; waypoint-index log and handoff scenario |
| N7 | Define global-position/heading quality checks, loss reporting, degraded behavior, and recovery. | Fault-response definition; invalid-fix/loss/reacquisition tests |
| N8 | Integrate and inspect coordinate conversion, GPS correction, and sequential waypoint transitions in Gazebo/RViz. | Reproducible simulation scenario and RViz review |

The current implementation direction uses `robot_localization` EKF nodes for local and GPS-corrected state estimates, `navsat_transform_node` for GPS-to-Cartesian odometry conversion, and the separate `igv_global_navigation` package for ordered goals. Waypoint handling begins at the first supplied point and advances in order; a provisional arrival tolerance will be tuned during simulation and runs, with no routine stop at intermediate points while safe. These choices belong to the design approach; the high-level requirement remains independent of those specific tools.

### 7.4 Trade-study summary

The architecture decision is to use one GPS receiver for global position, a dedicated external IMU for orientation/heading, and wheel encoders for continuous motion feedback. `robot_localization` performs local and GPS-corrected estimation; `navsat_transform_node` converts GPS measurements to Cartesian odometry. The planned frame owners are the local EKF for `odom → base_link`, the global EKF for `map → odom`, and `robot_state_publisher` for fixed URDF sensor frames. `tf2_ros` is shared infrastructure for publishing and looking up this frame tree; it is not itself a localization estimator. Exact sensor models, topic/frame contracts, and filter configuration remain open. `igv_global_navigation` is a separate package from local navigation and uses the global pose and frame information published by localization. It stores or receives the ordered GPS-coordinate list, starts at the first supplied waypoint, selects one active waypoint at a time, converts it into the agreed path frame, and advances sequentially using a provisional tolerance tuned during runs. Intermediate transitions should preserve motion while safe; behavior when a waypoint cannot be reached remains to be defined.

### 7.5 Preliminary subsystem layout

```mermaid
flowchart TB
    Enc[Left and right wheel encoders] --> WheelOdom[Differential-drive wheel odometry]
    WheelOdom --> LocalEKF[robot_localization local EKF]
    IMU[External IMU] --> LocalEKF
    LocalEKF --> LocalState[Local pose and velocity]
    LocalEKF --> OdomTF[odom to base_link]
    GPS[GPS fix] --> Navsat[navsat_transform_node]
    IMU --> Navsat
    LocalState --> Navsat
    Navsat --> GPSOdom[GPS-derived Cartesian odometry]
    GPSOdom --> GlobalEKF[robot_localization global EKF]
    LocalState --> GlobalEKF
    GlobalEKF --> MapTF[map to odom and global pose]
    Points[Ordered GPS waypoint list] --> Waypoints[igv_global_navigation]
    MapTF --> Waypoints
    Waypoints --> Goal[Active waypoint in planner frame]
    TF2[tf2_ros shared transform lookup] -.-> OdomTF
    TF2 -.-> MapTF
```

&nbsp;

`robot_state_publisher` publishes fixed sensor transforms from the robot description. `tf2_ros` provides shared access to the frame tree. The two-filter arrangement shown is the proposed configuration; confirm it against the selected sensors and launch setup. `base_link` is fixed to the vehicle, `odom` provides the continuous local frame, and `map` provides the global GPS coordinate reference used for waypoint conversion.

## 8\. Subsystem design: State estimation and IMU

### 8.1 Subsystem description

State estimation provides the continuous local pose and velocity required by local navigation. The agreed inputs are a dedicated external IMU and wheel-encoder feedback. The local `robot_localization` EKF fuses these sources and owns `odom → base_link`; GPS position is converted by `navsat_transform_node` and consumed by the global `robot_localization` EKF, which is planned to own `map → odom`. `tf2_ros` provides transform transport/lookups across the estimator, waypoint, and Nav2 nodes, while `robot_state_publisher` publishes fixed robot-description transforms. The camera IMUs are not needed for this localization plan.

### 8.2 Requirement coverage and design details

| Parent requirement | State-estimation design detail to address |
| :---- | :---- |
| N4 | Publish time-stamped local pose and velocity with agreed frames and documented uncertainty. Use the two motor-integrated wheel encoders to estimate left/right wheel motion and combine wheel odometry with the external IMU. |
| N6 | Assign a single owner for `odom → base_link`; coordinate global transform ownership with GPS integration. |
| N7 | Expose stale, invalid, or inconsistent encoder/IMU data and define how estimator confidence/degraded state is communicated to navigation. |
| N8 | Validate stationary, straight, turning, and representative ramp/slope motion in simulation; inspect odometry and TF in RViz. |

Wheel radius, wheel separation, encoder counts per motor revolution, gearbox ratio, sensor rates, drift limits, covariance thresholds, and filter tuning remain TBD. The legacy costmap update rate does not establish an estimator or encoder-feedback rate.

### 8.3 Methodology

| Parent requirement | Design activity | Output / verification evidence |
| :---- | :---- | :---- |
| N4 | Confirm encoder and IMU message semantics, timestamps, signs, rates, and mounting. Measure effective wheel radius and wheel separation; account for motor/gearbox ratio and encoder counts. | Sensor/geometry record; encoder scaling verified by wheel rotation |
| N4 | Derive left/right wheel velocity and differential-drive linear/yaw-rate estimates, then configure the selected estimator to fuse encoder odometry with external-IMU data. | Odometry configuration and logged state estimates |
| N4, N6 | Define `base_link`, `odom`, and global-frame conventions; assign one publisher per transform and check that simulation and estimator do not publish the same transform. | TF tree and launch review |
| N7 | Define stale-data and inconsistency checks, estimator status reporting, and the interface to the agreed navigation degraded/stop response. | Fault-state definition and stale/lost-input tests |
| N8 | Validate stationary, straight, turning, reverse, and ramp/slope cases in Gazebo; compare pose, yaw, and wheel feedback in RViz and logs. | Scenario results; calibrated parameters and acceptance limits recorded when approved |

GPS integration provides global correction; it does not remove the need to calibrate the local wheel/IMU motion estimate.

### 8.4 Trade-study summary

The team selected `robot_localization` as the state-estimation framework. The preliminary input plan uses the external IMU and wheel encoders for continuous local motion estimation and GPS, converted through `navsat_transform_node`, to correct global position. The planned transform ownership is local EKF → `odom → base_link` and global EKF → `map → odom`; `robot_state_publisher` owns fixed URDF sensor transforms, and `tf2_ros` exposes the shared tree to consumers. The two-filter configuration is the planned arrangement, pending verification of sensor topics, frame settings, and simulator behavior. During Gazebo integration, disable any competing dynamic TF publisher for a transform assigned to an EKF. The legacy `odom_stub` is a placeholder, not an estimator alternative.

### 8.5 Preliminary subsystem layout

```mermaid
flowchart TB
    LeftEncoder[Left motor encoder] --> WheelOdom[Differential-drive wheel odometry]
    RightEncoder[Right motor encoder] --> WheelOdom
    Geometry[Wheel geometry and encoder scale] --> WheelOdom
    WheelOdom --> LocalFilter[robot_localization local EKF]
    IMU[External IMU] --> LocalFilter
    LocalFilter --> LocalState[Local pose and velocity]
    LocalFilter --> OdomTF[odom to base_link]
    GPS[GPS fix] --> Navsat[navsat_transform_node]
    LocalState --> Navsat
    IMU --> Navsat
    Navsat --> GPSOdom[GPS-derived Cartesian odometry]
    GPSOdom --> GlobalFilter[robot_localization global EKF]
    LocalState --> GlobalFilter
    GlobalFilter --> GlobalState[Global pose and map to odom]
    GlobalState --> Navigation[Waypoint manager and Nav2 consumers]
    LocalState --> Navigation
    TF2[tf2_ros shared TF lookup] -.-> OdomTF
    TF2 -.-> GlobalState
```

&nbsp;

The two-filter arrangement is the planned configuration, pending confirmation against the selected sensors and simulation setup. The local EKF is the single owner of `odom → base_link`; the global EKF is the single owner of `map → odom`. Configure simulator odometry so it does not publish a competing transform when the estimator owns it. `robot_state_publisher` supplies fixed sensor transforms, and TF2 is used by waypoint management and Nav2 to query the same tree.

## 9\. Integration, verification and review plan

### 9.1 Integration sequence

1. Confirm system interfaces, frames, package ownership and unresolved decisions.  
2. Establish the simulated IGV model, drivetrain command interface and motion feedback.  
3. Integrate state estimation and verify odometry/TF.  
4. Bring up one camera, then all three; verify extrinsics and perception interfaces with vision.  
5. Configure obstacle/boundary costmap inputs and RViz visualization while Gazebo simulates the vehicle and course.  
6. Select the planner and connect its path to DWB.  
7. Integrate GPS correction and the separate `igv_global_navigation` package, then verify ordered goal handoff.  
8. Exercise degraded cases: stale camera data, unavailable global position, IMU/motion-feedback loss, no safe path, and command timeout.  
9. Record results and update package disposition and architecture documents.

### 9.2 Verification evidence

For each requirement, record the test method and result. Distinguish:

- **Inspection:** code, configuration, topic, or TF review.  
- **Build:** package/workspace compiles successfully.  
- **Simulation:** behavior demonstrated in Gazebo and inspected in RViz.  
- **Hardware test:** behavior measured on the physical vehicle.

A successful build alone does not establish navigation behavior or safety. Numeric acceptance thresholds must be approved before performance claims are made.

### 9.3 Design review exit criteria

The navigation design is ready to proceed to detailed implementation when:

- The three subteams accept their responsibilities and interface owners.  
- Required sensors and hardware are identified or tracked as explicit procurement/selection items.  
- System and derived requirements have measurable acceptance criteria or named owners to supply them.  
- Planner, Gazebo distribution, frame ownership and command interface decisions are resolved or have scheduled decision dates.  
- Trade-study inputs, criteria, options and conclusions are captured with evidence.  
- Preliminary subsystem layouts are reviewed by all affected teams.  
- Legacy package disposition is agreed and migration is staged rather than performed as broad deletion.

## 10\. PDR review outcome and approval items

Reviewers should record one outcome for each item: **approved for detailed design**, **approved with actions**, or **return for revision**. This draft does not pre-approve the design.

| Review item | Evidence in this draft | Review outcome / action owner |
| :---- | :---- | :---- |
| Navigation architecture and subteam responsibilities | System layout, data flow, and team-focus sections | TBD |
| Requirements and verification approach | Stable N1–N8 high-level requirements with requirement-linked subsystem methods and verification evidence | TBD; numeric acceptance thresholds remain to be set |
| Interfaces and frame ownership | System and subsystem interfaces; TF ownership called out | TBD; confirm names, types, rates, QoS, units and authoritative transform publishers |
| Preliminary subsystem designs | Functional diagrams and methodology for all three subteams | TBD; replace functional blocks with selected nodes/packages at detailed design |
| Trade studies and design rationale | Current camera discussion and preliminary navigation/state/global options | TBD; complete evidence-based comparisons where decisions remain open |
| BOM and resource readiness | Navigation-related hardware/software inventory | TBD; confirm exact models, compute, power, bandwidth and availability |
| Risks and open decisions | System risks and decision register | TBD; assign owner and due date to each blocking decision |

### 10.1 Principal preliminary risks

| Risk | Potential effect | Proposed mitigation / evidence needed |
| :---- | :---- | :---- |
| GPS-coordinate goals are not transformed consistently into the planner frame | Incorrect goals or path generation | Define geodetic reference, local projection, frame conventions and test known waypoints. |
| External IMU heading is invalid or misaligned with the GPS frame | Incorrect global correction or waypoint approach | Confirm heading convention, mounting, calibration and degraded behavior. |
| Intermediate waypoint handoff causes a routine stop | Repeated stops could reduce course progress despite a safe path being available | Use pass-through goal handoff while safe and tune a provisional arrival tolerance during simulation and runs. |
| Camera nominal FOV overstates usable coverage | Blind regions or insufficient obstacle detection | Measure installed camera coverage and verify with RViz/physical targets. |
| Costmap marking lacks valid clearing/free-space observations | Stale obstacle costs or unsafe paths | Define marking and clearing behavior and test stale observations and sensor dropout. |
| Encoder or IMU data are stale or inconsistent | Drift or poor velocity/pose estimate | Monitor timestamps and covariance, and validate the fused estimate during motion tests. |
| Gazebo model or sensor behavior differs from the vehicle | Simulation results may not transfer to hardware | Record model assumptions and compare simulated/physical sensor and motion behavior. |
| Command semantics or watchdog are undefined | Unsafe or inconsistent drivetrain response | Approve units, limits, timeout, arbitration and stop behavior before closed-loop tests. |

## 11\. Decisions and information still needed

| Item | Needed from | Status |
| :---- | :---- | :---- |
| Differential-drive wheel radius/separation, gearbox ratio, encoder scaling, footprint, command input and speed/braking limits | Vehicle/mechanical/control teams | Drive type confirmed; parameters TBD |
| Exact BOM part numbers, quantity, power and compute specifications | Hardware and vision teams | TBD |
| ZED camera mounting measurements and verified coverage | Vision/mechanical teams | TBD |
| Exact external IMU model and encoder count/scaling specifications | State-estimation/platform teams | One integrated encoder per driven wheel confirmed; specifications TBD |
| GPS receiver model and driver | GPS waypoint subteam | TBD |
| `igv_global_navigation` package and GPS waypoint interface | GPS waypoint subteam | TBD |
| Selected planner and planner trade-study results | Local-navigation subteam | TBD |
| Gazebo distribution and ROS integration | Simulation team | TBD |
| Costmap marking, clearing and boundary representation | Vision and local-navigation subteams | TBD |
| Numeric acceptance thresholds for N1–N8 and subsystem verification | Navigation lead and subteam leads | TBD |
| Generated or approved subsystem layout diagrams | Each subteam | Preliminary diagrams included above; review pending |

&nbsp;

## 12\. References

1. [IGVC 2026 Competition Rules](Resource-IGV2026rules.pdf), including AutoNav course length, time limit, speed, ramp-gradient and minimum-clearance requirements.
2. [ROS 2 Humble and Nav2 documentation reference sheet](../docs/references.md), including Humble-specific DWB, waypoint-following, `robot_localization`, `navsat_transform_node`, costmap and message documentation.
