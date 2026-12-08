This section specifies the deployment standards for the AprilTag system, using tag family **36H11**.

## 1. Printing Requirements

### 1.1 Source Files and Printing Requirements

Source files are provided in the archive `V2Pro_QRcode_tags.zip`.
Download link: [https://github.com/Lanxin-MRDVS/V2Pro-Kit/releases/download/Firmware/V2Pro_QRcode_tags.zip](https://github.com/Lanxin-MRDVS/V2Pro-Kit/releases/download/Firmware/V2Pro_QRcode_tags.zip)

Adhere to the following printing specifications:

- Print the QR code on non-reflective white paper (e.g., matte adhesive paper) using a laser printer with **scaling disabled**.
- For long-term durability, apply a matte protective film (avoid glossy finishes) over the code, to prevent reflection issues.

### 1.2 ID-to-Size Correspondence

The system automatically determines physical tag dimensions and calculates pose based on the tag ID. **IDs are strictly bound to specific dimensions.** Printing must conform exactly to the following requirements:

| ID Range | Physical Size (cm) |
| :------: | :----------------: |
| 000–099  |         30         |
| 100–199  |         40         |
| 200–299  |         50         |
| 300–399  |         60         |
| 400–499  |         70         |
| 500–587  |         80         |

**WARNING**: Use of non-standard tag sizes will cause localization algorithm errors and relocalization failures.

## 2. Deployment Methods

### Current operating conditions

Deployment rules below are retained from the existing deployment guide; recovery timing is updated from [White Paper V2.1 (2026-12-08)](https://github.com/Lanxin-MRDVS/V2Pro-Kit/blob/main/downloads/knowledge-community/v2pro-whitepaper-v2.1/White%20Paper_Infrastructure-Free%20RTLS%20for%20AGVs%2C%20AMRs%20%26%20Beyond%20by%20MRDVS_v2.1_20261208%281%29.pdf):

- Typical environments use natural features; QR assistance does not make a 30 m corridor or a completely featureless open center suitable for mapping/localization.
- Tags must be mapped, fixed, fully visible and printed at original size with the complete white border. Use a toner-based laser printer, not an inkjet printer.
- Install one tag per intersection. No two tags may appear in the camera view at the same time.
- Travel below 8 km/h within the detection area; the stated detection range is 10 m, subject to deployment conditions.
- A recognized mapped tag selects its associated map and restores localization without a manual restart. Verify position, heading, status and timestamps afterward.
- QR-code-assisted relocalization takes approximately 0.2 s after detection under suitable conditions. Power-on to first localization takes approximately 40 s; manual map-based recovery depends on operator proficiency.


Install tags before their locations are captured in the map. Use incremental mapping to update moved tags or add new tags.

### 2.1 Mounting Methods

Select one of the following configurations based on site conditions:

#### Method A: Horizontal on Ceiling (Recommended)

![alt](https://github.com/Lanxin-MRDVS/V2Pro-Kit/blob/84e18659c763c23469907c51efa18a513268c92c/img/method_a.jpg)

- **Position**: Horizontally affixed to ceiling
- **Requirements**:
  - Clear line of sight; no obstructions
  - Horizontal tilt permitted without angular limitation

#### Method B: Vertical on Walls/Columns (Alternative)

![alt](https://github.com/Lanxin-MRDVS/V2Pro-Kit/blob/84e18659c763c23469907c51efa18a513268c92c/img/method_b.jpg)

For environments with excessive ceiling height or where ceiling mounting is impractical.

- **Position**: Vertically affixed to walls, columns, or doors along traffic routes
- **Requirements**:
  - Clear line of sight; no obstructions
  - A slight tilt is acceptable.

### 2.2 Size-to-Height Reference

Mounting height and QRcode size must satisfy the following constraints:

**Relative Height**: The vertical distance from the camera to the QRcode plane.

| Relative Height (m) | Tag Size Include Margin(cm) | Tag Size Pure Black Block(cm) |
| :-----------------: | :-------------------------: | :---------------------------: |
|         < 3         |             37.5            |              30               |
|          4          |             50              |              40               |
|          5          |             62.5            |              50               |
|          6          |             75              |              60               |
|          7          |             87.5            |              70               |
|         > 8         |             100             |              80               |

![qrcode size](https://github.com/user-attachments/assets/5ccd16d7-45b7-4672-90e0-7f0b3c0cefb0)

**Note**: The attached QR code files include a white margin zone (should keep it).

**Example**: If a forklift-mounted camera is 2 m above ground, and the tag is mounted at 4 m height, the relative height is 2 m, requiring a 30 cm tag (actual code area dimension is 30cm, add white margin dimension is 37.5cm).
