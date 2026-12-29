# Chenghao Xiang

**Embedded Systems & Hardware Validation**  
M.S. in Electrical and Computer Engineering at Rice University · Expected May 2027

I write C firmware for mobile robots. To debug a control loop, I trace sensor readings from the ADC to the PWM commands sent to the motor driver.

[Portfolio](https://portfolio.spaceflight-usa.com/) · [Résumé (PDF)](https://portfolio.spaceflight-usa.com/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/chenghao-xiang-6b5682377/)

## Selected projects

[MSPM0 (TI Cup)](#user-content-vehicle-control-with-mspm0g3507) · [STC32](#user-content-inductive-line-following-with-stc32) · [SmartCam](#user-content-smartcam-robot-perception-and-validation)&nbsp;·&nbsp;[TinyML&nbsp;(IJET&nbsp;2025)](#user-content-gesture-control-with-tinyml)

### [Vehicle control with MSPM0G3507](https://portfolio.spaceflight-usa.com/projects/mspm0/)

At the [2024 Zhejiang TI Cup](https://portfolio.spaceflight-usa.com/projects/mspm0/#project-competition-records), our team from Zhejiang Gongshang University won **second prize** in the undergraduate division for our autonomous car, ZJA460.

I debugged sensor interfaces in C and tuned the motor speed loop with encoder feedback and timer-driven PWM. The car tracked the line with an 11-channel grayscale array and measured motion with an ICM20608 IMU.

[Sensor firmware](https://portfolio.spaceflight-usa.com/projects/mspm0/#mspm0-firmware) · [Motor control](https://portfolio.spaceflight-usa.com/projects/mspm0/#mspm0-control-review) · [Team&nbsp;results](https://portfolio.spaceflight-usa.com/projects/mspm0/#mspm0-report-results)

<details>
<summary>How did the two cars compare on the track?</summary>

Both cars met the line-following requirement on task 4. Over three runs each, the two-wheel differential-drive car averaged **25.67 s** and the four-wheel mini with servo steering averaged **18.76 s**. We had only one day to tune the mini. Its steering stability and accuracy still needed work.

</details>

### [Inductive line following with STC32](https://portfolio.spaceflight-usa.com/projects/stc32/)

I worked on board interfaces and debugged the C firmware for sensor acquisition and motor control. Our five-board car used two STC32F12K54 controllers and 12 inductive sensors. At the 2024 Zhejiang regional competition, our team won [third prize in the undergraduate electromagnetic category](https://portfolio.spaceflight-usa.com/projects/stc32/#project-competition-records).

[Competition hardware](https://portfolio.spaceflight-usa.com/hardware/stc32-system/#system) · [12-channel analog&nbsp;front&nbsp;end](https://portfolio.spaceflight-usa.com/hardware/stc32-system/#board-afe)  
**Firmware archive** · [10-channel ADC example](https://github.com/emmismyname/-smart-car/blob/726193217a7cb822a231ef59a2f357f4c7bb6391/USER/src/adc_aquire.c#L62-L78) · [Motor&nbsp;PID&nbsp;and&nbsp;PWM](https://github.com/emmismyname/-smart-car/blob/726193217a7cb822a231ef59a2f357f4c7bb6391/USER/src/motor.c#L326-L421)

### [SmartCam robot perception and validation](https://portfolio.spaceflight-usa.com/projects/smartcam/)

For our Rice capstone, I combined YOLO detections with RealSense depth data to locate objects in 3D. I wrote a converter for ROS 2 recordings of Gazebo demonstrations and used the resulting LeRobot datasets to fine-tune SmolVLA.

I investigated gaps in the MentorPi M1’s camera stream. A 20-second read-only test captured **248 RGB frames** with a maximum gap of **91.05 ms**.

[My VLA module](https://github.com/Rice-MECE-Capstone-Projects/SmartCam/tree/Fall-2026/VLA) · [Sensor timing code](https://github.com/Rice-MECE-Capstone-Projects/SmartCam/blob/4459fd7339c0678c718eae5fa2d88f79b52721b3/VLA/SmartCam_M1_VLA_Deployment/scripts/diagnose_sensor_gaps.py#L9-L43) · [Test&nbsp;results](https://github.com/Rice-MECE-Capstone-Projects/SmartCam/blob/Fall-2026/VLA/docs/RESULTS.md)

<details>
<summary>SmolVLA navigation and hardware checks</summary>

- On unseen **Gazebo** layouts, SmolVLA completed 3 of 40 navigation trials. It timed out in 32 and required intervention in 5.
- In a **shadow test** on the M1, the model met its deadline on 221 of 227 requests. Motor commands stayed at zero.
- **Physical closed-loop navigation** remains unverified. Both supervised trials with a chair as the target ended before the software issued a motion command.

</details>

### [Gesture control with TinyML](https://portfolio.spaceflight-usa.com/projects/tinyml/)

I built a gesture controller for a MaixCam. I collected six-axis motion data with an MPU6050 and trained a classifier on 180-frame windows. The model ran on an ESP32 with TensorFlow Lite. When it recognized a cross, the ESP32 sent a photo command over UART.

[IJET 2025 paper](https://doi.org/10.7763/IJET.2025.V17.1324) · [Data flow](https://portfolio.spaceflight-usa.com/projects/tinyml/#architecture) · [Version&nbsp;notes](https://portfolio.spaceflight-usa.com/projects/tinyml/#tinyml-evaluation)

<details>
<summary>How did recognition vary by user?</summary>

In my [three-gesture study (p. 188)](https://www.ijetch.org/2025/IJET-V17N3-1324.pdf#page=6), the model recognized **100%** of the circles drawn by the person who provided the training data. For the two other testers, accuracy averaged **62.5%** on circles. Each tester reached **80%** on W gestures.

</details>
