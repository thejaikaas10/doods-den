# doods-den
Exam tracker with auto-building and adjusting schedule along with DOOD (AI buddy)
# ☕ DOOD's DEN

### Your personal exam-preparation corner.

DOOD's DEN is an interactive, browser-based study planner designed to make exam preparation more organised, manageable, and a little less boring.

It combines a dynamic study schedule, topic-wise progress tracking, subject-wise revision planning, and an AI-powered doubt-solving companion — all in one place.

The idea behind DOOD's DEN is simple: **study smarter, keep track of your progress, and take things one topic at a time.**

---

## ✨ Features

### 📊 1. Overview Dashboard
- Get a quick look at your overall preparation progress.
- View subject-wise completion statistics.
- Track upcoming examinations through a visual timeline.
- Monitor how much of your syllabus is left to cover.

### 📅 2. Dynamic Study Schedule
- A day-by-day study plan organised around examination dates.
- Topics are distributed across available study days.
- Mark topics as completed directly from the schedule.
- Dedicated revision blocks before examinations.
- Lighter weekend schedules and designated breaks.

### 📚 3. Topic Tracker
- Browse your syllabus, organised by subject and module.
- Mark individual topics as completed.
- Label topics as **Strong** or **Hard**.
- Hard topics receive additional study time and are prioritised when the schedule is rebuilt.
- Mark multiple topics in a module as completed at once.

### 🤖 4. DOOD — Your AI Doubt Buddy

Meet DOOD, the slightly laid-back study companion who is always ready to help.

- Ask questions directly through the built-in chat interface.
- Get explanations for concepts, mathematics, physics, and engineering topics.
- Receive step-by-step explanations and worked examples where useful.
- DOOD can take your marked difficult topics into account when answering.
- Supports multiple AI providers, including Groq, Gemini, and Claude.

### 🎨 5. Interactive Experience
- Custom-designed DOOD character with animated expressions and actions.
- Animated opening sequence.
- Sound effects and optional audio.
- Responsive interface with light and dark themes.
- A clean, minimal layout designed to keep distractions low.

---

## 🛠️ Technology

The application uses:

- **HTML** – Structure and layout.
- **CSS** – Styling, animations, responsive design, and visual effects.
- **JavaScript** – Application logic, scheduling, progress tracking, and interactions.
- **LocalStorage** – Saving study progress and preferences in the browser.
- **Web Audio API** – Sound effects and audio interactions.
- **SVG** – Custom character illustrations and animations.
- **AI APIs** – Connecting DOOD to external AI models.

---

## 🧑‍💻 Development

DOOD's DEN was created through an **AI-assisted development workflow**, with **Claude (Anthropic)** playing a major role in generating and refining the application's code.

The project began with an idea for a more interactive and engaging way to organise exam preparation. Through prompts, iterations, and AI-assisted development, that idea evolved into a functional web application.

This project explores how AI tools can help bring an idea to life while providing an opportunity to learn about web technologies, interface design, application features, and AI integrations.

---

## 🚀 Getting Started

DOOD's DEN runs directly in your browser.

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

### 2. Open the project

Navigate to the downloaded folder and open `index.html` in your browser.

No build process or package installation is required.

### 3. Start studying!

Explore the Overview, Schedule, and Topics tabs to get started.

---

## 🔑 Setting Up DOOD's AI

DOOD can use different AI providers to power its doubt-solving functionality.

If you are running the project outside an environment that provides its own Claude integration, you can configure an API key:

1. Open DOOD's DEN.
2. Open the DOOD chat panel.
3. Select **API Key**.
4. Choose your preferred provider.
5. Enter your API key and save it.
6. Start asking questions!

NOTE: I got my API key from the Grok API. Just a heads-up for the newbies here


## 💾 Data & Storage

- Study progress is saved using the browser's LocalStorage.
- Completed topics and Strong/Hard labels are retained in the same browser.
- AI provider preferences and API keys are also stored locally.
- Clearing browser storage may erase your saved progress and settings.

**Note:** This is a frontend-only project. API keys are stored in the browser and requests are made directly to the selected AI provider. This approach is suitable for experimentation, but a production application should use a secure backend to protect API credentials.



