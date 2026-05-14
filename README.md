# 🤖 Motius Robotics

> **AI-Adaptive Behavior Layer for Service Robots**
> Same robot. Different feel for everyone.

![Banner](https://motiusrobotics.com/og-image.jpg)

---

## 🎯 What We Build

Motius Robotics builds an **AI-adaptive behavior layer** that sits above the robot controller — translating learned interaction patterns into runtime-safe motion parameters in real time.

Service robots already move through hotels, lobbies, and public environments. What has been missing is a behavior layer that **adapts instead of being rebuilt** property by property.

> The more the layer runs, the smarter it gets. Community reference data is the long-term moat.

---

## 📊 Current Proof

| Metric | Value |
|--------|-------|
| **Platform** | Unitree G1 humanoid robot |
| **Visible tasks** | Handover · Approach · Push |
| **Human raters** | Real clip-based study participants |
| **Gentle preference** | 92–96% across tasks |

---

## 🧩 Core Tech

**Interaction Profiles** — learned behavior bands, not frozen numbers

| Profile | Character | Speed | Pause | Distance |
|---------|-----------|-------|-------|----------|
| **Standard** | Neutral · Direct | 1.00 | 200ms | 0.80m |
| **Gentle** | Warm · Patient | 0.82 | 420ms | 0.95m |
| **Attentive** | Alert · Polished | 0.92 | 300ms | 0.88m |

**Perceive → Adapt → Validate → Deploy** loop running on Unitree G1.

---

## 🛠 Tech Stack

![Python](https://img.shields.io/badge/Python-3.11+-blue?style=flat&logo=python)
![LeRobot](https://img.shields.io/badge/LeRobot-HuggingFace-yellow?style=flat&logo=huggingface)
![Unitree](https://img.shields.io/badge/Unitree-G1-green?style=flat&logo=robotics)
![ROS2](https://img.shields.io/badge/ROS2-Humble-orange?style=flat&logo=ros)
![License](https://img.shields.io/badge/License-Apache%202.0-green?style=flat&logo=apache)

---

## 📦 Key Repositories

| Repo | Description |
|------|-------------|
| [unitree_lerobot_motius](https://github.com/motiusrobotics/unitree_lerobot_motius) | Behavior-layer scaffold with interaction profiles |
| [lerobot](https://github.com/motiusrobotics/lerobot) | Fork of HuggingFace LeRobot |
| [unitree_ros2](https://github.com/motiusrobotics/unitree_ros2) | Unitree ROS2 native stack |

---

## 🔗 Links

- 🌐 [motiusrobotics.com](https://www.motiusrobotics.com/)
- 📄 [Paper (arXiv)](https://arxiv.org)
- 🤖 [Main Repo](https://github.com/motiusrobotics/unitree_lerobot_motius)

---

*Building the behavior layer that makes robots feel right — for everyone.*
