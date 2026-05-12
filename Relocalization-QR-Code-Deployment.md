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

QR code deployment **must be before mapping operations**.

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
|         < 3         |             30              |              24               |
|          4          |             40              |              32               |
|          5          |             50              |              40               |
|          6          |             60              |              48               |
|          7          |             70              |              56               |
|         > 8         |             80              |              64               |

![qrcode size](https://github.com/Lanxin-MRDVS/V2Pro-Kit/blob/f262f916b56544ada800a52c4cc7764a7adc6905/img/qrcode_size.jpg)

**Note**: The attached QR code files include a white margin zone (should keep it). The actual code area (dark modules) equals 80% of the file dimensions. Scale accordingly when printing.

**Example**: If a forklift-mounted camera is 2 m above ground, and the tag is mounted at 4 m height, the relative height is 2 m, requiring a 30 cm tag (actual code area dimension is 24cm).
