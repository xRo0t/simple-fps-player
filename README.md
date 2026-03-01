# Simple FPS Player (Kubic + Dolet)

A minimal 3D FPS player built using the **Kubic Engine** and written entirely in **Dolet**.

This project demonstrates a simple first-person setup including:
- Player movement (WASD)
- Mouse-look camera system
- Player → Camera hierarchy
- Basic 3D meshes and scene setup

The goal of this project is to provide a **simple example** of building real-time 3D gameplay using the Kubic + Dolet ecosystem.

---

## 🎮 Features

- First-person movement system
- Mouse-controlled camera rotation
- Player-camera hierarchy (camera is child of player)
- Basic 3D primitives (Cube meshes)
- Real-time rendering loop

---

## 🧠 About the Project

This is a **simple prototype**, not a full game.

It exists to:
- Showcase Kubic Engine runtime
- Demonstrate Dolet language in 3D environments
- Provide a starting point for future FPS projects

---

## ⚙️ Requirements

To run this project you need:

### 1. Kubic Game Engine
Make sure you have the Kubic runtime installed and configured.

### 2. Dolet Compiler
This project is written entirely in Dolet and must be compiled using the Dolet toolchain.

### 3. Supported Platform
- Windows (recommended for now)

---

## ▶️ Controls

| Key | Action |
|-----|--------|
| W A S D | Move player |
| Mouse | Look around |
| Q / E | Move up / down |
| ESC | Toggle mouse capture |

---

## 🏗️ Project Structure

- Player (Node3D)
  - Camera (Camera3D child)
  - MeshInstance3D (visual body)

The camera is attached to the player, so:
- Player moves → Camera follows
- Mouse rotates camera only

---

## 🚀 Purpose

This repository is part of the **Kubic + Dolet ecosystem**, aiming to explore:

- Native gameplay systems
- Minimal engine architecture
- High-performance scripting with Dolet

---
## Screemshot
<img width="2559" height="1394" alt="Screenshot_2025-12-15_073157" src="https://github.com/user-attachments/assets/e97e01e3-42a2-48eb-abb1-e0271fe6cec0" />

---
## 📌 Notes

- This is a learning and experimentation project
- Features may change as Kubic evolves
- Designed to be simple and easy to extend

---

## 🧑‍💻 Author

Built as part of the Kubic Engine and Dolet language ecosystem.
