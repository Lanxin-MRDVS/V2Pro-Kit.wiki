## Table of Contents

- [1. Install the Software and Prepare the SDK Files](#1-install-the-software-and-prepare-the-sdk-files)
- [2. Connect Camera / ROS Node / Computer via Ethernet by Switch](#2-connect-camera--ros-node--computer-via-ethernet-by-switch)
- [3. Setting Computer Network](#3-setting-computer-network)
- [4. Firmware Update](#4-firmware-update)
- [5. Build in ROS](#5-build-in-ros)
  - [5.1 Upload and Extract the ROS SDK](#51-upload-and-extract-the-ros-sdk)
  - [5.2 Set IP (V2 Pro to ROS)](#52-set-ip-v2-pro-to-ros)
  - [5.3 Set IP (ROS to V2 Pro)](#53-set-ip-ros-to-v2-pro)
  - [5.4 Build](#54-build)
- [6. Verify Communication (Optional)](#6-verify-communication-optional)
  - [6.1 Open Two ROS Terminals](#61-open-two-ros-terminals)
  - [6.2 In Terminal 1, Run `./start.sh`](#62-in-terminal-1-run-startsh)
  - [6.3 In Terminal 2, Run the Service Call](#63-in-terminal-2-run-the-service-call)
- [7. PTP Time Synchronization Setup](#7-ptp-time-synchronization-setup)
  - [7.1 Establish SSH Connection](#71-establish-ssh-connection)
  - [7.2 Deploy `receivePTP` Binary](#72-deploy-receiveptp-binary)
  - [7.3 Configure Auto-Start on Boot](#73-configure-auto-start-on-boot)
- [8. Option: Configure External LiDAR Input (V2 Without Built-in LiDAR)](#8-option-configure-external-lidar-input-v2-without-built-in-lidar)
- [9. Mapping](#9-mapping)
  - [9.1 Configure Laser and Ceiling-forward Camera Extrinsics](#91-configure-laser-and-ceiling-forward-camera-extrinsics)
  - [9.2 Start Mapping](#92-start-mapping)
  - [9.3 Relocate](#93-relocate)

## 1. Install the software and prepare the SDK files.

| ![Download](https://pub-f1dc758884b94eaba9d8c5d3d7575b62.r2.dev/v2/01.jpg)                               | ![Download](https://pub-f1dc758884b94eaba9d8c5d3d7575b62.r2.dev/v2/02.jpg)                               |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| [https://github.com/Lanxin-MRDVS/V2Pro-Kit/releases](https://github.com/Lanxin-MRDVS/V2Pro-Kit/releases) | [https://github.com/Lanxin-MRDVS/CameraSDK/releases](https://github.com/Lanxin-MRDVS/CameraSDK/releases) |

Download the follow file, and install **MRDVS-2.4.60.260126-windows-installer.exe**

---

## 2. Connect Camera / ROS Node / Computer via Ethernet by Switch

![connect](https://pub-f1dc758884b94eaba9d8c5d3d7575b62.r2.dev/v2/03.jpg)

---

## 3. Setting Computer Network

Open **LxCameraViewer** and configure the computer, camera, and ROS to use the same subnet. For example:

- **IP:** 192.168.100.xx
- **Subnet Mask:** 255.255.0.0

https://github.com/user-attachments/assets/120384f1-5982-49e8-bc8f-3937fab06a45

---

## 4. Firmware Update

https://github.com/user-attachments/assets/b47ad0b5-d465-40f5-a181-880338bbc9e5

Update the two firmware files in sequence, one file at a time:

1. **V2Pro-update-V1.1.000000_260120.bin**
2. **hontai_update_260318_V1.1.1.bin**

The video demonstrates upgrading **V2Pro-update-V1.1.000000_260120.bin**. Follow the same procedure to upgrade each file individually.

---

## 5. Build in ROS

### 5.1 SSH into your ROS node, upload **ros2_v2_1.1.2.zip** to your working directory, and extract the SDK.

https://github.com/user-attachments/assets/662081ea-de8b-4210-b2b4-74dce7e43376

```bash
# 1. SSH into the ROS node
ssh user@ros-node-ip

# 2. Upload the SDK
scp ros2_v2_1.1.2.zip user@ros-node-ip:/home/user/ros2_ws/

# 3. Extract
unzip ros2_v2_1.1.2.zip
```

### 5.2 Set IP (V2 Pro to ROS)

Configuration file is `lx_localization_params.yaml`

```bash
vim /home/user/ros2_ws/lx_camera_ros/config/lx_localization_params.yaml
# Replace /home/user/ros2_ws/ with your actual workspace path.
```

```bash
# Update the IP in lx_localization_params.yaml to match the V2 Pro.
ip: "192.168.100.201" # This is the V2 Pro IP address
port: "8001" # default port
```

Save `lx_localization_params.yaml`.

### 5.3 Set IP (ROS to V2 Pro)

Open browser, access http://[V2Pro_ip]:9998/
![set_ip](https://pub-f1dc758884b94eaba9d8c5d3d7575b62.r2.dev/v2/07.jpg)

**Save and reboot V2 Pro. (Recommend: Power down and up)**

### 5.4 Build

https://github.com/user-attachments/assets/81e29434-1a19-42bc-aa8d-26e510071242

Navigate to the ROS SDK directory and run the build script:

```bash
cd ~/ros2_ws/lx_camera_ros  # Adjust path as needed
./build.sh
```

---

## 6. Verify communication. (Option)

### 6.1 Open two ROS terminals.

### 6.2 In Terminal 1, run `./start.sh`.

```bash
cd ~/ros2_ws/lx_camera_ros  # Adjust path as needed
./start.sh
```

https://github.com/user-attachments/assets/5883b92f-eb1f-4055-a906-bdb6feaeeedf

### 6.3 In Terminal 2, run the following command:

```bash
cd ~/ros2_ws/lx_camera_ros  # Adjust path as needed
source install/setup.bash

ros2 service call /LxCamera_GetCurMapname_srv lx_camera_ros/srv/LxGetmapname "{
  get_cur_mapname: true
}"
```

**Expected output:**

```bash
response:
lx_camera_ros.srv.LxGetmapname_Response(mapname='pf')
```

https://github.com/user-attachments/assets/eabd89c2-b683-4871-9fd3-d179678b6bd6

> A returned map name indicates successful communication.

---

## 7. PTP Time Synchronization Setup

https://github.com/user-attachments/assets/f05eb980-1868-4b34-a9aa-120d6347764e

### 7.1 Establish SSH Connection

Connect to the V2 Pro using the following default credentials:

| **Parameter**  | **Default Value** |
| -------------- | ----------------- |
| **IP Address** | `192.168.100.201` |
| **Username**   | `fr1511b`         |
| **Password**   | `admin1234`       |

### 7.2 Deploy `receivePTP` Binary

1. **Upload the file** from your local machine to the V2 Pro:

```bash
scp receivePTP fr1511b@192.168.100.201:/home/fr1511b/
```

2. **SSH into the V2 Pro** and grant execution permissions:

```bash
sudo chmod 777 /home/fr1511b/receivePTP
```

### 7.3 Configure Auto-Start on Boot

To ensure time synchronization starts automatically when the device powers on, modify the system boot script:

1. Edit the configuration file:

```bash
sudo vim /etc/rc.local
```

2. Insert the following line **before** the `sleep 20` command:

```bash
/home/fr1511b/receivePTP &
```

> **Note:** Ensure the `&` is included at the end of the command to run the process in the background, preventing it from blocking the rest of the boot sequence. 3. **Reboot** V2 Pro and wait 60s.

---

## 8. Option: Configure External LiDAR Input (For V2 Without Built-in LiDAR)

Edit the configuration file:

```bash
vim /home/fr1511b/hontai/params/config_FL21500HAF.ini
```

In the `[Laser1]` section, set `protocol` according to your hardware setup:

| Value  | Description                                |
| ------ | ------------------------------------------ |
| `Rich` | Built-in LiDAR (V2 Pro)                    |
| `UDP`  | External LiDAR (V2 without built-in LiDAR) |

Example — switching to external laser input:

```ini
[Laser1]
angle_step=0.1
effectiveAngle=270
for_localization=true
isMirror=false
location=1
max_angle=135
max_range=45
min_angle=-135
name=192.168.8.2
port=2233
protocol=UDP
```

Save the file and reboot:

```bash
sudo reboot
```

---

## 9. Mapping

### 9.1 Configure Laser and Ceiling-forward Camera Extrinsics

Open a browser and navigate to: `http://<V2Pro_IP>:9998/`

Go to **Parameter Config** → **Sensor Calibration Value**.

Configure the following:

- **Laser** → `Front Laser`
- **Camera** → `Ceiling-forward Camera`

![Sensor calibration interface](https://pub-f1dc758884b94eaba9d8c5d3d7575b62.r2.dev/v2/09.jpg)

For detailed parameter definitions, refer to the [Parameter Setting Interface](https://github.com/Lanxin-MRDVS/V2Pro-Kit/wiki/V2-Pro-ROS2-Interface#parameter-setting-interface).

### 9.2 Start Mapping

Click **Start Mapping**, then drive the AGV through the warehouse to complete the scan. After complete, click **End Mapping**

https://github.com/user-attachments/assets/2850237c-12d6-49d6-aab2-e6156388cafe

Click **Map Managerment** and select the map you need.

### 9.3 Relocate

Click Relocate. Use the mouse to roughly align the AGV's scan data with the map.

https://github.com/user-attachments/assets/01d4cfae-93c1-4ae1-81d1-fb4f2cd19049
