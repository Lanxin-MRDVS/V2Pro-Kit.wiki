## 1. Connect MID-360 LiDAR / B2 Board / Computer via Ethernet by Switch

![connect](https://github.com/user-attachments/assets/157d9ae8-8dcf-4136-a92d-c94fe6ea91cc)

---

## 2. Mapping

### 2.1 Open Web Interface

Open a browser and navigate to: `http://<B2_Board_IP>:9998/`, default address `http://192.168.100.201:9998/`

### 2.2 Start Mapping

| ![Start Mapping](https://github.com/user-attachments/assets/bc976212-9e1d-4ee0-8948-166701214bb8)| ![Path](https://github.com/user-attachments/assets/9d91c713-4bae-4eb6-b9ce-a59291f9eaa5)|
| - | - |
| Click **Start Mapping** | Drive the AGV through the warehouse. |
| ![End Mapping](https://github.com/user-attachments/assets/90c3a8af-dc04-46c7-9c48-f5e183137529)| ![Processing](https://github.com/user-attachments/assets/153d6200-776b-4d07-a065-ea7cbd43da7b)|
| After complete, click **End Mapping** | Wait for the mapping status indicator to clear |
| ![Map Managerment](https://github.com/user-attachments/assets/8ce6e496-2888-4fed-9763-fbca544e3b48)| ![Restart](https://github.com/user-attachments/assets/b5427691-c74f-4a10-9c24-6150adb4af7d)|
| Click **Map Managerment** and select the map you need. | Restart PROG |

### 2.3 Relocate

Click Relocate. Use the mouse to roughly align the AGV's scan data with the map.

https://github.com/user-attachments/assets/01d4cfae-93c1-4ae1-81d1-fb4f2cd19049

### 2.4 Download Map and Point Cloud Data File

SSH to B2 Board, then navigate to the map data directory.

|                 Path               | Description        |
| ---------------------------------- | -------------------|
| `/home/fr1511b/hontai/map/<map_name>.pgm`         | 2D Map File |
| `/home/fr1511b/hontai/map/lidmap/<map_name>/map.pcd`  | Point Cloud Data File  |
