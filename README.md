# Induction-Motor-Fault-Detection-and-Protection
Arduino-based single-phase induction motor fault detection and protection system.
# ⚡ Single Phase Induction Motor Fault Detection and Protection System

![Project](https://img.shields.io/badge/Project-Embedded%20Systems-blue)
![Platform](https://img.shields.io/badge/Platform-Arduino%20UNO-green)
![Language](https://img.shields.io/badge/Language-C%2B%2B-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

#Project Overview

This project presents an Arduino UNO-based Single Phase Induction Motor Fault Detection and Protection System designed to monitor abnormal operating conditions and provide automatic protection.

The system continuously monitors voltage, current, water level, flame, and vibration using multiple sensors. When any abnormal condition is detected, the Arduino automatically turns OFF the relay to disconnect the connected load. At the same time, a buzzer provides an audible warning, and a 16×2 LCD displays the fault information.

The main goal of this project is to develop a simple, low-cost, and effective electrical protection prototype using embedded systems technology.

#Project Objectives

- Develop an Arduino-based motor protection system.
- Monitor voltage and current continuously.
- Detect abnormal vibration conditions.
- Detect flame and water-related hazards.
- Automatically disconnect the load during fault conditions.
- Provide real-time fault information through an LCD.
- Generate an audible alarm using a buzzer.

#Key Features

- Overcurrent Protection
- Overvoltage Protection
- Water Detection
- Flame Detection
- Vibration Detection
- Automatic Relay-Based Load Disconnection
- Real-Time LCD Monitoring
- Audible Fault Alert
- Multiple Fault Detection

#Hardware Components

| Component | Purpose |
|---|---|
| Arduino UNO | Main Controller |
| ACS712 Current Sensor | Current Monitoring |
| ZMPT101B Voltage Sensor | Voltage Monitoring |
| SW-420 Vibration Sensor | Vibration Detection |
| Flame Sensor | Flame Detection |
| Water Level Sensor | Water Detection |
| 16×2 LCD with I2C | Display Information |
| 5V Relay Module | Load Protection |
| Active Buzzer | Fault Alarm |
| Step-down Transformer | Voltage Reduction |
| Rectifier Circuit | AC to DC Conversion |
| 7805 Voltage Regulator | 5V DC Regulation |

#Circuit Diagram

The following diagram illustrates the hardware connections and overall circuit arrangement.

![Circuit Diagram](Circuit_Diagram/circuit_diagram.png)

#Working Principle

The system operates through continuous sensor monitoring and threshold-based fault detection.

1. The power supply section provides regulated 5V DC to the control circuit.
2. Arduino UNO receives data from all connected sensors.
3. The controller continuously compares sensor readings with predefined threshold values.
4. If all parameters remain within normal limits, the relay stays ON.
5. If any fault is detected, the relay turns OFF and disconnects the connected load.
6. The buzzer activates and the LCD displays the corresponding fault condition.

#System Flow

AC Supply → Power Supply → Arduino UNO → Sensor Monitoring → Fault Detection → Relay Trip → Load Disconnection

#Fault Detection Thresholds

| Parameter | Normal Condition | Fault Condition |
|---|---|---|
| Current | ≤ 1 A | > 1 A |
| Voltage | ≤ 300 V | > 300 V |
| Water Sensor | ≤ 600 | > 600 |
| Flame Sensor | ≥ 700 | < 700 |
| Vibration | LOW | HIGH |



#Experimental Results

The system was tested under normal and abnormal operating conditions.

| Test Condition | Fault Detected | Relay | Buzzer |
|---|---|---|---|
| Normal Operation | No Fault | ON | OFF |
| Overcurrent | Yes | OFF | ON |
| Overvoltage | Yes | OFF | ON |
| High Water Level | Yes | OFF | ON |
| Flame Detection | Yes | OFF | ON |
| Abnormal Vibration | Yes | OFF | ON |
| Multiple Faults | Yes | OFF | ON |

#Hardware Implementation

The following images show the developed hardware prototype and testing results.

#Normal Operating Condition
![Normal Condition](Results/normal_condition.jpg)

#Fault Detection
![Fault Detection](Results/fault_detection.jpg)

#Hardware Prototype
![Hardware Setup](Hardware/hardware_setup.jpg)

#Software Requirements

- Arduino IDE
- Arduino UNO Board Package
- Required Arduino Libraries (depending on the source code)

#Installation and Setup

1. Install Arduino IDE.
2. Connect the Arduino UNO to your computer.
3. Open the `motor_protection.ino` file from the Code folder.
4. Install the required libraries.
5. Select Arduino UNO from the Tools menu.
6. Select the correct COM port.
7. Upload the code to the Arduino UNO.
8. Connect the sensors and protection circuit according to the circuit diagram.

#Limitations

- The current prototype does not support IoT-based remote monitoring.
- Sensor accuracy depends on proper calibration.
- The system uses threshold-based fault detection.
- Motor speed measurement is not currently implemented.
- Advanced motor fault diagnosis is not included.
- The prototype is not intended to replace industrial-grade protection equipment.

#Future Improvements

- IoT-based remote monitoring using ESP8266 or ESP32.
- Temperature monitoring.
- Under-voltage protection.
- Motor RPM measurement.
- Real-time fault data logging.
- RTC-based fault event recording.
- Advanced fault diagnosis using Machine Learning.
- Industrial-grade contactor-based protection.

#Project Team

**Department of Electrical and Electronic Engineering**

Ahsanullah University of Science and Technology (AUST)

For detailed project information, circuit explanation, experimental data, and hardware implementation, see:

[Project Report](Documentation/project_report.pdf)

#Safety Disclaimer

This project is an academic prototype developed for educational purposes. Proper electrical isolation, fusing, insulation, and safety precautions must be ensured when working with AC mains voltage. It should not be used as a replacement for certified industrial motor protection systems.

#License

This project is licensed under the MIT License.

---

**Developed as an Open-Ended Lab Project | AUST | EEE**
