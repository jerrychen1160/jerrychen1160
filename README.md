# Chien-Yu Chen (陳建宇)

Electrical Engineering undergraduate at **National Taiwan University** (GPA 4.19/4.30, Dean's List 2024 and 2025), with an exchange semester in Informatics at **TU Munich** (2026).

I work on **vision-language models, 3D vision and reinforcement learning**, and on **digital IC design**.

**Looking for:** summer research programs (SURF) and internships in AI/ML research or digital IC design.

[LinkedIn](https://www.linkedin.com/in/chienyu-chen1160)

## Research

| When | Where | What I worked on |
|---|---|---|
| Sep 2025 – now | Vision and Learning Lab, NTU (Prof. Yu-Chiang Frank Wang) | Spatial reasoning in vision-language models using 3D priors |
| Jul – Aug 2025 | Institute of Information Science, Academia Sinica (Dr. Chien-Min Wang) | Local VLM-based reward labeling for robot manipulation; robustness of multi-agent RL to noisy feedback |
| Feb – Nov 2025 | Energy-Efficient Circuits and Systems Lab, NTU (Prof. Tsung-Te Liu) | Verilog accelerators, from RTL to synthesis and gate-level simulation |

## Featured projects

### RTL Accelerators · Verilog
Three hardware blocks taken through synthesis and gate-level simulation.
- **Sparse matrix–dense vector multiplication:** 16 vectors in parallel, 0.67 ms and 56.2 mW at 100 MHz
- **Convex hull:** cut from 1853 to 931 cycles, with 14.8% less area
- **Geofence:** cell area cut from 75.9k to 15.6k µm² over successive versions

### SENSE: Evolutionary Intrinsic Rewards for Multi-Agent RL · Python, PyTorch, Ray
Agents evolve their own reward weights, using Gaussian and SVD-guided mutation, instead of relying on human feedback. Evaluated on Overcooked. Team of four, NTU Reinforcement Learning, Fall 2025.

### 3D Registration and Camera Tracking · C++, Eigen, Ceres, FLANN
Procrustes alignment followed by point-to-plane ICP, extended to RGB-D camera tracking and mesh reconstruction. TU Munich, 2026.

### [Graphic Design Layer Decomposition](https://github.com/jerrychen1160/design-layer-decomposition) · Python, PyTorch, Qwen3-VL
Splits a flat design image into ordered layers. The team compared Qwen3-VL combined with LayerD, Qwen3-VL combined with CLD, and Layer-Depth, our own method that treats layer order as depth. I built the LayerD pipeline, the CLD inference workflow and the Layer-Depth post-processing. Team of four, NTU Deep Learning for Computer Vision, Fall 2025.

### [Paper Saver](https://github.com/jerrychen1160/paper-saver) · JavaScript
Chrome extension that saves a paper's title, link, date and venue to a searchable list with one shortcut.

### [German Learning](https://github.com/jerrychen1160/German-Learning) · JavaScript · [Live site](https://jerrychen1160.github.io/German-Learning/)
Flashcards and quizzes for vocabulary, verb tenses and n-declension, with audio.

## More projects

| Project | Tools | Context |
|---|---|---|
| DocTrap: defending VLM graders and paper reviewers against hidden instructions in PDFs | Python, VLMs | Team of three, NTU Networking and Multimedia Lab, in progress |
| 2048 agent: DQN with a CNN feature extractor and reward shaping | Python, Stable-Baselines3 | NTU Reinforcement Learning, Fall 2025 |
| Seam Carving Engine: content-aware image resizing in hardware | Verilog, Design Compiler | Team project, NTU CVSD, Fall 2026 |
| [Maze-solving robot car](https://github.com/jerrychen1160/Car_Car_Class-Server): line tracking, BFS routing, RFID, Bluetooth | Arduino C++, Python | Team project, NTU, Spring 2024 |
| Matrix chain multiplication with cache tuning | RISC-V assembly, gem5 | Team of two, NTU Computer Architecture, 2025 |
| Cart-pole simulator with PID and state-feedback control | Python, VPython | NTU Control Systems, Fall 2025 |

*Projects without a link are coursework, lab or team work whose code is not public.*

## Skills

- **Languages:** Python, C/C++, Verilog, SystemVerilog, MATLAB
- **ML and vision:** PyTorch, Hugging Face, Gymnasium, OpenCV
- **Hardware:** Synopsys Design Compiler, Synopsys VCS
- **Spoken:** Mandarin (native), English (TOEFL iBT 102), Japanese (JLPT N3), German (elementary)
