# V2 Pro ROS2 Interface Documentation

Download [ros2.zip](https://github.com/Lanxin-MRDVS/V2Pro-Kit/releases/download/V2-Pro-V1.3.0/ros2.zip), supplied with V1.3.0. Extracted workspace: `ROS2_Laser_UDP_SDK`; ROS package: `lx_camera_ros`. Build and interface names below were checked against the supplied source on 2026-12-08; no hardware integration test was performed during this review.

---

## Table of Contents

1. [Environment Setup and Compilation](#environment-setup-and-compilation)
   - [Prerequisites](#prerequisites)
     - [1. Install Qt5](#1-install-qt5)
     - [2. Install libzip](#2-install-libzip)
     - [3. Build the ROS2 Package](#3-build-the-ros2-package)
     - [4. Network Configuration](#4-network-configuration)
     - [5. Communication Testing](#5-communication-testing)
2. [Execution](#execution)
3. [ROS2 Topic Interfaces](#ros2-topic-interfaces)
   - [Mapping Phase](#mapping-phase)
     - [Mapping Enable Interface](#mapping-enable-interface)
     - [Mapping Progress Interface](#mapping-progress-interface)
     - [Mapping State Interface](#mapping-state-interface)
   - [Localization Phase](#localization-phase)
     - [Localization Pose Interface](#localization-pose-interface)
     - [Localization Status Interface](#localization-status-interface)
     - [Map Switching Interface](#map-switching-interface)
     - [Relocalization Interface](#relocalization-interface)
     - [Map Download Interface](#map-download-interface)
   - [Other Interfaces](#other-interfaces)
     - [Storage Status Interface](#storage-status-interface)
     - [Module Error Interface](#module-error-interface)
     - [Parameter Setting Interface](#parameter-setting-interface)
     - [Odometry Upload Interface](#odometry-upload-interface)
4. [ROS2 Service Interfaces](#ros2-service-interfaces)
   - [Service Categories](#service-categories)
   - [Mapping Services](#mapping-services)
     - [Start Mapping](#start-mapping)
     - [Stop Mapping](#stop-mapping)
     - [Incremental Mapping](#incremental-mapping)
   - [Localization Services](#localization-services)
     - [Relocalization](#relocalization)
     - [Switch Map](#switch-map)
   - [Map Management Services](#map-management-services)
     - [Get Current Map Name](#get-current-map-name)
     - [Get Map List](#get-map-list)
     - [Delete Map](#delete-map)
     - [Download Map](#download-map)
     - [Download Heatmap](#download-heatmap)
5. [External Sensor Configuration Guide](#external-sensor-configuration-guide)
   - [Prerequisites: Time Synchronization](#prerequisites-time-synchronization)
   - [1. External LiDAR Configuration](#1-external-lidar-configuration)
     - [Setup Instructions](#setup-instructions)
     - [Verification](#verification)
   - [2. External Odometry Configuration](#2-external-odometry-configuration)
     - [Web Interface Setup](#web-interface-setup)
     - [Technical Requirements](#technical-requirements)

---

## Environment Setup and Compilation

### Prerequisites

#### 1. Install Qt5

Ensure Qt5 is installed on your computer. The compilation requires Qt5 Core and Network modules.

```bash
# For Debian / Ubuntu / Linux Mint (APT)
sudo apt install qtbase5-dev qtbase5-dev-tools libqt5network5
```

#### 2. Install libzip

Download the source code from the [official libzip website](https://libzip.org/download/), then compile according to the official tutorial.

#### 3. Build the ROS2 Package

Navigate to the `/ROS2_Laser_UDP_SDK` directory and run:

```bash
bash build.sh
source install/setup.bash
# Optional: build and run package tests
# bash build.sh --test
```

### 4. Network Configuration

To establish ROS communication between the host machine and the camera, configure the IP addresses on both endpoints:

**Host Machine Setup**

Configure the target device IP in the ROS parameter file:

```bash
cd ~/ROS2_Laser_UDP_SDK/src/lx_camera_ros/config/
vim lx_localization_params.yaml
```

Set the device connection parameters:

```yaml
ip: "192.168.100.xxx"    # Device IP address
port: "8001"             # Device ROS port
```

**Device Web Interface Setup**

Configure the host machine IP on the camera:

1. Access the web portal: `http://192.168.199.xxx:9998/#/vehicle/monitor`
2. Navigate to menu **Parameter Config** → **Device Config** → **Driver**
3. Enter the host machine network details:
   - **portCode**: `8987`
   - **portName**: `192.168.100.xxx` (Host PC IP address)

> **Important:** The `portName` field must contain your **host computer's IP address**, not the device IP.

**Verification:** Ensure both devices are on the same subnet and the configured ports are open in your firewall settings.

#### 5. Communication Testing

**Verify Camera-to-Host Connectivity**

1. Launch the ROS node:
   
   ```bash
   cd <ROS_SDK_PATH>
   cd ~/ROS2_Laser_UDP_SDK
source install/setup.bash
ros2 launch lx_camera_ros lx_bringup.launch.py config_file:="$PWD/src/lx_camera_ros/config/lx_localization_params.yaml"
   ```
2. Confirm successful connection by checking for periodic status messages:
   
   ```text
   [lx_localization_node-1] capacity_status: 0.906183
   [lx_localization_node-1] capacity_status: 0.906184
   [lx_localization_node-1] capacity_status: 0.906185
   ```
   
   > Continuous `capacity_status` logs indicate the camera is successfully streaming data to the host.

**Verify Host-to-Camera Connectivity**

Send a test command via service call:

```bash
source install/setup.bash
ros2 service call /LxCamera_GetCurMapname_srv lx_camera_ros/srv/LxGetmapname "{
    get_cur_mapname: true
}"
requester: making request: lx_camera_ros.srv.LxGetmapname_Request(get_cur_mapname=True)
```

**Expected Response:**

```text
response:
lx_camera_ros.srv.LxGetmapname_Response(mapname='map1')
```

A valid return value (e.g., `mapname='map1'`) confirms the host can successfully send commands to the camera.

---

## Execution

> The supplied source targets ROS 2 Humble. Configure the actual device IP, ports, local map paths, mode and extrinsics. The default receive ports are 8987 (business data) and 8988 (laser UDP). If you edit source configuration after building, pass its absolute path with `config_file` as below, or rebuild to refresh the installed copy.

Launch the system:

```bash
./start.sh
```

---

## ROS2 Topic Interfaces

> **Recommendation:** Prefer services over topics when both interfaces are available in ROS.

> **Prerequisites for Testing:** Power on the camera (wait 30 seconds for the internal program to start), then launch the ROS2 SDK node.

### Mapping Phase

| Interface            | Description                           |
| -------------------- | ------------------------------------- |
| **Mapping Enable**   | Start/stop mapping operations         |
| **Mapping Progress** | Receive mapping completion percentage |
| **Mapping State**    | Receive current mapping state         |

#### Mapping Enable Interface

**ROS Topic:** `LxCamera_Mapping`

**Message Type:** `std_msgs::msg::String`

**Format:** JSON:

- `status` (bool): `true` to start mapping, `false` to stop
- `map_name` (string): Map identifier

**Behavior:**

- After sending start command: Camera web interface displays "Mapping in Progress"
- After sending stop command: Web notification disappears and map appears in map library (requires sufficient vehicle movement)

**Example Command:**

```bash
# Navigate to workspace and source
cd ~/ROS2_Laser_UDP_SDK
source install/setup.bash

# Start mapping
ros2 topic pub -1 /LxCamera_Mapping std_msgs/msg/String "{data: '{\"status\": true, \"map_name\": \"fri\"}'}"

# Stop mapping
ros2 topic pub -1 /LxCamera_Mapping std_msgs/msg/String "{data: '{\"status\": false, \"map_name\": \"fri\"}'}"
```

---

#### Mapping Progress Interface

**Description:** Receives mapping completion percentage after mapping is initiated.

**ROS Topic:** `LxCamera_Mapping_Progress` (Range: 0-100)

**Message Type:** `std_msgs::msg::Int32`

**Example Command:**

```bash
ros2 topic echo /LxCamera_Mapping_Progress
```

---

#### Mapping State Interface

**Description:** Receives mapping state after mapping is initiated.

**ROS Topic:** `LxCamera_MappingState`

**Message Type:** `std_msgs::msg::Bool`

**Example Command:**

```bash
ros2 topic echo /LxCamera_MappingState
```

---

### Localization Phase

| Interface               | Description                                       |
| ----------------------- | ------------------------------------------------- |
| **Localization Pose**   | Receive real-time localization data (x, y, theta) |
| **Localization Status** | Receive localization state (true/false)           |
| **Map Switching**       | Switch between stored maps                        |
| **Relocalization**      | Set pose for relocalization                       |
| **Map Download**        | Download map files from camera                    |

#### Localization Pose Interface

**Description:** Continuously receives localization data (x, y, theta) from the camera.

**ROS Topic:** `LxCamera_LocationPoseResult`

**Data Format:**

- Position: x, y coordinates
- Orientation: Quaternion (converted from theta)
- TF Transform: TF transform via x, y coordinates and quaternion

**Example Command:**

```bash
ros2 topic echo /LxCamera_LocationPoseResult
```

---

#### Localization Status Interface

**Description:** Continuously receives localization status at **1 Hz** indicating whether the system is successfully localized.

**ROS Topic:** `LxCamera_LocationResult`

**Message Type:** `std_msgs::msg::Bool`

**Example Command:**

```bash
ros2 topic echo /LxCamera_LocationResult
```

---

#### Map Switching Interface

**ROS Topic:** `LxCamera_SwitchMap`

**Message Type:** `std_msgs::msg::String`

**Format:** JSON, map name (must exist in camera map library)

**Verification:** Refresh camera web interface to confirm map change.

**Example Command:**

```bash
# Navigate to workspace and source
cd ~/ROS2_Laser_UDP_SDK
source install/setup.bash

ros2 topic pub -1 /LxCamera_SwitchMap std_msgs/msg/String "{data: 'map_name'}"
```

---

#### Relocalization Interface

**ROS Topic:** `LxCamera_UploadReloc`

**Message Type:** `geometry_msgs::msg::PoseWithCovarianceStamped`

**Data:** Laser pose containing x, y, yaw

**Verification:** relocalization successful when position updated in camera WebUI.

**Example Command:**

```bash
ros2 topic pub -1 /LxCamera_UploadReloc geometry_msgs/msg/PoseWithCovarianceStamped '{
  "header": {
    "frame_id": ""
  },
  "pose": {
    "pose": {
      "position": {
        "x": 0.0,
        "y": 0.0,
        "z": 0.0
      },
      "orientation": {
        "x": 0.0,
        "y": 0.0,
        "z": -0.694658,
        "w": 0.71934
      }
    },
    "covariance": [
      0.0, 0.0, 0.0, 0.0, 0.0, 0.0,
      0.0, 0.0, 0.0, 0.0, 0.0, 0.0,
      0.0, 0.0, 0.0, 0.0, 0.0, 0.0,
      0.0, 0.0, 0.0, 0.0, 0.0, 0.0,
      0.0, 0.0, 0.0, 0.0, 0.0, 0.0,
      0.0, 0.0, 0.0, 0.0, 0.0, 0.0
    ]
  }
}'
```

> **Note:** Quaternion values must satisfy normalization constraints. Use the [Euler-Quaternion Converter](https://www.andre-gaschler.com/rotationconverter/) to convert yaw angles to valid quaternions.

---

#### Map Download Interface

**ROS Topic:** `LxCamera_DownloadMap`

**Message Type:** `std_msgs::msg::String`

**Format:** JSON with two fields:

- `save_path`: Absolute path on computer
- `map_name`: Existing map name in camera (ZIP format)

**Output:** Creates a ZIP archive containing:

- `*.pgm` map file
- `*.yaml` configuration file

**Example Command:**

```bash
# Navigate to workspace and source
cd ~/ROS2_Laser_UDP_SDK
source install/setup.bash

ros2 topic pub -1 /LxCamera_DownloadMap std_msgs/msg/String "{data: '/home/user/LANXIN\,map_name'}"
```

---

### Other Interfaces

| Interface             | Description                                     |
| --------------------- | ----------------------------------------------- |
| **Storage Status**    | Monitor camera storage usage                    |
| **Module Error**      | Receive fault module names                      |
| **Parameter Setting** | Configure camera and LiDAR extrinsic parameters |
| **Odometry Upload**   | Upload wheel odometry data                      |

#### Storage Status Interface

**Description:** Continuously receives storage usage percentage at **2 Hz**.

**ROS Topic:** `LxCamera_Capacity_Status`

**Message Type:** `std_msgs::msg::Float32`

**Example Command:**

```bash
ros2 topic echo /LxCamera_Capacity_Status
```

---

#### Module Error Interface

**Description:** Continuously receives error module names from the camera.

**ROS Topic:** `LxCamera_Module_Error`

**Message Type:** `std_msgs::msg::String`

**Example Command:**

```bash
ros2 topic echo /LxCamera_Module_Error
```

---

#### Parameter Setting Interface

**ROS Topic:** `LxCamera_SetParam`

**Message Type:** `std_msgs::msg::String`

**Format:** JSON with two arrays:

- `camera_pose`: [x, y, z, yaw, pitch, roll]
- `lidar_pose`: [x, y, yaw]

**Configuration File:** Upon successful modification, updates `/home/fr1511b/hontai/params/config_install_FL21500HAF.ini` sections `[Laser1]` and `[Camera1]`.

**Example Command:**

```bash
# Navigate to workspace and source
cd ~/ROS2_Laser_UDP_SDK
source install/setup.bash

ros2 topic pub -1 /LxCamera_SetParam std_msgs/msg/String "{data: '{\"camera_pose\": [11, 11, 10.2, 11.2, 12.2, 13.2], \"lidar_pose\": [2, 2, 2, 2, 2, 2]}'}"
```

---

#### Odometry Upload Interface

**ROS Topic:** `odom`

**Message Type:** `nav_msgs::msg::Odometry`

**Description:** Upload wheel odometry data to the camera.

---

## ROS2 Service Interfaces

> **Recommendation:** For mapping, map switching, map downloading, and relocalization operations, **service interfaces are strongly recommended** over topic interfaces.

**Usage:** Call via `ros2 service` command. Returns `true` for success, `false` for failure.

### Service Categories

| Category              | Services                                                                                            |
| --------------------- | --------------------------------------------------------------------------------------------------- |
| **Mapping**           | Start Mapping, Stop Mapping, Incremental Mapping                                                    |
| **Localization**      | Relocalization, Switch Map                                                                          |
| **Map Management**    | Get Current Map Name, Get Map List, Delete Map, Download Map, Download Heatmap                      |

---

### Mapping Services

#### Start Mapping

**Service:** `/LxCamera_Mapping_srv`

**Service Definition:**

```yaml
bool status      # true: start mapping, false: stop mapping
string mapname   # Map name (max 30 chars, must not start with number)
---
bool result      # Operation result: true = success, false = failure
```

**Example Command:**

```bash
ros2 service call /LxCamera_Mapping_srv lx_camera_ros/srv/LxMapping "{
  status: true,
  mapname: 'test_map'
}"
```

---

#### Stop Mapping

**Service Name:** `/LxCamera_ExitMapping_srv`

**Service Definition:**

```yaml
bool exit_mapping    # true to exit mapping mode
---
bool state          # Exit mapping state: true = success, false = failure
```

**Example Command:**

```bash
ros2 service call /LxCamera_ExitMapping_srv lx_camera_ros/srv/LxExitMapping "{
  exit_mapping: true
}"
```

---

#### Incremental Mapping

**Service Name:** `/LxCamera_IncMapping_srv`

**Description:** Performs incremental mapping on existing maps with automatic merging.

**Service Definition:**

```yaml
bool status       # true: start mapping, false: stop mapping
string mapname    # Map name (max 30 chars, must not start with number)
---
bool result       # Operation success status
```

**Example Command:**

```bash
ros2 service call /LxCamera_IncMapping_srv lx_camera_ros/srv/LxMapping "{
  status: true,
  mapname: 'test_map'
}"
```

---

### Localization Services

#### Relocalization

**Service Name:** `/LxCamera_UploadReloc_srv`

**Service Definition:**

```yaml
geometry_msgs/PoseWithCovarianceStamped pose
---
bool result        # Operation success status
```

**Example Command:**

```bash
ros2 service call /LxCamera_UploadReloc_srv lx_camera_ros/srv/LxUploadReloc "{
  pose: {
    header: {
      stamp: {
        sec: 0,
        nanosec: 0
      },
      frame_id: 'map'
    },
    pose: {
      pose: {
        position: {
          x: 4.5,
          y: -15.5,
          z: 0.0
        },
        orientation: {
          x: 0.0,
          y: 0.0,
          z: 0.694658,
          w: 0.71934
        }
      },
      covariance: [
        0.0, 0.0, 0.0, 0.0, 0.0, 0.0,
        0.0, 0.0, 0.0, 0.0, 0.0, 0.0,
        0.0, 0.0, 0.0, 0.0, 0.0, 0.0,
        0.0, 0.0, 0.0, 0.0, 0.0, 0.0,
        0.0, 0.0, 0.0, 0.0, 0.0, 0.0,
        0.0, 0.0, 0.0, 0.0, 0.0, 0.0
      ]
    }
  }
}"
```

---

#### Switch Map

**Service Name:** `/LxCamera_SwitchMap_srv`

**Service Definition:**

```yaml
string mapname    # Target map name (max 30 chars, must not start with number)
---
bool result       # Operation success status
```

**Example Command:**

```bash
ros2 service call /LxCamera_SwitchMap_srv lx_camera_ros/srv/LxSwitchMap "{
  mapname: 'target_map_name'
}"
```

---

### Map Management Services

#### Get Current Map Name

**Service Name:** `/LxCamera_GetCurMapname_srv`

**Service Definition:**

```yaml
bool get_cur_mapname    # Trigger flag (set true)
---
string map_name        # Current active map name
```

**Example Command:**

```bash
ros2 service call /LxCamera_GetCurMapname_srv lx_camera_ros/srv/LxGetmapname "{
  get_cur_mapname: true
}"
```

---

#### Get Map List

**Service Name:** `/LxCamera_GetMapList_srv`

**Service Definition:**

```yaml
bool get_map_list    # Trigger flag (set true)
---
string[] map_list   # Array of available map names
```

**Example Command:**

```bash
ros2 service call /LxCamera_GetMapList_srv lx_camera_ros/srv/LxGetmaplist "{
  get_map_list: true
}"
```

---

#### Delete Map

**Service Name:** `/LxCamera_EraseMap_srv`

**Service Definition:**

```yaml
string map_name    # Map name to delete (max 30 chars, must not start with number)
---
bool result       # Deletion success status
```

**Example Command:**

```bash
ros2 service call /LxCamera_EraseMap_srv lx_camera_ros/srv/LxEraseMap "{
  map_name: 'test_map_name'
}"
```

---

#### Download Map

**Service Name:** `/LxCamera_DownloadMap_srv`

**Service Definition:**

```yaml
string mapname     # Map name (max 30 chars, must not start with number)
string save_path   # Absolute save path (e.g., "/home/lx/map", no trailing "/")
---
bool result        # Operation success status
```

**Example Command:**

```bash
ros2 service call /LxCamera_DownloadMap_srv lx_camera_ros/srv/LxDownloadMap "{
  mapname: 'target_map_name',
  save_path: '/home/fr1511b/TEST_Path'
}"
```

---

#### Download Heatmap

**Service Name:** `/LxCamera_DownloadHeatMap_srv`

**Service Definition:**

```yaml
string mapname     # Map name (max 30 chars, must not start with number)
string save_path   # Absolute save path (no trailing "/")
---
bool result        # Operation success status
```

**Example Command:**

```bash
ros2 service call /LxCamera_DownloadHeatMap_srv lx_camera_ros/srv/LxDownloadMap "{
  map_name: 'test_map_name',
  save_path: '/home/fr1511b/TEST_Path'
}"
```

---

## External Sensor Configuration Guide

#### Prerequisites: Time Synchronization

Before using external sensors, ensure time synchronization between the camera and host machine:

- **Option A:** Start the ROS node before launching the camera
- **Option B:** Compile the official synchronization program and add it to system startup

---

### 1. External LiDAR Configuration

#### Setup Instructions

1. **Access the camera via SSH**
   
   - Username: `fr1511b`
   - Password: `admin1234`
2. **Edit the configuration file**
   
   ```bash
   vim /home/fr1511b/hontai/params/config_FL21500HAF.ini
   ```
3. **Configure external LiDAR input**
   
   - Locate the `[Laser1]` configuration section
   - Change the `protocol` parameter to `UDP` (default is `Rich` type)
4. **Reboot the camera** to apply changes

#### Verification

Run the ROS test script:

```bash
python3 /test/testLaser.py
```

**Success Indicator:** Laser point cloud reappears in the camera web interface

> **Note:** UDP mode utilizes external timestamps. Ensure the time synchronization prerequisites described above are met.

---

### 2. External Odometry Configuration

#### Web Interface Setup

Access the camera web interface and navigate to **Parameter Config → Device Config → Driver → 1**:

| Parameter | Value | Description |
|-----------|-------|-------------|
| `odomType` | `1` | ROS standard odometry |
| `odomType` | `6` | Laser odometry (default) |

#### Technical Requirements

- **Software Version:** Use the latest ROS SDK. Older versions may lack timestamp fields, causing runtime errors.
- **Publish Rate:** Maintain ROS topic frequency at **≥ 33 Hz**
- **Time Sync:** Only ROS odometry supports timestamp parsing. Ensure internal camera time synchronization is enabled.
