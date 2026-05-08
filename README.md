# ESP32 Drone

**Author:** Cristian Robles  
**Course:** ECE 528 – Embedded Robotics, Spring 2026  
**Instructor:** Professor Aaron Nanas  
**Institution:** California State University, Northridge

---

## Project Overview

This project is the ECE 528 final deliverable and a foundational milestone for a larger Master's project that pairs a ground rover with an aerial drone for cooperative robotics tasks. While the full Master's scope includes both platforms operating together, the ECE 528 final focuses specifically on the drone half of the system.

The two primary objectives for this submission were to bring a small custom-built quadcopter to a flight-ready state and to establish a host-to-drone command infrastructure that can be reused later when the rover and drone need to coordinate. To accomplish this safely, a 3-DoF gimbal test stand was designed and 3D printed so the drone could be powered up, tuned, and have its IMU output verified without risking damage during early bring-up. The end result is a 31.2-gram quadcopter built around a Seeed Studio XIAO ESP32-S3, controlled wirelessly from a laptop over Wi-Fi using a Python host script, with live IMU data streamed back for verification.

---

## System Architecture

The system is split into three coordinated subsystems: electrical, mechanical, and software/firmware. A laptop acts as the ground control station, and the drone connects to the same Wi-Fi network to receive control commands and return telemetry.

### Electrical

- **MCU:** Seeed Studio XIAO ESP32-S3
- **IMU:** MPU-6050 (6-axis, I2C)
- **Propulsion:** 4× 8520 brushed coreless motors driven through MOSFETs
- **Battery:** 3.7 V, 150 mAh LiPo, 20 C discharge rating
- **Host:** Laptop (or SBC) connected over Wi-Fi

### Mechanical

- **Drone frame:** Custom-designed in SolidWorks, 3D printed, 31.2 g all-up weight
- **Test stand:** Custom 3-DoF gimbal, SolidWorks-designed and 3D printed, allowing free rotation in roll, pitch, and yaw for safe tethered testing

### Software / Firmware

- **Drone firmware:** ESP-Drone (Espressif's open-source quadcopter firmware), stock build
- **Host application:** Custom Python script communicating with the drone over UDP
- **Telemetry path:** IMU data is streamed from the drone back to the host for logging and verification

The data flow is: **PC → Wi-Fi → Drone → IMU log back to PC.**

---

## Interfaces and Peripherals Used

The XIAO ESP32-S3 handles all onboard interfacing. The peripherals used are:

- **I2C** – `SDA` and `SCL` lines connect the ESP32-S3 to the MPU-6050 IMU for attitude sensing.
- **PWM (LEDC)** – Four PWM channels drive the gate of each motor MOSFET, providing variable thrust on the four 8520 motors.
- **GPIO** – Used to drive status indicator LEDs for power and link state.
- **Wi-Fi (radio peripheral)** – The ESP32-S3's built-in Wi-Fi is used in Station (STA) mode, joining a local network so the host PC can reach the drone over UDP for both command upload and telemetry download.

---

## Verification and Testing

Verification was performed in stages, starting on the gimbal stand and only progressing to free flight once the drone behaved predictably while constrained.

**Attitude verification** was the first check. With the drone secured in the gimbal, the MPU-6050 was used to measure roll, pitch, and yaw. The stand allowed the drone to be tilted manually and motor step responses to be observed, confirming that the IMU readings tracked physical orientation correctly and that the firmware's attitude estimate was responsive and stable. The classic PID step-response shapes (underdamped, overdamped, critically damped) were used as the reference for evaluating tuning behavior.

**Motor verification** focused on confirming balanced thrust across all four motors and checking that the drone did not drift on the gimbal when given a level setpoint. Any imbalance shows up immediately as a sustained tilt while constrained, which made tuning straightforward.

**Communication verification** measured packet drops and link reliability between the host script and the drone over UDP. After moving from AP mode to STA mode (see Conclusion), the link became reliable enough to support continuous IMU streaming without significant drops.

Once the gimbal tests passed, free-flight testing was performed outdoors in an open grass area to confirm that the platform could lift off, hover briefly, and respond to commands without the constraints of the stand.

---

## Project Demonstration

Demonstrations of the system in action:

### Gimbal Stand Tests

**Roll axis response on the 3-DoF gimbal:**

![Roll Test](Images/Roll.gif)

**Yaw / spin response on the gimbal:**

![Spin Test](Images/Spin.gif)

### Outdoor Free Flight

**Park flight — successful liftoff and hover:**

![Park Flight](Images/ParkFlight.gif)

**Failed flight attempt (early bring-up):**

![Failed Flight](Images/Fail.gif)

### Master's Project Context

**Drone alongside the rover (full Master's project context):**

![Drone and Rover](Images/droneRover.gif)

**Test stand:**

![Stand](Images/Stand.png)

---

## Conclusion

The ECE 528 final successfully produced a functional ESP32-S3-based quadcopter together with the host-side command infrastructure that the larger Master's project will build on. The drone reached free flight, the IMU telemetry pipeline worked end-to-end, and the 3-DoF gimbal stand proved valuable for safe iterative testing.

Several issues had to be resolved along the way. The first revision of the test stand was unbalanced and heavier than ideal, which made early gimbal tests less representative of free-flight dynamics; this was addressed by redesigning the stand geometry. On the communication side, the original AP-mode Wi-Fi configuration produced unreliable links, and switching the ESP32-S3 to STA mode and joining a shared network significantly improved stability. Power delivery was also a recurring issue early on — intermittent battery disconnections were traced to the connector and battery selection, and switching to a properly rated 3.7 V 150 mAh 20 C pack with a secure connection eliminated the problem.

With the drone, gimbal, and command pipeline all working, the next step in the Master's project is integrating this platform with the rover so the two can operate as a coordinated robotic system.
