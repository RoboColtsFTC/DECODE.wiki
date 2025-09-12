# RoboColts FTC Vision System Guide: From AprilTags to Advanced Cameras

This document summarizes a detailed discussion on selecting and implementing a vision system for the FIRST Tech Challenge (FTC), focusing on the detection of a specific AprilTag.

## 1. The Target: AprilTag Specifications

The foundation of any vision task is understanding the target. Based on the user-provided file, the specifications are as follows [1]:

* **Tag Family:** 36h11

* **Printed Size:** 6.5 inches (16.50 cm) for the black square area.

* **Critical Note:** To achieve this size, the document must be printed at "ACTUAL SIZE" or 100% scale.

## 2. The Challenge: Calculating Detection Distance

A key engineering question is determining how far away a camera can reliably see the tag. This can be estimated using a standard formula from machine vision documentation [2]:

**`Max Distance = (Focal Length in pixels × Actual Tag Size) / (Number of Modules × Min. Pixels per Module)`**

For our specific 6.5-inch 36h11 tag, the key variables are:

* **Actual Tag Size:** 0.1651 meters [1]

* **Number of Modules:** 8 (for the 36h11 family) [2]

* **Min. Pixels per Module:** 5 (a conservative value for robust detection) [2]

The primary variable that changes between cameras is the **Focal Length**.

## 3. Understanding Focal Length: Millimeters vs. Pixels

It is crucial to understand that there are two units for focal length. While camera datasheets use millimeters (mm), the range calculation requires pixels (px).

* **Focal Length in Millimeters (mm):** This is a physical property of the lens, describing its magnification and angle of view.

* **Focal Length in Pixels (px):** This is a property of the lens and sensor combined, describing how the 3D world is projected onto the 2D image sensor in terms of pixels.

### Conversion Formula

To convert from millimeters to pixels, you need the physical size of a single pixel on the camera's sensor.

**`Focal Length (px) = Focal Length (mm) * (Sensor Resolution (px) / Sensor Width (mm))`**

### The Practical Challenge

Manufacturers of consumer webcams rarely publish the required physical sensor dimensions, making a direct conversion using this formula nearly impossible. For this reason, this guide uses **approximate focal lengths in pixels** for the webcams. These values are typically determined through camera calibration software or sourced from community-driven robotics documentation.

## 4. Option A: Webcams on the Control Hub

The most common approach is to use a UVC-compatible camera connected to the REV Control Hub. This category includes both standard consumer webcams and specialized machine vision cameras that stream video data for the Hub to process. A key advantage of specialized cameras like the Arducam is the **global shutter**, which captures the entire image at once to eliminate motion blur, a common problem with the *rolling shutter* used in consumer webcams.

### Camera Comparison and Calculated Performance [3, 4, 5, 6, 9]

| Specification | Logitech C270 | Logitech C920 | Logitech Brio / MX Brio | Razer Kiyo Pro | Arducam OV9281 | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **Key Feature** | Basic Webcam | HD Webcam | 4K Webcam | Pro Webcam | **Global Shutter** | 
| **Max Resolution/FPS** | 720p / 30fps | 1080p / 30fps | 4K / 30fps <br> 1080p / 60fps | 1080p / 60fps | **1280x800 / 120fps** | 
| **Field of View (FOV)** | ~60° | ~78° | Up to 90° | Up to 103° | **Variable (Lens)** | 
| **Low-Light Performance** | Basic | Good | Very Good | Excellent | **Excellent (Mono)** | 
| **Calculated Max Range*** | **~10.8 ft** (3.3 m) | **~18.3 ft** (5.57 m) | **~27.4 ft** (8.35 m) | **~19.0 ft** (5.79 m) | **~12.6 ft** (3.85 m) | 

***Conclusion:** While the Arducam has a shorter theoretical range with a wide lens, its **global shutter** and **120 FPS** make it a superior choice for tracking tags on a fast-moving robot, as it will produce a much clearer, blur-free image.*

### Maximum Range Calculations

Here is the math used to derive the values in the table above, based on approximate focal lengths for each camera at common resolutions.

* **Logitech C270 (Approx. Focal Length: 800px)**
  * `(800px * 0.1651m) / (8 * 5) = 132.08 / 40 = 3.3m or ~10.8 ft`
* **Logitech C920 (Approx. Focal Length: 1350px)**
  * `(1350px * 0.1651m) / (8 * 5) = 222.89 / 40 = 5.57m or ~18.3 ft`
* **Logitech Brio / MX Brio (Approx. Focal Length: 2025px @ 1080p)**
  * `(2025px * 0.1651m) / (8 * 5) = 334.35 / 40 = 8.35m or ~27.4 ft`
* **Razer Kiyo Pro (Approx. Focal Length: 1400px)**
  * `(1400px * 0.1651m) / (8 * 5) = 231.14 / 40 = 5.79m or ~19.0 ft`
* **Arducam OV9281 (Focal Length: ~933px with a common 2.8mm lens)**
  * `(933px * 0.1651m) / (8 * 5) = 154.04 / 40 = 3.85m or ~12.6 ft`

