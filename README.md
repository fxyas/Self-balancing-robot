# Self-Balancing Robot with PID Control & Teleoperation

A custom-built two-wheeled self-balancing robot built with ROS 2, Arduino/Microcontroller hardware integration, and teleoperation over Serial `cmd_vel`.

---

## 📽️ Project Demonstrations

### 1. Final Self-Balancing Demonstration
> Demonstrates dynamic equilibrium and disturbance rejection under closed-loop PID control.

<!-- Option A: Embedded MP4 / GIF -->

https://github.com/user-attachments/assets/432c1574-8d16-426b-85ed-5a25013e8017


<!-- Option B: Clickable YouTube Thumbnail (if hosted on YouTube) -->
<!-- [![Final Balancing](https://img.youtube.com/vi/YOUR_YOUTUBE_ID/0.jpg)](https://www.youtube.com/watch?v=YOUR_YOUTUBE_ID) -->

---

### 2. Manual Control via ROS `cmd_vel` (Joystick Module)
> Remote navigation using an Arduino Uno + Joystick module. The remote module publishes `/cmd_vel` velocity targets over a Serial link to adjust target tilt angles and yaw rates.


https://github.com/user-attachments/assets/0a253b03-266e-40b1-bb89-80b5f505dd7c

---

### 3. PID Parameter Tuning Process
> Step-by-step tuning process of $K_p$, $K_i$, and $K_d$ gains to stabilize the pitch angle and reduce steady-state oscillation.


https://github.com/user-attachments/assets/e3f569e1-ff8d-4ebb-9ee9-21bd8b9f14dc

---

## ⚙️ System Architecture & Workflow
