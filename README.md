# Fruit Ninja AI – Educational Project

This repository contains the source code for an **AI agent that plays Fruit Ninja**. The project was developed **strictly for educational purposes** to explore computer vision, machine learning, and automation techniques. It is **not intended for actual use in the game** to gain an unfair advantage, and we do not encourage or support cheating in any form.

## 📚 About the Project

The goal was to build a fully autonomous system that can:
- Detect fruits and bombs on the screen in real time.
- Predict their trajectories.
- Execute natural, human‑like swipes to slice fruits while avoiding bombs.

All development was done in a simulated or controlled environment, and the code is provided **as a learning resource** only.

## 🤖 AI Assistance & Research

Throughout this project, team members leveraged various AI tools and conducted independent research:

- **Computer Vision:** Used YOLOv8 for object detection, fine‑tuned on a custom dataset. Experimented with traditional CV techniques (HSV thresholding, contour detection) as fallbacks.
- **Machine Learning:** Applied data augmentation, model quantization, and hyperparameter tuning to optimize performance. Explored TensorRT for faster inference.
- **Automation:** Researched human‑like mouse movements (Bezier curves, acceleration profiles) to make swipes appear natural.
- **Testing & QA:** Built a custom testing framework and a mock game simulator to validate each module independently.
- **Project Management:** Employed agile methodologies, CI/CD pipelines, and frequent integration tests to ensure smooth collaboration.

The work was inspired by numerous online resources, research papers, and open‑source projects – all credited where applicable in the documentation.

## ⚠️ Disclaimer

This software is provided **as‑is**, without any warranty. Running it on a live game may violate the game's terms of service; we assume no liability for any misuse. Use this project only to learn and experiment in a responsible manner.

---

*For more details on the architecture, setup, and individual contributions, please refer to the project documentation (if included).*
