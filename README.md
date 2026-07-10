# 🕵️ Glitch in the Alibi

> **An AI-powered detective mystery game where one suspect is lying—and only careful investigation can expose them.**

**Glitch in the Alibi** is an interactive detective game built with **Python, Streamlit, and Google's Gemini API**. Two AI suspects share the same carefully planned alibi for a murder. One is innocent, while the other is fabricating details. Your job is to investigate the crime scene, collect evidence, interrogate both suspects, monitor their contradictions, and make one final accusation.

---

# 🎯 Overview

Every game randomly selects:

* One **guilty suspect** (lying)
* One **innocent suspect** (telling the truth)

Both suspects share the exact same alibi.

The innocent suspect consistently answers based on the real environment.

The guilty suspect was never actually present, so when questioned about specific details, the AI invents plausible answers that eventually contradict the real crime scene.

Your investigation determines the outcome—not just your accusation.

---

# ✨ Features

| Feature                      | Description                                                                 |
| ---------------------------- | --------------------------------------------------------------------------- |
| 🧩 AI Detective Gameplay     | Interrogate AI-generated suspects using natural language.                   |
| 🔍 Evidence Board            | Search different crime scene locations to discover physical evidence.       |
| 📈 Live Suspicion Meter      | Detect contradictions in suspect responses without additional API calls.    |
| 🎭 Multiple Endings          | Five unique endings based on investigation quality and accusation accuracy. |
| 🤖 AI Case Generator         | Generate completely new detective cases using Gemini AI.                    |
| 📚 Handwritten Cases         | Includes five carefully designed mystery scenarios.                         |
| ⚡ Quota Friendly             | Optimized to minimize Gemini API usage.                                     |
| 💬 Smart Follow-up Questions | Every evidence item provides contextual questions for interrogation.        |

---

# 🕵️ Core Gameplay

The investigation follows these stages:

| Stage                     | Description                                                       |
| ------------------------- | ----------------------------------------------------------------- |
| Crime Scene Investigation | Search locations and collect evidence.                            |
| Evidence Collection       | Discover clues and unlock suggested questions.                    |
| Suspect Interrogation     | Ask unlimited custom questions to both suspects.                  |
| Contradiction Detection   | Monitor the live suspicion meter as suspects respond.             |
| Final Accusation          | Accuse one suspect only once.                                     |
| Case Ending               | Outcome depends on investigation quality and accusation accuracy. |

---

# 🧠 How the AI Works

| Innocent Suspect                   | Guilty Suspect                          |
| ---------------------------------- | --------------------------------------- |
| Receives real environmental facts. | Never receives actual scene facts.      |
| Gives consistent answers.          | Must invent missing details.            |
| Rarely contradicts evidence.       | Frequently hallucinates details.        |
| Maintains truthful narrative.      | Creates inconsistencies under pressure. |

The **Suspicion Meter** compares suspect responses against predefined contradiction keywords stored in `cases.py`.

---

# 🛠️ Tech Stack

| Technology        | Purpose                            |
| ----------------- | ---------------------------------- |
| Python            | Backend                            |
| Streamlit         | Web Interface                      |
| Google Gemini API | AI Conversations & Case Generation |
| HTML              | Game Assets                        |
| Git & GitHub      | Version Control                    |

---

# 📂 Project Structure

```text
Glitch-In-The-Alibi/
│
├── app.py
├── cases.py
├── requirements.txt
├── README.md
├── DESIGN.md
├── glitch_in_the_alibi_v3_game.html
├── .gitignore
│
└── .streamlit/
    └── secrets.toml.example
```

| File                               | Purpose                            |
| ---------------------------------- | ---------------------------------- |
| `app.py`                           | Main Streamlit application         |
| `cases.py`                         | Handcrafted detective case library |
| `requirements.txt`                 | Python dependencies                |
| `DESIGN.md`                        | Project design documentation       |
| `README.md`                        | Project documentation              |
| `.streamlit/secrets.toml.example`  | Template for API key               |
| `glitch_in_the_alibi_v3_game.html` | Game HTML resources                |

---

# 🚀 Installation

## 1. Clone the Repository

```bash
git clone https://github.com/safrinfathima26/Glitch_in_the_Alibi.git
cd Glitch_in_the_Alibi
```

---

## 2. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 3. Get a Gemini API Key

Create a free API key from:

https://aistudio.google.com/app/apikey

---

## 4. Configure Secrets

Create:

```text
.streamlit/secrets.toml
```

Paste your API key:

```toml
GEMINI_API_KEY="YOUR_API_KEY"
```

---

# ▶️ Running the Project

Launch the Streamlit application:

```bash
streamlit run app.py
```

Open:

```text
http://localhost:8501
```

---

# ☁️ Deployment

Deploy free using **Streamlit Community Cloud**.

| Step | Action                             |
| ---- | ---------------------------------- |
| 1    | Push project to GitHub             |
| 2    | Visit https://share.streamlit.io   |
| 3    | Create a new app                   |
| 4    | Select this repository             |
| 5    | Set `app.py` as the entry point    |
| 6    | Add `GEMINI_API_KEY` under Secrets |
| 7    | Deploy                             |

Every new `git push` automatically redeploys the application.

---

# 🔧 Customization

| Task                          | File       |
| ----------------------------- | ---------- |
| Add new detective cases       | `cases.py` |
| Adjust suspicion sensitivity  | `cases.py` |
| Change AI pressure thresholds | `app.py`   |
| Add more evidence             | `cases.py` |
| Modify ending logic           | `app.py`   |

---

# 🚀 Future Improvements

* Voice-based interrogation
* Multiplayer detective mode
* Better contradiction detection using semantic similarity
* Save and resume investigations
* Case difficulty selection
* Leaderboard and scoring system
* Dark mode UI
* Animated crime scene exploration

---

# 👩‍💻 Author

**Safrin Fathima**

GitHub Repository:

https://github.com/safrinfathima26/Glitch_in_the_Alibi

---

## ⭐ If you enjoyed this project, consider giving it a star on GitHub!
