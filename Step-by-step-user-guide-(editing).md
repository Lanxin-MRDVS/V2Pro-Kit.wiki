## 1. Install the software and prepare the SDK files.

![Download](https://pub-f1dc758884b94eaba9d8c5d3d7575b62.r2.dev/v2/01.jpg)
![Download](https://pub-f1dc758884b94eaba9d8c5d3d7575b62.r2.dev/v2/02.jpg)
[https://github.com/Lanxin-MRDVS/V2Pro-Kit/releases](https://github.com/Lanxin-MRDVS/V2Pro-Kit/releases)

[https://github.com/Lanxin-MRDVS/CameraSDK/releases](https://github.com/Lanxin-MRDVS/CameraSDK/releases)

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

Update with two file:
- **hontai_update_260318_V1.1.1.bin**
- **V2Pro-update-V1.1.000000_260120.bin**

---

## 5. Build in ROS

https://github.com/user-attachments/assets/662081ea-de8b-4210-b2b4-74dce7e43376

SSH into your ROS node, upload **ros2_v2_1.1.2.zip** to your working directory, and extract the SDK.
```bash
# 1. SSH into the ROS node
ssh user@ros-node-ip

# 2. Upload the SDK
scp ros2_v2_1.1.2.zip user@ros-node-ip:/home/user/ros2_ws/

# 3. Extract
unzip ros2_v2_1.1.2.zip
```

Set the V2 Pro IP Address in `lx_localization_params.yaml`
```bash
vim /home/user/ros2_ws/lx_camera_ros/config/lx_localization_params.yaml
# Replace /home/user/ros2_ws/ with your actual workspace path.
```
```bash
# Update the IP in lx_localization_params.yaml to match the V2 Pro.
ip: "192.168.100.201" # This is the V2 Pro IP address
port: "8001" # default port
```
Save `lx_localization_params.yaml` and setting ROS IP in V2 Pro web interface.

Open browser, access http://[V2Pro_ip]:9998/
![alt](https://pub-f1dc758884b94eaba9d8c5d3d7575b62.r2.dev/v2/07.jpg)

