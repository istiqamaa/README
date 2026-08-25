# Istiqamaa (استقامة) — Unified Deen, Dunya & Health Platform

> **"Steadfastness, one day at a time."**

![MTE Kenya 2026](https://img.shields.io/badge/Hackathon-MTE%20Kenya%202026-gold?style=for-the-badge)
![Track](https://img.shields.io/badge/Track-Islamic%20EdTech%20%2F%20Wellbeing-blue?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![Team Size](https://img.shields.io/badge/Team-6%20Members-purple?style=for-for-the-badge)

---

## 📌 Problem Overview

Many people struggle to maintain daily consistency across their spiritual obligations (**Deen**), worldly duties (**Dunya**), and physical vitality (**Health**). Existing digital tools isolate these core pillars—providing standalone prayer reminders, task checklists, or fitness logs. Without a single, connected mirror, individuals lack an answer to the fundamental question: *"How was my istiqama today?"*

## 💡 The Solution

**Istiqamaa** unifies worship, obligations, and energy management into one single platform powered by the **Mustaqim Algorithm Engine**. Rather than managing fragmented apps, users track:
- **Deen:** 5 Daily Prayers mapped on a signature dawn-to-dusk **Day Arc**, Web Audio digital Tasbeeh counter, and Qur'an page targets.
- **Dunya:** Work tasks, academic commitments, and family obligations tracked under duty categories.
- **Health:** Daily physical movement, water hydration, and energy ratings.

The platform computes one live **Mustaqim Score (%)**, helping users stay steadfast on the straight path.

---

## 🛠️ Technology Stack

- **Frontend:** HTML5, Tailwind CSS, JavaScript (ES6+), Web Audio API, Lucide Icons
- **Backend & Data Persistence:** Firebase Authentication, Firestore Database, Python
- **Integrations:** Quran.com Public API
- **Design System:** Deep Navy (`#0B1F3B`), Gold (`#C9A227`), Emerald accents

---

## 🚀 Quick Start (Local Setup)

1. **Clone the repository:**
   ```bash
   git clone https://github.com/istiqamaa/istiqamaa-system.git
   cd istiqamaa-system
   ```

2. **Run locally:**
   Open `index.html` directly in any modern web browser, or serve using Live Server in VS Code.

3. **Firebase Setup (Optional for Cloud Sync):**
   - Create a Firebase project at [console.firebase.google.com](https://console.firebase.google.com).
   - Enable Anonymous Auth and Firestore DB.
   - Replace the configuration script tag inside `index.html`.

---

## 👥 Team Istiqamaa (6 Members)

| Role | Count | Focus & Responsibilities |
| ----- | :---: | ----- |
| **Product & System Lead** | 1 | Architecture, Mustaqim Score algorithm engine, feature roadmap & pitch deck |
| **Backend & API Developer** | 1 | Firebase Authentication, Firestore persistence layer, external Quran.com API |
| **Frontend Engineers** | 4 | UI/UX design system, SVG Day Arc animations, Web Audio Tasbeeh, responsive views & modules |

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
