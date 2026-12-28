# 🤖 Self Balancing Robot

## 📖 Introduction
A self-balancing robot is a two-wheeled robot that uses sensor feedback to maintain balance, much like an inverted pendulum. This project focuses on building a compact robot that can demonstrate real-time balance using a gyroscope and motor control. It’s a hands-on way to learn about control systems, sensors, and robotics.

---

## 🛠️ Features
- **Self-balancing** on two wheels
- **Remote control** functionality
- **Battery-powered** with a compact design

---

## ⚙️ Components Used
- Custom **PCB board**
- MDF board (4mm thick)
- **Nema 17 motors** (x2)
- **Nema L brackets** (x2)
- **Plastic robotic wheels** (100mm x 20mm)
- Stainless steel **M5 5mm threaded rods** (15cm x2)
- **M5 screws** (x24)
- **IMAX B3 AC Pro Compact Balance Charger** for 2S-3S LiPo
- 30cm **LiPo battery strap belt**
- **XT60 male connector**
- **10mm spacers** (x4)
- **M3 screws** (x8)
- **M4 screws** (x4)
- Jumper wires
- **REES52 Bluetooth Transceiver Module** with TTL Outputs (HC05, Green)
- **MPU6050 Module** (3-axis gyroscope + 3-axis accelerometer)
- **A4988 Motor Driver** (x2)
- **Arduino Nano**
- **2-pin PCB mount screw terminal block connectors** (x2)

---

## 📄 PCB Gerber Files

You can find the Gerber files [in the pcb folder](./pcb/Gerber.zip).

These files can be directly uploaded to any PCB manufacturing service to create your own board.

---

## 📝 Procedure
1. Cut the **MDF board** into three rectangular pieces (68mm x 130mm each).
2. Drill necessary holes for assembly.
3. Assemble the components following the **circuit diagram**.

---

## 📸 Image
![Self Balancing Robot](images/self-balancing-robot.png)
![PCB](images/PCB.png)
![Circuit Diagram](images/circuitDiagram.png)
---

## 📱 Software and App Used
- **Firmware**: [BalancingWii MultiWii Firmware](https://github.com/mahowik/BalancingWii)
- **App**: EZ GUI Groundstation App

---

## 🔧 PID Control
The **PID (Proportional, Integral, Derivative)** controller allows the robot to stay balanced by calculating the error between the desired and actual angles. The controller adjusts the motor speed to minimize the error. Properly tuning the **Kp**, **Ki**, and **Kd** values is essential to achieving stable and smooth balancing.

---

## ⚙️ Working Principle
The robot behaves like an inverted pendulum. It uses data from the **IMU sensor** (gyroscope + accelerometer) to measure its tilt angle. A **PID controller** processes this data to adjust motor speed and direction, keeping the robot upright. The motors move forward or backward to maintain balance in real time.

---

## 🚧 Challenges and Precautions
- **PID Tuning**: Fine-tuning PID values is tricky as each robot is different. It's important not to simply copy values from others.
- **Capacitor**: A capacitor is placed across the **A4988 motor driver's** motor supply pins (VMOT and GND). It absorbs the voltage spike that occurs when the motor supply is connected, which could otherwise exceed the driver's 35 V limit and destroy it. Pololu recommends an electrolytic capacitor of at least 47 µF.
- **Communication Issues**: We experienced no signal issues in the EZ GUI Groundstation app due to the app’s internal problems, not hardware.
- **Baud Rate**: We changed the baud rate to **115200** for improved communication.
- **Diode**: A diode was added for **reverse current protection**.

---

## 🏁 Conclusion
This project has deepened my understanding of sensors, control systems, and programming in robotics. Building the **self-balancing robot** improved my knowledge of **PID control** and **real-time system responses**. Future upgrades could include **wireless control**, better stability, and additional features.

---

## 📚 Reference
Special thanks to **Mr Innovative** on YouTube for the inspiration.

---

## 🎥 Demonstration Video
Watch the self-balancing robot in action on my [YouTube video](https://youtube.com/shorts/ZbVEm4NNLLs?si=K-yiAe8HOCkklyLa).