## 5. Option B: Offloading with a Vision Coprocessor

To reduce the processing load on the Control Hub and achieve higher performance, teams can use an FTC-legal vision coprocessor. These are "smart sensors," as general-purpose computers (like a Raspberry Pi) are illegal.

### Coprocessor Comparison [7, 8]

| Feature | DFRobot HuskyLens | Limelight for FTC (e.g., Limelight 3A) | 
| ----- | ----- | ----- | 
| **Primary Functionality** | Object Tracking, Color Detection, Line Following, AprilTag Detection | High-performance AprilTag Detection, Color Thresholding, Neural Networks | 
| **Sensor Resolution** | 320x240 | Up to 1280x960 (90fps @ 640x480) | 
| **Field of View (FOV)** | ~75° | ~60° Horizontal | 
| **Ease of Use** | **Extremely Easy**. Uses a "teach-and-learn" model with a built-in screen. | **Moderate**. Requires a web browser for configuration, but offers deep tuning options. | 
| **Performance** | Good (~30 FPS). Functional but not as fast or long-range as Limelight. | **Excellent** (90+ FPS). Superior AprilTag range, accuracy, and speed. | 
| **Lighting** | Relies on ambient light. | Has **bright, software-controllable LEDs**, a major competitive advantage. | 
| **Robot Integration** | Connects via I2C or UART. | Connects via USB, with dedicated FTC SDK libraries for easy communication. | 

## 6. Top Performance: The Limelight for FTC

For teams seeking the highest level of performance for autonomous navigation, the Limelight is the best-in-class allowable option.

* **Best Allowable Model:** **Limelight 3A**. Standard FRC Limelights are illegal.
* **Key Function:** It reads and processes AprilTag data onboard, providing the Control Hub with the tag's **ID** and its full **3D Pose** (precise position and orientation relative to the camera). This data is crucial for field localization [8].

## 7. What is the Best Solution?

There is no single "best" solution for every team. The optimal choice depends on a team's goals, budget, and technical experience.

* **Best for Overall Performance & Competitive Advantage: Limelight for FTC**
  If your strategy demands the fastest, most reliable, and longest-range AprilTag detection for a top-tier autonomous mode, the **Limelight 3A** is the clear winner due to its specialized hardware, onboard processing, and superior lighting [8].
* **Best for Motion Clarity: Arducam OV9281**
  If your primary problem is **motion blur** from a fast-moving robot, the Arducam is the best choice. Its global shutter and 120 FPS frame rate will provide exceptionally clear images of tags while the robot is in motion [9].
* **Best Budget-Friendly & Capable Solution: Logitech C920 Webcam**
  For teams on a tighter budget who still need reliable performance, the **Logitech C920** is the ideal choice. Its calculated range of over 18 feet is more than sufficient for most challenges [4].
* **Best for Beginners & Versatility: DFRobot HuskyLens**
  For teams new to vision or those who need a simple, multi-purpose tool, the **HuskyLens** is the best starting point. It's affordable and exceptionally easy to set up [7].

## 8. References, Citations, and Datasheet Links

The following links point to the official product pages and technical documents which serve as the primary sources for specifications and calculations.

1. **DECODE_Printable_AT_USLetter - V1.pdf**. User-provided document specifying AprilTag size and family.
2. [**Roboception GmbH, "TagDetect - rc_visard" Documentation**](https://doc.rc-visard.com/latest/en/tagdetect.html). Technical document providing the formula and parameters for calculating maximum detection distance.
3. [**Datasheet: Logitech C270 HD Webcam**](https://www.logitech.com/en-us/products/webcams/c270-hd-webcam.960-000694.html). Official product page with technical specifications.
4. [**Datasheet: Logitech C920 Pro HD Webcam**](https://www.logitech.com/en-us/products/webcams/c920-pro-hd-webcam.960-000764.html). Official product page with technical specifications.
5. [**Datasheet: Logitech MX Brio 4K Webcam**](https://www.logitech.com/en-us/products/webcams/mx-brio.960-001510.html). Official product page with technical specifications.
6. [**Datasheet: Razer Kiyo Pro Webcam**](https://www.razer.com/streaming-webcams/razer-kiyo-pro). Official product page with technical specifications.
7. [**Datasheet: DFRobot HuskyLens AI Vision Sensor**](https://www.dfrobot.com/product-1922.html). Official product page and wiki with technical specifications.
8. [**Datasheet: Limelight 3A for FTC**](https://limelightvision.io/products/limelight-3a). Official product page and link to the main documentation site.
9. [**Datasheet: Arducam OV9281 1MP Global Shutter Camera**](https://www.arducam.com/product/arducam-1mp-ov9281-global-shutter-m12-mount-monochrome-usb-camera-module/). Official product page with technical specifications.

**Disclaimer:** The legality of all components is subject to change each year. **Always consult the most recent version of the FTC Game Manual Part 1 for the definitive rules on legal robot parts before making any purchase or competing.**
            