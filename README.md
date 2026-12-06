# Design and Simulation of a Self-Balancing Robot Using MATLAB Simulink

![MATLAB](https://img.shields.io/badge/MATLAB-Simulink-orange)
![Toolbox](https://img.shields.io/badge/Simscape-Multibody-blue)
![Control](https://img.shields.io/badge/Control-PID-green)

## Overview
This project presents the modeling, control design, and 3D simulation of a two-wheeled **Self-Balancing Robot** modeled as an inverted pendulum using **MATLAB Simulink** and **Simscape Multibody**. Because an inverted pendulum is naturally unstable, a tuned **PID controller** is implemented to apply corrective force and stabilize the robot upright against external disturbances.

> **Note:** This repository contains project documentation, mathematical modeling, and simulation visuals. Source simulation files (`.slx`/`.m`) are kept private.

---

## System Modeling & Mechanical Design

The robot is modeled in Simscape Multibody as a cart with two wheels and an attached frame representing the pendulum body:
* **Translation:** Modeled using a **Prismatic Joint**
* **Pendulum Rotation:** Modeled using a **Revolute Joint**

### System Parameters
| Component | Dimension | Mass (kg) |
| :--- | :--- | :---: |
| **Wheel** (×2) | 32.5 mm radius | 0.05 |
| **Rod** (×4) | 0.1 m | 0.02 |
| **Base / Chassis** | 0.18 × 0.08 × 0.003 m | 0.50 |

---

## Mathematical Modeling (Lagrangian Mechanics)

Using the Lagrangian $L = T - V$:

**Kinetic & Potential Energy:**
$$T = \frac{1}{2}M\dot{x}^2 + \frac{1}{2}m\left(\dot{x}^2 + (l\dot{\theta})^2 + 2\dot{x}l\dot{\theta}\cos\theta\right)$$
$$V = mgl\cos\theta$$

**Equations of Motion:**
$$(M + m)\ddot{x} + ml\ddot{\theta}\cos\theta - ml\dot{\theta}^2\sin\theta = F$$
$$I\ddot{\theta} + mgl\sin\theta = -ml\ddot{x}\cos\theta$$

Where $x$ is cart displacement, $\theta$ is the pendulum angle from vertical, $M$ is cart mass, $m$ is pendulum mass, $l$ is center-of-mass length, and $I$ is the moment of inertia about the pivot.

---

## Control Strategy & Simulation Setup

A feedback PID controller minimizes the angular error $e(t) = \theta_{\text{desired}} - \theta_{\text{actual}}$:

$$F(t) = K_p e(t) + K_i \int e(t)\,dt + K_d \frac{de(t)}{dt}$$

### Tuned PID Gains (MATLAB PID Tuner Tool)
| Parameter | Value |
| :---: | :---: |
| $K_p$ | `100` |
| $K_i$ | `0.1` |
| $K_d$ | `5` |

### Simulation Conditions
* **Initial State:** Upright ($\theta = 0^\circ$)
* **External Disturbance:** Step force of **10 N for 0.01 s**
* **Monitoring:** Sensors and Scopes tracking angular deviation and corrective force

---

## Visuals & Results

### 1. Simulink & Simscape Multibody Model
![Simulink Block Diagram](images/simulink-model.png)

### 2. 3D Multibody Explorer Visualization
| Full Model Tree & Simulation | Robot Close-Up View |
| :---: | :---: |
| ![3D View 1](images/3d-visualization-1.png) | ![3D View 2](images/3d-visualization-2.png) |

### Key Observations
* **With PID Control:** After the 10 N step disturbance, the robot exhibits damped oscillations and quickly settles back upright near $\theta = 0^\circ$ with smooth corrective force.
* **Without Control:** The system tips over and falls due to inherent instability.

---

## Future Scope
* Implementing **LQR** or **MPC** controllers for optimal performance
* Extending the simulation to a physical hardware prototype
* Integrating **IMU sensors** and **wheel encoders** for real-time feedback

---

## Documentation
* [Project Report (PDF)](docs/project-report.pdf) *(remove this line if you choose not to upload the PDF)*

## Authors
* **Pooja Dhengale** — Department of Electronics & Telecommunication Engineering, Vidyalankar Institute of Technology, Mumbai
* **Pooja Nagvekar** — Department of Electronics & Telecommunication Engineering, Vidyalankar Institute of Technology, Mumbai