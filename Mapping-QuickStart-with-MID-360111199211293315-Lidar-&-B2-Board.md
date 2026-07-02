## 1. Install the software and prepare the SDK files.

| ![Download](https://pub-f1dc758884b94eaba9d8c5d3d7575b62.r2.dev/v2/01.jpg)                               | ![Download](https://pub-f1dc758884b94eaba9d8c5d3d7575b62.r2.dev/v2/02.jpg)                               |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| [https://github.com/Lanxin-MRDVS/V2Pro-Kit/releases](https://github.com/Lanxin-MRDVS/V2Pro-Kit/releases) | [https://github.com/Lanxin-MRDVS/CameraSDK/releases](https://github.com/Lanxin-MRDVS/CameraSDK/releases) |

Download the follow file, and install **MRDVS-2.4.60.260126-windows-installer.exe** or latest version

---

## 2. Connect MID-360 LiDAR / B2 Board / Computer via Ethernet by Switch

![connect](https://github.com/user-attachments/assets/157d9ae8-8dcf-4136-a92d-c94fe6ea91cc)

---

## 3. Setting Computer Network

Open **LxCameraViewer** and configure the control computer, 360 LiDAR, and B2 Board to use the same subnet. For example:

- **IP:** 192.168.100.xx
- **Subnet Mask:** 255.255.0.0

https://github.com/user-attachments/assets/120384f1-5982-49e8-bc8f-3937fab06a45

---

## 4. Firmware Update

https://github.com/user-attachments/assets/b47ad0b5-d465-40f5-a181-880338bbc9e5

Update the two firmware files in sequence, one file at a time:

1. **V2Pro-update-V1.1.000000_260120.bin** or latest version
2. **hontai_update_260318_V1.1.1.bin** or latest version

The video demonstrates upgrading **V2Pro-update-V1.1.000000_260120.bin**. Follow the same procedure to upgrade each file individually.

---

## 5. Configure MID-360 LiDAR Input

Edit the configuration file:

```bash
vim /home/fr1511b/hontai/params/config_FL21500HAF.ini
```

In the `[Laser1]` section, set `protocol` according to your hardware setup:

| Value  | Description                                |
| ------ | ------------------------------------------ |
| `UDP`  | External LiDAR (MID-360) |

Save the file and reboot

---

## 6. Mapping

### 6.1 Open Web Interface

Open a browser and navigate to: `http://<B2_Board_IP>:9998/`

### 6.2 Start Mapping

Click **Start Mapping**, then drive the AGV through the warehouse to complete the scan. After complete, click **End Mapping**

https://github.com/user-attachments/assets/2850237c-12d6-49d6-aab2-e6156388cafe

Click **Map Managerment** and select the map you need.

### 6.3 Relocate

Click Relocate. Use the mouse to roughly align the AGV's scan data with the map.

https://github.com/user-attachments/assets/01d4cfae-93c1-4ae1-81d1-fb4f2cd19049

### 6.4 Download Map and LiDAR Source File

SSH to B2 Board, then navigate to the map directory.

|                 Path               | Description        |
| ---------------------------------- | -------------------|
| `/home/fr1511b/hontai/map/<map_name>.pgm`         | After Mapping File |
| `/home/fr1511b/hontai/map/lidmap/<map_name>/map.pcd`  | LiDAR Source File  |
