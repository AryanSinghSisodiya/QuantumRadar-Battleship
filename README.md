# 🛰️ Quantum Radar for Battleship

## 🧠 Overview

This project implements a **Quantum Radar** system for the *Battleship* game using **Qiskit**.  
Inspired by the **Elitzur–Vaidman bomb tester**, the radar detects ships *without interacting* with them — applying the principle of **Interaction-Free Measurement (IFM)** enhanced by the **Quantum Zeno Effect (QZE)**.

> 🔬 *Goal:* Detect ships on a 4×4 Battleship grid while minimizing destructive (“explosive”) measurements.

---

## ⚙️ Core Workflow

### 1. Setup
The notebook imports and initializes Qiskit’s `Aer` simulator, along with `matplotlib` and `numpy` for visualization and data analysis.

### 2. Elitzur–Vaidman Bomb Tester
Implements a **Mach–Zehnder interferometer**:
- **Hadamard gates (H)** → act as beam splitters  
- **Conditional collapse** → represents the presence of a “ship” (bomb)  
- Simulated measurement outcomes:
  - **No ship:** perfect interference (no detection)
  - **Ship present:** superposition collapses → possible explosion or detection

### 3. Quantum Zeno Effect (QZE)
To boost efficiency, the probe qubit is rotated in small steps (`N_steps`) instead of one large rotation.  
Each step “checks” for the ship, freezing the system’s evolution and preventing explosions.

> Increasing `N_steps` → higher detection rate, lower explosion probability.

